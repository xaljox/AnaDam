# AnaDam: how the engine works

This document is for draughts players and programmers who want to know how AnaDam thinks: what we tried, what it brought and why we chose
what we chose. Experiments that failed are in it too, briefly, because that is often where you learn the most. The work ran from late
October to the end of December 2026. The dates in the text are from that year.

## Contents

1. The board
2. Search
3. The first evaluation: blocks of 4x6
4. The hybrid step: a single layer
5. A hidden layer
6. Learning
7. The endgame database
8. Where it stands

## How we measure

A change must be an improvement, with a fair comparison. Every result in Elo is a match between two versions, or against another
program, with game pairs: the same opening twice, with colours swapped. An opening is a few random moves from the starting position.
There are four kinds of match, and the kind is given with every number:

- **On time**: both sides get the same time per move, for example 100 or 500 ms, on 1 thread. This is the fairest measure: whatever is
  faster gets deeper. But a match of 2000 games takes hours, and on a machine running many processes at once the speed fluctuates.
- **Fixed depth**: both sides search equally deep (in ply, half moves). That is only fair if both do the same amount of work per position;
  it measures knowledge, not speed.
- **Fixed nodes**: each side may look at a fixed number of positions per move (for example 60,000 or 200,000). That does not depend on how
  busy the machine is, so we can play many at once. Against Scan, Scan gets 1.3 times as many nodes: then both think for about the same
  time. A series at 60,000 nodes is 16,128 games, at 200,000 nodes 8,064.
- **With a clock**: each side has a clock, for example 30 seconds plus 0.5 second per move, and each program divides its own time. That way
  time management counts too. A clock match can only be compared as a whole: a slightly different load gives a slightly different depth,
  or a different choice between nearly equal moves, and from then on it is a different game. Between two versions with the same openings
  not a single game went move for move the same; the first difference came on average around the ninth half move. So per game you cannot
  tell what a change did.

Results against Scan are **absolute**: +40 means 40 Elo stronger than Scan in that setup. An improvement then shows as the difference from
the previous version in the same series ("+117 against +106"). Two numbers side by side ("+98 / +100") are two series with different
openings.

On the error margin: the margins in our notes (± after a number) were computed with the usual formula and are about twice too wide, because
the games are played in pairs and the two halves of a pair are correlated. At 500 ms and 2000 games the real spread is about ± 4; at
60,000 nodes ± 2.5 to 4. Where we give a ±, it is the number from the notes.

Scan (by Fabien Letouzey, open source) is our yardstick: one of the strongest draughts engines, and because its source code is public we can
build it ourselves and read it. We use the version that also runs on lidraughts, without an opening book, on 1 thread, unless stated
otherwise. Until mid-December both played without an endgame database; since 17 Dec both have the positions with up to 5 pieces. Without a
database Scan gives away draws in the endgame, and then you measure its endgame mistakes instead of the evaluation. With a database it is
about 12 Elo stronger. In the matches on time, note one thing: Scan stops earlier than its time allows when the move is stable (its search
cuts the time per depth short). In our matches on time per move AnaDam therefore thought 1.4 to 1.5 times as long as Scan. Given its full
time, Scan is about 4 Elo stronger.

**Mind the openings.** At a fixed number of nodes an engine plays the same opening almost the same way every time. Until 26 Dec our games
started with four random moves. That seemed enough, but four series of 32,400 games in total had only about 4,000 different starting
positions and 20,400 different games. A few openings occur very often and pull the result, so a new series is not a new measurement. Two
versions that differed by 7 to 8 Elo in all four series turned out to be 3 ± 5 Elo apart when every opening was counted once. Differences of
less than about 10 Elo at fixed nodes in this document are therefore uncertain, even when two series agree. Since 26 Dec games at fixed
nodes start with ten random moves that lead to a balanced position, and we compute the margin with the opening as the unit instead of the
game.

**Mind the chance in training.** A network starts with random numbers. Train exactly the same thing twice with only a different start, and
the two results often differ by 5 Elo, sometimes by 10. So whoever picks the best of ten candidates partly picks luck. On 18 and 19 Dec we
spent a day looking for the cause of a loss of 10 Elo that did not exist: the version we compared with (+125 / +126) was such a lucky one.
The same recipe with another start gave +114 / +112 and +115 / +119. Since then we train every form at least three times, and we compare
recipes instead of single results. The difference arises at the beginning of the training: training longer, or averaging the weights of a
few rounds, does not remove it.

The machines in the text: a 16-core PC, a laptop and a Mac. Training the layers was done on the graphics card (GPU) of the laptop and of
the Mac.

## 1. The board

### Fifty squares in a 64-bit number

AnaDam stores a position as three 64-bit numbers: the white pieces, the black pieces and the kings. Each playing square is a bit. What is
empty, what belongs to the opponent and which men can move follows from a few logical operations on those numbers, for all squares at
once.

The trick is in the numbering. For every two rows there are 11 bits: 5 squares, another 5 squares and a **border bit** that never holds a
piece. Squares 1 to 50 thus sit in bits 0 to 53, with border bits at 10, 21, 32 and 43; bits 54 to 63 are border as well. With this
layout the neighbours of a square are always 5 or 6 bits away (forwards or backwards), and a capture spans 10 or 12 bits.

![The board in 64 bits](architecture/board-64.png)

*The board in 64 bits. In the white circle the bit number, small at top left the square number. Orange: border bits where a step over the edge of the board lands.*

### Rotating instead of shifting

A move of all white men one square forwards at once is then: shift the number by 5 or 6 bits and lay the empty squares over it. With an
ordinary shift, bits drop off one end of the number and zeros come in at the other end. AnaDam **rotates** the number instead
(`std::rotl` and `std::rotr` from C++20, a single instruction on x86 and arm): what goes off one end comes back at the other.

This works without a mask for the edge, because every step from every square in every direction lands on a real square or on a border bit.
That has been checked for all squares and directions, captures included (step plus step): zero errors. A border bit is never in the mask
of the empty squares or of the opponent's pieces, so a step or capture that lands on a border bit drops out by itself at the next AND:

    new     = rotl(men, 5) & empty;                      // a step
    capture = rotl(rotl(men, 6) & opponent, 6) & empty;  // a capture
                                  // via the square in between to the target

Rotating or shifting makes no measurable difference in speed (perft 10 from the starting position: 2.33 against 2.34 seconds, in an early
version). We keep rotating because it is lossless: a direction is simply a number (+5, -5, +6, -6), and one rule applies to all directions
instead of an exception for bits that drop off the number.

The idea is older than AnaDam. It dates from around 1987, from a graduation project in electrical engineering at Delft University of
Technology: the hardware design of a chip that plays draughts, with 61 bits and rotation modulo 61. Years later it came back in a software
version for a microcontroller (ESP32). That stalled because of an embedded hardware project; when that was finished and the next one had not
yet started, AnaDam began. With 64 bits the processor does the rotation itself.

### Making moves

- **Men** move and capture for all men at once, as above. A multi-capture continues step by step from the landing square.
- **The flying king.** For every square and every direction the diagonal is fixed in a table. The first piece on that line is found with a
  bit trick: towards higher bits with `x & -x`, towards lower bits by counting leading zeros (`countl_zero`). The squares before it are the
  king's moves. That works without loops or branches; on 50,000 kings 3.2 ns against 7.4 ns with the old method, and the whole search
  became more than 20% faster (25.0 to 30.6 million positions per second, 29 Oct).
- **The Turkish capture**: captured pieces stay on the board until the end of the move and cannot be jumped a second time.
- **The majority rule**: only the capture that takes the most pieces is allowed (men and kings count the same). Duplicate end positions
  (the same pieces captured along a different route) are given once.
- **Promotion** only if the move ends on the last row, not if a man passes it during a capture.

### Checking

A move generator built on bit tricks should not be taken at its word. There are two checks:

- **Perft**: the number of positions after n moves from the starting position. AnaDam gives exactly the known values up to and including
  depth 10.
- **A separate reference generator**: a simple, slow move generator on an ordinary 10x10 board with square numbers, without bit tricks.
  On 600,000 random positions with kings (either side to move) both give exactly the same moves, and perft at depth 3 and 4 in thousands
  of positions is equal. The test also catches errors that were put in on purpose.

Making and unmaking moves costs no memory from the operating system during search: every level of the search tree writes its moves onto
a fixed stack.

## 2. Search

The search is an ordinary alpha-beta (negamax), with the well-known parts. Much of it resembles Scan: its source code is public, and where it
did something clever, we rebuilt it and measured it. Below, per part, what it does and what it brought.

### Going on and cutting off

In a search tree for draughts two forces pull in opposite directions, and almost everything in this chapter belongs to one of the two.

- **Going on where it is restless.** A position in which a capture is still due cannot be judged. So captures run on until the board is
  quiet, a forced move does not count as a ply, and at the end the engine still looks at sacrifices (see Extensions and The leaf).
- **Cutting off where there is nothing to gain.** A search tree looks at every legal move, and most of them are bad. The clearest case is
  the **give-away move**: offering a piece that does not come back. In our trees that was 28% of all moves, and only 4% of those turned out,
  when searched further, to be almost as good as the best move. For the moves that looked best after the captures it was 59%. You do not
  want to spend time on give-away moves. With the reductions below a 14-ply search took 0.39 million nodes per position, without them 7.5
  million.

The difficulty is that a **combination** also starts by giving something away. The difference is that the material comes back a few moves
later, with a profit. As long as you do not see that end, the two look the same. So whatever cuts off give-away moves well also cuts off
combinations, and they then disappear behind the horizon. Conversely you cannot search every sacrifice to the end, because then you do not
get deep enough. How we solved that is under "Combinations".

### Transposition table

The same position comes back in the search tree along many routes. The table stores per position the value, the depth and the best move.
Each slot in the table has two entries: one for the deepest search and one that is always overwritten. Without table against with table,
early in the project: **+113 ± 12** for the table (self-play at 20 ms per move, 2016 games, 28 Oct).

With a clock (so many moves in so many minutes, or a starting time with an increment after each move) the engine divides its own time: per
move the increment plus a share of what is on the clock, and never so much that the clock is at risk. Three ideas to divide the time more
cleverly made no measurable difference against Scan with a clock: stopping earlier when the best move stays the same for a few depths (as
Scan does), more time when the value swings from depth to depth, and playing out a planned combination faster and using the saved time
later. Real unrest occurs in only about 3% of the moves; there is little to gain by shifting time. Targeted extra time for certain
positions does work as insurance (see Extensions).

### Opening book

AnaDam has its own opening book, made with its own engine: from the starting position every position was searched for a few seconds with
several threads, and the moves within a small margin of the best were included and built out further. The lines from the games of the
2024 unofficial world championship for programs were built out too, so that the book works for both colours. About 92,000 positions in
total.

In the book the computer plays the best book move, or with Variety one of the book moves that are practically as good, without
calculating. With a clock it keeps more time for the middle game. In the opening the differences between moves are small: at 28 ply, from
the starting position, all first moves except 35-30 lie within 0.01 piece of each other, and which one is on top changes from one
measurement to the next. Against Scan with a clock, from balanced positions, the book made no measurable difference (+20 with the book
against +22 without, 2040 games); Scan stayed with one of our book moves in 92% of the book positions.

On 13 Nov we adopted two storage rules from Scan. A node in which no move came above alpha no longer writes a "best" move into the table
(that move says nothing) and leaves the old one in place. And a deeper value of the same position is not overwritten. That saves 19% of the
nodes at 14 ply, 28% together with the extension for a single move (below). In self-play at 300,000 nodes per move: **+22 ± 7**.

### Iterative deepening and time

The engine first searches 2 ply deep, then 3, and so on, with the best move of the previous round first. If time runs out in the middle of
a round, the best of the moves that have already been searched fully counts. Against the first time control: **+34 ± 11** (self-play,
20 ms per move, 2016 games, 28 Oct).

### Move ordering and history

Alpha-beta is fast when the best move is looked at first. The move from the table goes first, and is tried before the other moves are
generated: if it cuts off, nothing had to be generated or sorted (~8.5% less time).

After that we sort, like Scan, on a **history table**: a number per from-square and to-square, which goes up when that move cuts off a
node and down when it was tried and did not cut off. At first we sorted on the evaluation after each move. The history is almost perfect:
in 95% of the nodes that cut off the first move already does it, against 85% with the evaluation, and sorting no longer needs to call the
evaluation. On 5 Nov: **+30 ± 12** at fixed depth 8, and **+42 ± 11** at 100 ms per move (self-play), with ~38% less time per depth.

### PVS, reductions and fail-low

After the first move we search the rest first with a narrow window (PVS): only the question "is this move better?". Only if the answer is
yes is it searched again with the full window. On its own that brought little (+2 ± 12, fixed depth 8), but the reductions and ProbCut
rely on it.

**Late moves less deep (LMR).** Moves at the back of the ordering are rarely the best; we search them one or two ply less deep, and again
at full depth if they turn out better after all. All reductions are in one function:

- captures and promotions never;
- at the root and in the principal variation 1 ply less from the 4th move;
- elsewhere 1 ply less from the 2nd move, 2 ply from the 5th, like Scan;
- another 1 ply less if the best move so far stayed more than half a piece below alpha ("fail-low", an idea of our own: in a node that
  starts badly, the late moves are even less promising);
- a quiet king move to a square where the king attacks nothing and cannot be attacked itself (nothing of the opponent on the crossing
  diagonal), 1 ply less. A king that moves along a line keeps that line; only the crossing line changes. Close to the leaf we search, per
  king and line, only the outermost of those squares (the one with the shortest crossing line: you wait on the outermost square). A king
  capture that ends on such a square also gets 1 ply less.

Scan's form of LMR costs a lot at equal depth: **-88 ± 12** against no LMR (fixed depth 8), while the search takes only 0.19 times as long.
But in the same time the engine gets much deeper, and that wins: Scan's form against our first, cautious LMR **+42 ± 10** at 100 ms and
**+46 ± 14** at 500 ms (self-play). Adding fail-low: 23% fewer nodes, nothing lost at fixed depth (-1 ± 12 at 0.96 times the time).
Everything together (history, PVS, Scan's LMR and fail-low) against the old settings: **+71 ± 10** at 100 ms and **+81 ± 14** at 500 ms
(self-play, 6 Nov).

A lesson: **pruning always costs something at equal depth**, and how much depends on the evaluation. With Scan's own evaluation in our
search, the same LMR and ProbCut at fixed depth 8 cost about as much as in Scan itself (-153 against -150); with our evaluation of the time
-195. A better evaluation makes pruning cheaper, because a reduced search relies on shallow values.

### ProbCut

Also from Scan: in a node with a narrow window, first a quick search at 40% of the depth, against a bar that is 0.1 piece higher per ply.
If that comes out well above it, the node is not searched further. At first it did nothing for us (the shallow search overwrote the deep
values in the table). With Scan's storage rules it did work: at 14 ply 99.9 down to 64.9 million nodes. On the path of a combination that starts
at the root, ProbCut is switched off (see "Combinations").

The table rules, ProbCut and the extension for a single move became standard together on 14 Nov. Against Scan on the 16-core PC: at
100 ms per move **-16** against **-66** before (4032 games), at 500 ms **-8** against **-49** (2040 games); directly against the version
before at 500 ms **+31 ± 9** (Mac, 2016 games).

### Extensions

- **A single move.** If the side to move has only one move (often a capture), that move does not count as a ply. This is one of the
  things that made Scan much stronger at equal nominal depth: about 100 Elo at equal nominal depth. With a king on the board it applies
  only to captures, otherwise a king could move back and forth endlessly.
- **Few moves** (two or three quiet moves): no ply either. Together with a small rule for the table: **+10 ± 6** (self-play, 300,000 nodes
  per move, 4032 games).
- **Threat** extensions (like Scan) are switched off: at 100 ms self-play +2 ± 10, within the noise.
- **Unclear positions.** There are situations that appear on the board a few times per game, rarely in the search tree, and in which the
  evaluation is uncertain. When a line ends up in such a position, it is searched well beyond the horizon, and with a clock the search
  gets some extra time the first time, which becomes smaller during the game. It is mainly insurance: it occurs too rarely to count for
  much in a match (against Scan with 30 s + 0.5 s +17 against +14 without, 2040 games). The idea extends to other uncertain situations;
  which ones, we measure in games (how often, how uncertain the value) and in the search tree (how expensive).

### The leaf: sacrifices with recapture

At the end of the search, in the leaf, the engine first looks at the position as it is (the static evaluation) and then at all captures.
Scan does more in a quiet leaf: sacrifices as well. In AnaDam: only sacrifices after which we can recapture after every reply of the
opponent. That catches the short shots that lie just behind the horizon. At equal depth it is worth a lot: in self-play **+51** at
10 ply, +33 at 12 ply, +24 at 14 ply (fixed depth, 4032 games). On time against Scan at 100 ms: +1 against -12 without (4032 games). At
500 ms it could not be shown: the extra knowledge costs about 0.7 ply. It is on, partly for the iPhone, which gets less deep.

### Combinations: playing them and not walking into them

This part took the most research, and the solution is small in the end. That is why it is described at length here, detours included.

**Why a search tree misses a combination.** A combination is a series of sacrifices and forced captures that yields more at the end than it
cost. A sacrifice together with the capture that answers it we call a **cycle**. After every sacrifice the side that had to capture is a
piece ahead. ProbCut then takes a shallow look, sees a position well above the bar and cuts off, precisely in the nodes the combination runs
through. The reductions make it worse: a sacrifice usually comes late in the move order and is searched one or two ply less deep. An example
from a game against Tavola (24 Dec), with four sacrifices in a row: Tavola saw the win after 20,000 nodes, our search needed 6.4 million.
Without ProbCut and reductions on that one path it was 34,000.

**Two questions at a very different price.**

- *Attacking*: do I have a combination? It always starts at the root, with my own move. There is only one starting point.
- *Defending*: am I walking into a combination of the opponent? It starts half a move later, after my move. To see that every time, you have
  to look after every possible move.

Combinations that start deeper in the tree get nothing extra. When such a position comes closer, the combination ends up at the root by
itself.

**The chain** (since 5 Dec, for both questions). A line of sacrifices and captures that starts at the root continues past the horizon. It
may make one sacrifice of its choice and after that sacrifices following two patterns: a covered sacrifice and a sacrifice that opens a gap.
The idea for those two patterns comes from Scan; the code is our own. We follow the opponent's chain only after our best root move. Against
Scan at 60,000 nodes +122 / +123 with the chain and +117 / +117 without, at 500 ms per move +41 and +37.

**Attacking: no pruning as long as the combination runs** (26 Dec). If our move starts with a sacrifice, ProbCut is off on every path that
then consists only of captures and new sacrifices of ours. At the first ordinary move it goes on again by itself. It is a narrow path, and the
deeper the search, the smaller its share of the tree: on average 5% extra nodes per position at 11 ply, 4% at 13 ply and 2% at 15 and 17 ply
(± 1). In 29 positions in which the search missed a combination of its own at 200,000 nodes, it now found at least a quarter of a piece more
in 18. Five times as many nodes without this rule did so in 13.

**Defending: the same rule, behind a gate** (26 Dec). The same rule can be applied after every move of our own, but that is expensive.
Extra nodes if nothing is pruned on any combination path:

| Positions | 11 ply | 13 ply | 15 ply | 17 ply |
|---|---|---|---|---|
| Middlegame, 20 to 30 pieces | 44% | 32% | 23% | 15% |
| All phases | 30% | 22% | 16% | 12% |

(Averages per position, ± 2.5; 1,000 positions per row, each searched four times with a thousandth of a piece of noise in the evaluation. That
many are needed: with nothing but that noise the total over 100 positions already moves by up to 9% either way.)

And it is rarely needed: in 40,000 positions from our games it made the engine choose another move only 6 times, about once per 110 games.
So we only do it when there is a reason to.

1. **The ordinary search** runs to its end and is not touched. It gives a move, a value and a depth.
2. **The gate** looks only at the move we want to play. Can the opponent then, with nothing but sacrifices and captures, reach something
   that is at least a quarter of a piece better for him than the search says? The attacker may only sacrifice and capture, the defender may
   only capture. That is a very narrow tree: about 1,400 nodes, however deep the search was.
3. **The gate knows what the tree has already seen.** ProbCut first looks at 40% of the depth: whatever lies within that depth it has seen
   before it cuts off. A cycle is 2 ply, plus one ply because the sacrifice may have been reduced. From that follows how many cycles the
   tree has certainly seen. Only a longer combination opens the gate: up to and including 15 ply from 2 cycles, from 16 to 23 ply from 3
   cycles, and from 24 to 30 ply from 4 cycles. Without this limit the gate opened for 3.6% of the moves, and in 78% of those cases it was
   an ordinary exchange: sacrifice, capture, recapture. With the limit it is 0.8%, and not one more combination was missed.
4. **The second tree**, only when the gate opens. All moves are searched again, the original one included, now without ProbCut and without
   reductions on every path of sacrifices and captures from the root. That way one tree judges all moves in the same way, and it decides.
   The table and the history are still filled, so this is fast: on average 0.6 to 0.8 times the nodes of the ordinary search. We only change
   the move if another move is at least a quarter of a piece better in that same tree.

So the gate does not say that a move is bad, only that it is worth looking more closely.

**What "better" means here.** Not what a much deeper search would find, because with enough depth every judgement changes. The criterion is:
which move would the search tree itself choose, if every combination that starts at the root (ours) or directly after our move (the
opponent's) had been played out completely, and the position after it had simply been judged, at the normal depth and with the normal
stopping rule? That is exactly what the second tree computes. So the check does not add a judgement of its own; it only restores what the
pruning had left out. The purest way would be to do every search like that. But the situation is rare and the price high, and with the gate
we get the same choice for a fraction of that price.

Number of 610 positions in which AnaDam again plays the move with which it walked into a combination in a game, with the depth reached in
brackets:

| Nodes per move | No provision | With the chain | Chain, and no pruning on any combination path | Chain and gate |
|---|---|---|---|---|
| 20,000 | 108 (8.0 ply) | 21 (7.5) | 9 (5.9) | **3** (7.5) |
| 60,000 | 93 (10.3 ply) | 11 (9.9) | 1 (8.0) | **3** (9.9) |
| 200,000 | 58 (13.2 ply) | 6 (12.9) | 8 (10.9) | **1** (12.9) |
| 1 million | 13 (17.0 ply) | 1 (17.1) | 7 (15.5) | **1** (17.1) |

Not pruning on any combination path helps too, but costs one and a half to two ply of depth here. From 200,000 nodes per move it goes wrong
more often than with the chain alone. The gate keeps the depth. And in 40,000 ordinary positions from games the other move it produced was
better all 6 times, by 0.7 pieces on average, and never worse (both moves checked with 3 million nodes).

The gate and the second tree together cost 1.1% extra nodes at 200,000 nodes per move and 0.5% at a million. In games no difference can be
measured (against Scan, 200,000 nodes per move, 8,064 games: +93 with and +97 without, ± 4); it occurs too rarely for that. It is an
insurance, and a cheap one.

In rules, for anyone who wants to rebuild it:

    sacrifice         a move that is not a capture and after which the other
                      side must capture
    combination path  starts at the root with our sacrifice (attacking), or with
                      a sacrifice in reply to our move (defending); runs on as
                      long as every move is a capture, or a new sacrifice by the
                      side that started

    in a node on a combination path:
      ordinary tree, attacking    no ProbCut
      ordinary tree, defending    nothing special
      second tree, both           no ProbCut, no reduction, a separate key in the
                                  table; of what the ordinary tree stored there
                                  only the move, not the value

    after the ordinary search (depth d, N nodes, chosen move M with value v):
      seen = max(1, (0.4 * (d - 1)) / 3)            every step rounded down
      if gate(position after M, bar = 0.25 - v, seen):
        for depth d - 8 up to and including d, together at most 3 N nodes:
          search all root moves in the second tree, M first
        B = the best move of the last depth that was completed
        play B if value(B) >= value(M) + 0.25, otherwise M

    gate(position, bar, seen):         does not use or fill the table or history
      attacker (to move)      must capture: all captures; otherwise only
                              sacrifices, at most 6 on a path
      defender                all captures; every capture must end badly
      nobody has to capture   good for the attacker if a 4-ply search reaches the
                              bar; or if he wins a piece, gets a king or gets a
                              man close to the promotion line and that search
                              stays at most 1 piece below the bar
      open                    if that works with a branch of more than 'seen'
                              sacrifices

With variation (choosing between nearly equal moves) the choice is made first, and only that move passes the gate. Every search after the
ordinary one has a hard limit in nodes or time.

**What did not work along the way.** We built, measured and discarded these forms:

| Form | What went wrong |
|------|----------|
| A separate searcher that immediately plays a combination of its own (November, and again on 25 Dec) | It judges the final position with 4 or 5 ply, the tree with 15. Against Ares that cost 3 to 4 games. In 40,000 positions it played a combination of its own 167 times: 18 times better than the move of the tree, 60 times worse |
| Checking after every depth instead of once at the end | The check left traces in the table and the history. Of 1,504 changed moves 1,313 were without any combination having been found. A check that finds nothing may change nothing |
| Following the opponent's chain after every root move, not only after the best | +104 / +105 against +115 / +117 (against Scan, 60,000 nodes) |
| Rejecting the move and computing separately how bad it is | Just as good, but a lot of extra code, and without a limit it got stuck in an endgame |
| Letting the combination path in the second tree cost no depth | The tree explodes: in 33 of 35 cases not finished within its nodes |
| In the second tree only the path that was found deeper | Then you see only one order of the sacrifices. A-B-C was found, but C-B-A may be worse |
| Confirming the final position in the gate with 6 or 8 ply instead of 4 | The gate opens less often, but becomes more expensive itself: together 2.4% and 2.9% instead of 2.3% |

### Parallel search

With more threads the engine splits the search tree: after the first move of a node (which is usually the best) other threads may take the
remaining moves ("young brothers wait"). On the Mac: 6 threads 4.4 times and 12 threads 6.8 times as fast as 1 thread. 6 threads against
1 at 50 ms per move: **+109 ± 20** (600 games). The simple form in which all threads search the same tree and only share the table gave
+34 ± 20 in the same setup; it has been removed.

With today's much narrower tree (history, reductions) there is less to share per node. On the 16-core PC up to 19 ply with 1 / 2 / 4 / 8
threads: 34.5 / 21.1 / 13.5 / 11.1 seconds. The loss is mainly in extra nodes for the same depth, not in waiting: helper threads are idle 2
to 10% of the time.

How many threads are useful depends strongly on the processor. The 16-core PC (AMD Ryzen 9 9955HX) has two groups of 8 cores, each with its
own 32 MB cache. 8 threads on one group took 9.85 seconds, 4 + 4 spread over the two groups 13.5: the shared transposition table and the
split points then have to travel between two caches. So with more threads the engine puts all search threads on the cores of one cache
group, one core per thread (Linux and Windows; macOS does not allow it). After that: 4 / 8 / 16 threads 14.3 / 9.4 / 10.3 seconds, against
15.4 / 10.9 / 11.8 without. More threads than a group has cores brings nothing here. On the Mac (M3 Max) more than 4 threads barely helps
(at 200 ms per position 21.2 / 23.5 / 23.8 ply with 1 / 4 / 12 threads). On the laptop (Ryzen AI 9 HX 370, with 4 fast and 8 compact
cores) 12 threads were fastest (1.8 times one thread), 24 slower again.

### Speed

A few things made the engine considerably faster, each time with exactly the same search result (same nodes, same values):

- **Prefetching**: fetching the table slot for the next move from memory while the previous one is still being searched, aligning the
  table neatly on cache lines and using large memory pages on Linux: together 15 to 20% less time.
- **A lazy evaluation**: if the cheap estimate lies far outside the window, the expensive part is skipped. Switching it off gained a
  little at fixed nodes (+122 / +127 against +120 / +118 at 60,000), but on time it was equal, so it stayed on. Since
  25 Dec it is off: the cheap estimate no longer knows what a king is worth (see "The shape now").
- **Profile-guided optimisation** (PGO): the compiler optimises with a profile of a real search. With the first evaluation 7 to 9% less
  time; with the layer of chapters 4 and 5 no longer, so the release does not use it.

### What did not work

| Idea | Result | Measured |
|----------|----|------|
| Skipping quiet moves after the best half | -58 ± 10 | self-play, 100 ms |
| Not searching a sacrifice that loses a piece net | -60 ± 11 | self-play, 100 ms |
| A whole node one ply less deep if the static eval is far below alpha | -27 and -34 ± 12 | self-play, fixed depth 8 |
| A rule on the static eval for the reduction | -8 ± 5 | self-play, fixed depth 10 |
| A learned reduction (small network) | +111 / +105 against +120 | against Scan, 60,000 nodes |
| Searching forced lines past the horizon | -6 against -4 | against Scan, 500 ms |
| Extending the runner (breakthrough) | -31 ± 14 | self-play, 500 ms |
| Extending every position with a first king by 2 ply | +102 against +120 | against Scan, 60,000 nodes |
| Skipping all king moves to a dead line (not only close to the leaf) | +104 against +118 | against Scan, 60,000 nodes |
| A waiting king as a "pass" (null move) | +88 against +90 | against Scan, 200,000 nodes |
| A follow-up search after the table move (ETC) | equal, no time gain | nodes and time |
| Stopping earlier with a stable best move | +19 to +24 against +23 | against Scan, 20 s + 0.2 s |
| More time when the value swings | +14 / +30 against +15 / +28 | against Scan, 20 s + 0.2 s |
| A narrow window around the previous value (aspiration, half a piece) | +121 / +124 against +121 / +121 | against Scan, 60,000 nodes |
| Choosing the sharpest of the nearly equal moves at the root | +79 (within 0.016 pieces) and +57 (within 0.05) against +84 | against Scan, 200,000 nodes |
| The same, the calmest | +79 and +49 against +84 | against Scan, 200,000 nodes |

A recurring pattern: a rule that saves many nodes at fixed depth often loses on time, because the very moves it leaves out are the
combinations and sacrifices. The work in a search tree is not in the nodes that cut off, but in the proof that nothing is better.

On playing sharply: a small network on the numbers of the layer can predict quite well whether a position around 0 will still be decided.
Against Scan, with 20 to 27 pieces, AnaDam won 10% of the games from the calmest fifth and 44% from the sharpest, with about 1% losses
everywhere. Yet steering towards it brought nothing: deviating from the best move costs more than the sharpness yields.

## 3. The first evaluation: blocks of 4x6

The evaluation says how good a position is without calculating further, in pieces: +1.00 is a piece up. It is called millions of times
per second in the leaves of the search tree. In the first part of the project it was a sum of tables and terms.

### Hand-made terms (late October)

We started with ten or so terms a draughts player would name: material, the king, mobility, the back row, tempo, the centre, pairs, a free
runner (a piece that can no longer be stopped), the king's mobility. We found the weights with SPSA in self-play: thousands of games in
which the numbers change a little each time. Against the first estimate by hand: +80 at 4 ply and +90 at 6 ply (fixed depth, 1000 games,
± 15).

Then came patterns that are not easy to weigh by hand: **triangles** (own and enemy pieces in the triangle behind a contact square)
+35 ± 11, and the **cone** (can an advanced piece still be stopped?) +46 ± 12, both in self-play at 20 ms per move.

An early lesson: **predicting better is not playing better.** Fitting all weights at once on the result of games (Texel tuning) gave a
lower error on the control set, but played **-64 ± 11** worse (self-play, 20 ms). What did work: learning on the **search value**, the
value a search of a few ply gives the position. Rule of thumb: learn from the search value what the search can see, from the result what
lies beyond it.

### Blocks: a table per configuration

A **block** is a rectangle on the board. Each square in the block has three states (empty, white, black), so a block of 12 squares has
3^12 = 531,441 configurations. For each configuration there is a number in a table, learned from millions of positions. This way the
evaluation learns shapes that no draughts player would describe with a term: which pieces support each other, what is locked, where a shot
threatens.

The first blocks were 3 rows of 8 squares. At fixed depth 8 they won +42 ± 13, but at 20 ms per move they lost -9 ± 11: they made every
evaluation 1.45 times as expensive. Only when the index of a block came from a table per board row (one lookup per row instead of per
square) did they become a gain: **+51 ± 15** at 500 ms per move and +53 ± 15 at 1 second (self-play, 31 Oct). Knowledge pays more the more
thinking time there is.

### Scan's layout, and where the gap was

Scan does this too, and its evaluation is public. According to its source code (eval.cpp): 8 overlapping rectangles of 4 columns by 6 rows,
so 12 squares and 3^12 configurations per table, with one value for the middlegame and one for the endgame. Besides that material, a table
for the king, the king's mobility, the balance between left and right, and a rule for drawish material. Its tables have a value for almost
every configuration, including configurations that never occur in games.

On 31 Oct we stood at **-333 ± 18** against Scan at 100 ms per move (13.5 against 24.0 ply). To separate eval and search, we played at
equal depth against Scan with handicap 1. That is a setting of the lidraughts version of Scan: its quiescence search then only does
captures in the leaves, like ours did then. There we lost -128 (8 ply) and -114 (10 ply). Then we built a test version of **our search
with Scan's evaluation**: +11 ± 17 at 8 ply and +57 ± 16 at 10 ply against the same Scan. The difference at equal depth was therefore
entirely in the evaluation, and not in a single term, but in the whole: an evaluation learned as a whole, with tables that have a
reasonable value everywhere.

That led to the steps of the following weeks:

- **Full coverage.** Every configuration of a 4x6 block gets a value as the sum of the 3x3 squares inside it, plus a correction for
  configurations that occur often enough. Against the 3x8 blocks: **+60 ± 11** at 100 ms and **+55 ± 15** at 500 ms (self-play, 31 Oct).
- **Kings out of the blocks.** A block only looks at the men; a king is here now and there next, and the search takes care of its influence.
  Learned again together with the king weights: equal (-1 ± 11 at 100 ms), but simpler.
- **Blocks per phase**: one table for the middlegame and one for the endgame, blended smoothly by the number of pieces. With new labels:
  **+58 ± 11** at 100 ms and +53 ± 14 at 500 ms (self-play, 1 Nov).
- **Twelve blocks**: Scan's eight plus four blocks in the middle of the board: +32 ± 12 (self-play, fixed depth 8).
- **Who is to move.** The same configuration is worth more if you are to move. Separate tables for "to move" and "not to move"
  overshot (-10 ± 12); the average plus a share (alpha) of the difference worked: +33 ± 12 at fixed depth 8, +11 ± 10 at 100 ms.

In early November the evaluation was: 12 blocks of 4x6, in 4 phases, per side to move, with material, kings, runners, triangle and cone
alongside.

### The material table

Material is how many men and kings each side has. Our labels (the search values we learn from) strongly **overestimate an advantage
with kings on both sides**. An example from 4 million game positions: three kings and a piece against two kings scores 50% in reality, the
label says 96%. Scan's search value at 16 ply also says 94%. Learning on such labels teaches the wrong lesson.

The **material table** puts all material into one lookup: per balance (kings 0-3 and men 0-20 per side) a factor and an offset that adjust
the rest of the evaluation, learned on the **result** of games. With a lot of drawish material it therefore scales the evaluation down.
Against Scan at 100 ms (4032 games, 12-13 Nov): without -98, with Scan's own draw rule -79, with the material table **-71**; in
self-play at fixed depth 10 **+21 ± 5**.

### The centre

Where did Scan see something we did not? At 116 moments from our lost games Scan saw an advantage and we did not. In 82 of them our search
with Scan's evaluation already saw it at 1 ply: not a question of depth. The pattern: the opponent occupies the centre in our half
(squares 27-29, supported from 22-23), we are pushed back. Scan gives about 0.16 piece per extra piece on those squares. In AnaDam a learned
term for the centre cancelled out what the blocks saw. Our suspicion: self-reinforcement, because we learn on labels from our own search.
Leaving out the term did not make it better (-113 ± 6, self-play, fixed depth 10): it kept the evaluation in balance with the blocks. The
problem was in the whole, and that is why we looked for a form that learns the whole (chapter 4).

### Where it ended

With the new search rules from chapter 2 this evaluation stood just below Scan in mid-November: at 100 ms per move **-12 ± 6** (16-core
PC, 4032 games), at 500 ms per move **-8 ± 9** (2040 games). After a correction of the measurement setup (the error margin, and Scan's use
of time) it was **-4** at 500 ms: close to Scan, with 1.4 times as much thinking time.

Then it got stuck. Every step that gained against ourselves was equal or a step back against Scan. The road from -333 to -4 came mostly
from outside: Scan's search ideas, the material table on the result, speed. With a lot of tuning Scan's level might have been reachable,
but we also wanted to try something new: a small neural layer, in the spirit of NNUE from chess.

### What did not work

| Idea | Result | Measured |
|----------|----|------|
| Fitting all weights on the result | -64 ± 11 | self-play, 20 ms |
| Blocks of 3x10 instead of 3x8 | -12 ± 11 | self-play, 100 ms |
| Phase tables with hard boundaries instead of smooth | -19 ± 11 | self-play, 100 ms |
| A fixed bonus for the side to move | -50 and -27 ± 12 | self-play, fixed depth 8 |
| The middle blocks off in the endgame | -14 and -12 ± 6 | self-play, fixed depth 10 |
| Learning the last phase on the result | -29 ± 6 | self-play, fixed depth 10 |
| Labels at 14/15 ply instead of 12/13 | -6 ± 5 | self-play, fixed depth 10 |
| A table per balance of men, on the result | -128 against -74 | against Scan, 100 ms |

## 4. The hybrid step: a single layer

### The idea

A table per block adds the blocks up separately. What does not fit in one block, such as "this wing is strong and that one weak", a sum of
tables does not see. A **layer** can: each block gives not one number but a row of numbers (a vector), all vectors are added up, and only
then is a kink applied. That way blocks can strengthen or cancel each other.

In plain words:

- A block is now a square of **4x4 squares**; it contains 8 playing squares. Each square has three states: empty, an own piece or a piece
  of the other side, seen from one side. A block thus has 3^8 = 6561 configurations.
- For each configuration the layer has a single number and a vector of, for example, 128 numbers (the **width**).
- The evaluation is: the sum of the single numbers, plus the sum of all vectors with a kink (negative numbers become 0), times a fixed
  row of weights.
- After a move only a few squares change. Only the blocks in which a square changed are updated: old vector off, new vector on. That makes
  it fast enough for a search.

This resembles NNUE from chess, but the input is different: not individual pieces on squares, but configurations of a block. The layer uses
the knowledge of the blocks of chapter 3 and adds the interplay.

A pilot outside the engine (19 Nov, 10 million positions without kings): a layer on top of 16 blocks predicted the labels with almost half
the error of the same blocks added up separately (0.0056 against 0.0099).

### Nine or sixteen blocks

There are two natural layouts. **Nine blocks** (rows and columns 1-4, 4-7 and 7-10) overlap little: a square lies in 1.4 blocks on average,
a move touches about 3 blocks. **Sixteen blocks** (starting at row and column 1, 3, 5, 7) overlap more: a square lies in 2.6 blocks, a move
touches about 5. Sixteen predicted about 4% better, but updating per block turned out to be the expensive step, not the width.
Instructions per evaluation in the middlegame, relative to the old blocks: 9 blocks x 64 wide 1.15x, 9 x 128 1.28x, 16 x 64 1.34x. So:
**9 blocks, wide**.

### What was added

- **Who is to move.** The layer calculates twice: from White's side and from Black's side. The output blends both, with a weight (alpha)
  for the side to move: 0.45. The full weight on the side to move was worse (as with the blocks), and so was learning the weight. See
  "Who is to move" below.
- **Kings as input.** In the blocks kings count as empty. That is why the layer gets, per square, an extra row "own king here" and "other
  side's king here". Against Scan at 60,000 nodes: without +33, with +51 (width 128).
- **Fewer separate terms.** The layer took over a lot: balance, the king's mobility, safe moves could go. The evaluation became: the
  material table (chapter 3), a few terms for runners, and the layer.

On 20 Nov the layer became standard: 9 blocks, width 160, with kings. Against Scan at 500 ms per move **+17 / +17** (2040 games per series),
where the old evaluation stood at -4 / -7. For the first time clearly above Scan on time (though with the 1.4 times thinking time from "How
we measure").

### Who is to move

This is one of the points where AnaDam works clearly differently from Scan. Scan gives a position a value from White's side and for Black
only flips the sign: who is to move does not change the value otherwise. In draughts there is no pass, and waiting moves are scarce. The
side to move must do something. Often that is an advantage (a tempo, a capture or sacrifice that is ready), sometimes a disadvantage
(zugzwang). AnaDam therefore makes the value depend on who is to move.

**An example.** White has a man on 32, Black a man on 26, nothing else.

- *White to move:* 32-27. Black now has only one move, 26-31, and White captures 27x36. White wins.
- *Black to move:* 26-31. The men no longer meet, both get a king: a draw.

So the same position is a win or a draw, only because of who is to move. AnaDam's evaluation sees it without searching: +0.26 pieces with
White to move, -0.46 with Black to move. An evaluation that only flips the sign gives the same number both times.

Such a difference is not rare. In the endgame database (2 to 5 men, no kings, random positions in which neither side can capture) the
result depends on who is to move in 19% of the positions: in 17% being to move is better (for example a win instead of a draw), in 2% it
is worse (zugzwang). In 1% the side to move loses, whichever side that is.

**How large the difference is.** Measured on 5 and 6 Nov: the same position searched twice (10 ply), once with White and once with Black
to move.

- In positions from games, being to move was worth 0.28 pieces on average. The median was only 0.03; in 9% it was more than a piece, and
  in 27% being to move was a disadvantage.
- In the leaves of the search tree it was 0.65 pieces on average (median 0.12). Alpha-beta also looks at positions after bad moves, and
  there tactics are often ready for the side to move.
- An evaluation that does not know who is to move was on average 0.4 pieces too low for the side to move in those leaves.
- With a first king (a king and n men against n+2 to n+4 men) it was 1.4 pieces on average at 12 ply (median 0.5; 8 Dec).

**How.** The evaluation knows both points of view. With the blocks these were separate tables for "owner of the block to move" and "not to
move". The first layers calculated twice, from White's side and from Black's side, with the same weights. The output was the average of
both, plus a share (alpha) of the difference in favour of the side to move. Since 25 Dec the layer calculates once, from the side to move
(see "One view instead of two" in chapter 5).

**Why not the whole difference.** If you learn the full difference, the root value swings from iteration to iteration: odd depths give a
different value than even depths. On 1000 positions the value changed from depth to depth by about +0.09 and -0.09 pieces without the side
to move, and by about -0.17 and +0.15 with the full difference. At alpha of about 0.37 the swing was gone. The labels come from a search,
and a search prefers to stop in a leaf that turns out well; with the full difference the evaluation learns that preference as well. What
worked well was below that: 0.25 for the blocks, 0.45 for the layer. So a small swing remains, and that is good: being to move really is
worth something. The form of 25 Dec, with a hidden layer and one view, does use the whole difference and plays at least as well. Why it is
possible there, we have not investigated.

**What it brought.**

- Blocks: +33 ± 12 at fixed depth 8 and +11 ± 10 at 100 ms per move (self-play, 6 Nov).
- Layer (9 blocks, width 32, against Scan at 20,000 nodes): alpha 0 -46, 0.3 -35, 0.6 -36, 1 -54. Both nothing and everything are worse.

**Where it has an effect.**

- *Evaluation:* until 25 Dec two points of view instead of one, and the blend with alpha. That cost work: the layer kept both sums up to
  date.
- *Learning:* the labels come from a search and already contain a preference for the side to move. That is why we do not learn the blend
  (learning alpha was worse) but keep it fixed.
- *Transposition table:* who is to move is part of the key. Flipping a value for the same configuration with the other side to move does not
  work: where we measured it (23 Nov) the flipped value was 0.26 to 0.38 pieces off on average, and more than half a piece in 15 to 27%.
- *First king:* there the difference is largest (1.4 pieces on average). Damping the difference made the evaluation worse there.
- *Search:* the root value differs more from depth to depth. An aspiration window (searching the root with a narrow window around the
  previous value) therefore has to be wider than in a program without the side to move. A window of half a piece saved 14% of the nodes at
  14 ply, but in games it made the engine neither deeper nor stronger. Searching with only even or only odd reductions made no measurable
  difference (+3 ± 8.5).

### Wider, and better learning

**Learning on the GPU.** Training is done in PyTorch on the graphics card of the laptop (Nvidia) or the Mac. Width 128 on 41 million
positions: about 35 seconds per pass over the whole set, 21 passes in a quarter of an hour. On the processor that took hours.

**The width** (same training set of 215 million positions, against Scan at 60,000 nodes): 160 wide +65 / +67, 192 wide +68 / +72, **256 wide
+80 / +80**, 384 wide +77 / +79. On x86 with AVX2, 256 against 160 cost hardly anything (+0.3% instructions), on the Mac (arm) 12.5% per
node.

**Weighting by uncertainty.** We measured where errors in the layer cost the most: if we put noise on it on purpose, it cost the most in
positions where the material is level, and almost nothing where one side is already far ahead. That is why positions count in training
according to how far the material table and the runners are from balance: weight 1 within half a piece, 0.8 up to one and a half pieces,
0.3 up to three pieces, 0.07 beyond. Width 256 without weighting +80 / +80, with weighting **+86 / +87** (against Scan, 60,000 nodes).

**A mix of games.** The training positions come from our own games. We mixed in positions from games against Scan and from games with
unequal strength (in every fourth game one side plays 2 ply less deep, so that mistakes and converted advantages are in there as well).
Width 256 with weighting and mix: **+98 / +100** against Scan at 60,000 nodes; at 500 ms per move **+34** (2040 games), where the layer of
width 160 reached +22. That became the standard on 28 Nov.

Against Kingsrow (version 1.63, without book and database, 1 thread, 500 ms per move) we did not see these steps: all variants +21 to +29.

## 5. A hidden layer

### Why look again

A second layer after the first (a **hidden layer**) makes the evaluation richer: the 2 x 256 numbers after the kink go to 32 numbers, again
with a kink, and then to the output. But that step is an ordinary matrix multiplication, again for every evaluation: 512 x 32 = 16,384
multiplications. That cost depends only on the width, not on the number of blocks. This reverses the trade-off of chapter 4: with a hidden
layer, **16 blocks x 128** is cheaper than 9 blocks x 256, while it has as much input.

The iPhone counts here too: on arm a vector instruction (NEON) handles 8 numbers of 16 bits at once, on x86 (AVX2) 16. What costs hardly
anything on a PC costs twice as much on a phone.

### The shape test

We trained all shapes from scratch on the same set of 108 million positions (3-4 Dec). Against Scan, at 60,000 and at 200,000 nodes per
move:

| Shape | 60,000 nodes | 200,000 nodes |
|---|---|---|
| 9 blocks x 256 (the standard then) | +99 / +103 | +78 |
| 9 x 256, hidden layer 32 | +105 / +111 | +82 |
| **16 x 128, hidden layer 32** | +106 / +108 | +79 |
| 16 x 96, hidden layer 32 | +103 / +104 | |
| 16 x 64, hidden layer 32 | +97 / +98 | |
| 16 x 128 without hidden layer | +98 / +98 | |
| 16 x 64, two hidden layers of 16 | +98 / +95 | |
| 9 x 128, hidden layers 32 and 16 | +101 / +104 | |

The hidden layer is worth about 8 Elo. 16 x 128 and 9 x 256 are equally strong with a hidden layer; directly against each other at 500 ms
per move: +1 ± 8 (self-play, 16-core PC and Mac). But to the same depth 16 x 128 is ~10% faster on x86 and ~25% faster on arm. Hence **16
blocks x 128 with a hidden layer of 32**, with three extra rounds of learning: against Scan at 60,000 nodes **+117 / +117**, at 500 ms per
move **+40** (2040 games, the standard before it +35), against Kingsrow at 500 ms **+37 ± 9** (before +32). Standard since 5 Dec.

### Updating or adding up again

Updating the changed blocks at every move saves computation, but it also requires storing and restoring the sums of the previous
position. With 16 blocks a move touches about 5 on average. We measured both (same nodes, same result): on x86 (AVX2) equally fast, on arm
(NEON) updating is faster. So the engine updates everywhere. In the middlegame on average 5.5 squares and some 16 block vectors change per
evaluation.

### A third layer

Another hidden layer (128 -> 32 -> 32 -> 1) gained about 7 Elo against Scan at 60,000 nodes (+113 / +114), but costs 5% per node. At 500 ms
per move directly: **-1 ± 8** (self-play). No gain; removed. Tried again on 24 Dec on the present layer (192 -> 32 -> 32 -> 1), trained
three times from a different start: against Scan at 200,000 nodes +90 / +85 / +92, without the third layer +96 / +90 / +88. No gain again,
although a difference of a few Elo cannot be seen this way.

### More blocks, narrower vectors

Sixteen blocks of 4x4 with vectors of 128 need as many additions as 25 blocks (those sixteen, plus nine shifted diagonally by one square)
with vectors of 80. A narrower vector makes the step to the hidden layer cheaper. Both trained three times on the same 50 million positions,
with two hidden layers of 64: against Scan at 200,000 nodes +57 / +57 / +52 for the sixteen blocks and +56 / +50 / +57 for the 25. Equally
strong, so we stayed with sixteen.

### One view instead of two

Until 25 Dec the layer read a position twice, from the side to move and from the other side, out of the same table. That seemed necessary
because the value depends on who is to move. But the first view already knows that: it always looks from the side to move. Then what does
the second one add? We trained five forms on the same set, equally long (19 to 23 Dec), and compared the error on positions that did not
take part in the training:

| Form | Error (x 1000) |
|----------|----|
| One view, width 128 | 7.67 |
| Two views out of the same table, width 128 (the form at the time) | 7.29 |
| The second time not the turned board, but for each block a fixed, randomly chosen other row of the table | 6.94 |
| Two views, each with its own table of width 128 | 6.83 |
| **One view, width 256** | 6.90 |

So the second point of view itself contributed nothing: a random other row did better. The gain was in the extra numbers. And because one
row had to play two parts (for the side to move and for the side not to move), something was lost.

In games the difference is small. Each form trained three times, against Scan at 200,000 nodes on average: +85 for the form at the time, +89
for two separate tables of 128, +91 for one view of 192. Directly against the form at the time at 500 ms per move: +2 / +0 / +1 for one view
of 192. We chose that last one: the simplest, and on the Mac 5 to 12% more nodes per second.

### The hidden layer faster

A profile showed that the hidden layer took 19% of the time, mostly because of branches the processor could not predict: after the kink a
large part of the 256 numbers is 0, and the loop skipped those with a test per group. Now the engine first lines up the numbers that are not
0 (via a table per bit mask) and then runs a straight loop without branches. Same result, 12 to 20% less time (x86 12-16%, Mac 20%). The
last step uses an explicit fma instruction, so that x86 and arm give exactly the same numbers.

### The shape now

- 16 blocks of 4x4 (overlapping, every two squares), each with 6561 configurations, plus per square a row for an own king and a king of
  the other side.
- Per configuration a number and a vector of 192 numbers of 16 bits.
- One view: always from the side to move (for Black the board is turned and the colours are swapped). Until 25 Dec there were two views of
  128 numbers from the same table, one for each side. A row then had to serve two purposes, and that learned a little less well.
- A hidden layer 192 -> 32 with a kink, then 32 -> 1.
- Together about **20 million numbers**, 40 MB, compressed (zstd) 21 MB. They are inside the program itself.
- Alongside: the material table and a few weights for runners. Since 25 Dec the material table only values men; what a king is worth is learned
  by the layer. A small correction per number of kings and men on both sides is fitted on results of games played out.

## 6. Learning

### What we learn from

A training position has a **label**: the value that a search of 8 to 12 ply with the best version of that moment gives it. Not the result of
the game: that is coarse (win, draw, loss) and depends on all the mistakes made later on. A search value is more nuanced and says what the
engine sees with a little more depth. That way the evaluation learns to see at a glance what would otherwise take 8 to 12 ply of
calculation.

About 95% of the positions come from the **search tree**: leaves of searches in games, the positions the evaluation gets to see in practice.
About 5% are positions from played games. For a round of new games the engine plays itself at 10 ply, from balanced openings; in every
fourth game one side plays 2 ply less deep. The position of every 2000th leaf is kept. With the blocks of chapter 3 we left out positions
with 5 pieces or fewer: there the endgame database decides anyway, and thousands of database draws with label 0 taught the evaluation that
kings are worth nothing in the endgame.

### Rounds

Labels from an older version are less good than those of the newest. That is why it goes in **rounds**: relabel with the newest version,
learn again, and measure. The training set grew from 15 million positions (19 Nov) via 68 million to over 200 million. Relabelling at 12 ply
manages 16 to 30 positions per second per process; the whole set takes a day or more on three machines together. With the blocks of chapter
3 a round brought about +12 (self-play, fixed depth 10). With the layer it was smaller: the relabelled set against the old one at 500 ms per
move +4 (self-play, six series on three machines).

In mid-December we started with a new set: 192 million positions from self-play from ten random moves. We use half of them (see below), and
the same positions once more with the other side to move if that side cannot capture: 186 million in total. The ten random moves matter.
With six random moves every opening played itself out in the same way at fixed nodes, and only 7 to 8% of the positions per ply were
different. With ten it was 65 to 68%.

### A selection from the set

Not every position teaches as much. We select positions with a probability according to how far off the layer is (at least 0.1) and weight
them in training by 1 divided by that probability, so that the average is right. Half the set (108 million positions) covers 99% of the
error. Against Scan at 60,000 nodes (width 128): everything +64, half +62, a third +56. Learning with half is twice as fast and costs
almost nothing. Without the weighting the selection was worse than random.

### Deeper labels no longer pay

The same 8.5 million positions, width 128, against Scan at 60,000 nodes: the old label +28 / +28, labelled at 12 ply +34 / +36, at 14 ply
+32 / +35. There is nothing left between 12 and 14 ply; more positions help more than deeper labels. But shallow labels with many more
positions in the same computing time do not catch up either: a whole round at 4 ply gave +85 / +87, against +98 / +100 for the standard.

**Only the restless positions deeper** (10 Dec) does work. Labelling at 8 ply takes a little over a quarter of the time of 12 ply. Where a
deeper label will turn out differently can be seen in advance: from how much the values at 4, 6 and 8 ply differ. The most restless 20% of
the positions catch 76% of the shift between 12 and 14 ply. Again on 8 million positions, width 128, against Scan at 60,000 nodes:
everything at 12 ply +23 / +24, everything at 8 ply with the most restless 10% at 14 ply +26 / +28, with the most restless 20% +29 / +26. So
at least as good, in an estimated half of the computing time.

### What did not work

| Idea | Result | Measured |
|----------|----|------|
| Half of the target on the result | +95 / +96 against +98 / +100 | against Scan, 60,000 nodes |
| A positional label (search value minus the change in material) | -68 / -69 against +59 / +61 | against Scan, 60,000 nodes |
| The label of a position later in the game | -27 ± 5 | self-play, fixed depth 10 (first evaluation) |
| Extra positions around the turning points in games | +116 / +118 against +117 / +117 | against Scan, 60,000 nodes |
| Adding positions from games against Kingsrow | equal | against Scan and Kingsrow, 500 ms |
| Adding the quiet siblings of each position | +39 / +41 against +64 / +68 | against Scan, 60,000 nodes |
| Separate tables per phase in the layer | +70 to +78 against +78 / +81 | against Scan, 60,000 nodes |
| Averaging labels from several rounds | within the noise | against Scan, 60,000 nodes |
| Giving balanced positions more weight | +55 (light) and +41 (strong) against +53 | against Scan, 200,000 nodes |
| Adding games from unbalanced openings | +86 / +90 / +88 against +96 / +90 / +88 | against Scan, 200,000 nodes |
| A separate hidden layer for positions without a king, with a king on one side and with kings on both sides | +89 / +88 / +89 against +96 / +90 / +88 | against Scan, 200,000 nodes |
| A separate layer as soon as there is a king on the board in the game | +89 / +92 / +89 against +91 / +89 / +89 | against Scan, 200,000 nodes |

The result as training target was tried twice, with the blocks and with the layer, and both times it lost. Learning on the result of our own
games preserves the weaknesses with which those games were played. Only for the material (the material table) did the result work: there the
labels are demonstrably off.

**Agreement with other programs does not predict strength.** When we gave balanced positions more weight, the judgement of the layer came
much closer to that of three other strong programs: the rank correlation went from 0.70 to 0.75 (light weighting) and 0.81 (strong). In
games the light weighting was equal and the strong one 12 Elo worse. It is the same with the training error: larger tables lower it, because
they learn more by heart, without playing any stronger. We use such measures to find mistakes. Which form is better, only games can tell.

## 7. The endgame database

### What is in it

For every position with at most 6 pieces the database knows whether it is a win, a draw or a loss (for the side to move). There is one
table per distribution of material, for example one white man and two white kings against one black king. A position gets a number from
the places of the pieces (white men on 6-50, black men on 1-45, kings on 1-50), and the table holds **2 bits** per number: win, draw, loss
or invalid. Black to move is mirrored to White to move.

Up to and including 6 pieces that is 58.6 billion places, 14.6 GB of 2-bit values. Compressed it is 155 tables and about 1 GB (a separate
download). Up to and including 5 pieces it is 35 MB; that is in every package and in the app.

### Playing tables: without capture positions

The engine never looks up a position in which the side to move must capture: it captures first. In almost half of the places a capture is
compulsory (up to and including 5 pieces only 48% is quiet). Those places stay in the numbering, so that a lookup remains a simple
calculation, but they get the value of the position before them. That gives long runs of the same value, which compress almost for free.
Alternatives we measured: removing the capture positions from the numbering as well (52 MB up to and including 5 pieces, and every lookup
2.1 µs because of the recounting) and also leaving out the positions in which the other side can capture (39% smaller, but the search then
has to work out those positions itself). We stayed with the simple form.

### Compression and lookup

Each table is divided into blocks of 4 kB (16,384 positions), each compressed separately with zstd at level 19. A higher level makes it
smaller and does not make decompression slower. The file is only read (memory-mapped), so processes share one copy in memory. Each thread
has its own cache of decompressed blocks, without locks. A lookup in a block that has already been decompressed costs 0.04 µs, the first
time in a block 3.4 µs. A larger cache (16,384 instead of 256 blocks) made endgames with a king more than 30% faster: 11.6 to 7.9 seconds
on a test set, with exactly the same nodes.

The search looks up the database in every node with few enough pieces, before the transposition table. A draw is 0 at once. A win becomes a
very large value plus the normal evaluation, so that the engine also looks for progress in a won position.

**If only king moves without a capture have been made since the root**, a win or loss according to the database does not stop the search.
The engine then goes on calculating itself, with repetition and the draw rules, because the database does not know those. Only the result is
fixed: a win stays above 0, a loss stays below it. If it stopped at once, every winning move in a won king ending would be equally good, and
it would throw the win away through repetition or the 25-move rule.

**A mistake that was there for almost two months.** From 30 October to 26 December the engine did not look up the database in those nodes at
all. So it did not see either that a king move gave away a draw. An example from a game against Scan: White has a king on 45, Black has
kings on 6 and 19 and a man on 35, and it is White's move. According to the database 45-34, 45-29, 45-18 and 45-12 hold the draw, and 45-7,
45-1 and 45-50 lose. The engine gave all moves about -2.5 men and played 45-7. Now it sees after 7,500 nodes that 45-29 is a draw.

| Against Scan, 200,000 nodes per move, 8064 games | Won | Lost | Lost from a database draw | Elo |
|------------------------------|-----|-----|----------|------|
| Both with a database up to 5 pieces, before the repair | 2174 | 69 | 32 | +93 ± 4 |
| Same, after it | 2167 | **37** | **0** | +94 ± 4 |
| Only AnaDam with a database, before the repair | 2405 | 53 | 20 | +104 ± 4 |
| Same, after it | 2449 | **30** | **0** | +108 ± 4 |

In Elo this is within the margin. What matters is the losses: they are halved, while the number of wins stays the same. Counting a draw in
these nodes as an eighth of the evaluation instead of 0 did not help (+94 and +104).

### Building and checking

The tables were built retrogradely, from small to large. No move is a loss. A move to a loss for the other side is a win. If all moves lead
to a win for the other side, it is a loss. That repeats until nothing changes any more; the rest is a draw. Up to and including 5 pieces
that took 310 seconds on 16 threads. A laptop built the tables with 6 pieces in a few hours, with at most 3.8 GB of memory: only the table
being built and the tables it can lead to are in memory.

Checked with a separate solver for kings only (up to and including 3 against 1, the same numbers) and a separate check that compares the
value of every position with that of the moves after it: 0 errors in 1.57 billion positions with 5 pieces and 0 in 46.2 billion with 6.

### In how many moves

The database only knows win, draw or loss. For "White wins in 4 moves" and the path the GUI shows, there are separate **distance files**.
For every won or lost quiet position there is one byte: the distance to the end divided by N (N = 12 ply), rounded down. The exact
distance follows from a short search of at most N ply between the labels: the winner only looks at moves that win according to the
database, the loser at all moves. Up to and including 5 pieces that is 41.6 MB; a lookup takes 4.7 ms on average, 99% within 0.09
seconds. On 42,000 test positions it gave 0 differences from the real distance. For 6 pieces there are distance files of 1.5 GB, a separate
download. A table with the best move per position (200-400 MB) and a full distance per position (170 MB) were dropped.

The search does not use the distances, only the GUI does.

### What it brings

In self-play at 20 ms per move (2016 games, 30 Oct): the database up to and including 5 pieces against without **+14 ± 11**; up to and
including 6 pieces against up to and including 5 **+21 ± 11**, but only after the search kept track of repetition and the draw rules itself
(without that, first -18 ± 10: the engine won a database position and then drew it). Until mid-December the matches against Scan are
**without** a database on both sides, since 17 Dec with the positions of up to 5 pieces on both sides. For Scan that makes a difference of
about 12 Elo (AnaDam +126 / +124 without its database, +114 / +113 with it).

## 8. Where it stands

### Against Scan, over time

Always Scan without book and without database, 1 thread, with its own time management (see "How we measure"); AnaDam also on 1 thread,
without database. Openings of four random moves, game pairs.

| Date | What changed | Time per move | Games | Against Scan |
|------|----------|-----|----|-------|
| 31 Oct | first blocks | 100 ms | | **-333 ± 18** (13.5 against 24.0 ply) |
| 7 Nov | history, Scan's LMR, blocks per side to move | 100 ms | 2016 | -164 ± 12 (18.1 against 22.2 ply) |
| 13 Nov | material table | 100 ms | 4032 | -66 ± 7 |
| 14 Nov | table rules, ProbCut, single move | 100 ms | 4032 | -16 ± 6 |
| 14 Nov | same | 500 ms | 2040 | -8 ± 9 |
| 19 Nov | cleaned-up eval, new measurement setup | 500 ms | 2040 | -4 (spread ± 4) |
| 21 Nov | the layer (9 blocks x 160) | 500 ms | 2040 | **+17 / +17** |
| 28 Nov | width 256, weighting, mix | 500 ms | 2040 | +34 |
| 5 Dec | 16 blocks x 128 with hidden layer | 500 ms | 2040 | **+40** |
| 6 Dec | with the chain (combinations) | 500 ms | 2040 | **+41** |
| 13 Dec | clock, balanced openings, extension in unclear positions | 30 s + 0.5 s | 2040 | **+17** (spread ± 3) |

The ± in this table comes from the notes and is about twice too wide (see "How we measure"); at 500 ms and 2040 games the real spread is
about ± 4 to 5. And in these matches AnaDam had 1.4 to 1.5 times as much thinking time as Scan used; with its full time Scan is about
4 Elo stronger. With balanced openings (instead of random ones) it was **+31 ± 5** on 6 Dec: 185 wins, 1824 draws, 7 losses (2016
games, 500 ms, Mac).

At fixed nodes (60,000 per move, Scan 1.3 times as many, 16,128 games) it went from -23 (19 Nov) via +50 (20 Nov) to **+117 / +122**
(5 Dec).

### Against other programs

| Date | Opponent | Setup | Games | Result (AnaDam) | Played by |
|------|------------|-------|-----|---------|------|
| 25 Dec | Kingsrow 1.63, balanced openings; AnaDam with database up to 5 pieces, Kingsrow without; the version of 13 Dec: +41 ± 5 | 500 ms per move | 2040 | **+43 ± 5** Elo | Jimmy Venema |
| 8 Dec | Kingsrow 1.63, without book and database, 1 thread | 500 ms per move | 2016 | **+41 ± 9** Elo | Jimmy Venema |
| 5 Dec | Kingsrow 1.63, without book and database, 1 thread | 500 ms per move | 2016 | +37 ± 9 Elo | Jimmy Venema |
| 3 Dec | GWD 8.1299, both with a database up to and including 6 pieces | 500 ms per move | 2016 | **+46 ± 9** Elo | Jimmy Venema |
| 3 Dec | GWD 8.1299 | 100 ms per move | 2040 | +101 ± 10 Elo | Jimmy Venema |
| 30 Nov | Ares, AnaDam of 30 Nov | 30 s + 0.5 s per move | 660 | 1 win, 649 draws, 10 losses | Joost Buijs |
| 2 Dec | Ares, AnaDam of 1 Dec (database up to and including 6) | 30 s + 0.5 s per move | 660 | 1 win, 658 draws, 1 loss | Joost Buijs |
| 2 Dec | Kingsrow (setting not stated) | 30 s + 0.5 s per move | 660 | 13 wins, 644 draws, 3 losses | Joost Buijs |
| 8 Dec | Ares, AnaDam of 6 Dec | 30 s + 0.5 s per move | 660 | 5 wins, 651 draws, 4 losses | Joost Buijs |
| 1 Dec | Damage 18.1, AnaDam of 30 Nov without database | 80 moves in 1 minute | 158 | 5 wins, 152 draws, 1 loss | Bert Tuyt |
| 2 Dec | Damage 18.1, AnaDam of 1 Dec with database up to and including 6 | 80 moves in 1 minute | 158 | 6 wins, 152 draws, 0 losses | Bert Tuyt |
| 7 Dec | Damage 18.1 with a new network | | 158 | 3 wins, 154 draws, 1 loss | Bert Tuyt |
| 1 Dec | Moby Dam, the engine without board via DXP | 80 moves in 1 minute | 660 | 66 wins, 456 draws, 3 losses (135 without result) | Harm Jetten |

In the matches on the forum the opponents played with their own settings and on their own computers; they are short and therefore give a
rough impression. What stands out: against Ares and Damage almost everything ends in a draw. Of the 10 losses against Ares on 30 Nov, 3 to
4 came from the old combination searcher (chapter 2). With the version of 1 Dec and the database up to and including 6 pieces it was 1-1.

### What is still ahead

- **A new learning round** with the present layer. The labels it was trained on still come from an earlier version. With it, again, games
  from unbalanced openings, which are decided twice as often (39% against 19%). A first attempt with those did not bring a gain yet.
- **The layers after the blocks.** Other strong programs use more of them: Ares 64 -> 32 -> 32 -> 1 and Pandora (first called Damocles) 96
  -> 64 -> 64 -> 3, according to their makers on the forum. For us a third layer has brought nothing so far, but a second layer of 64 has
  not yet been tested in games on the whole training set.
- **More unclear situations** under the extension (see Extensions), each with its own measure of how far and how much extra time.
- **Threads to the processor**: limiting the number of threads to what the processor really uses (one cache group of cores), instead of all
  cores.
- **Strength and time.** A step that wins at fixed nodes is often equal on time: the evaluation gets better, but also more expensive.
