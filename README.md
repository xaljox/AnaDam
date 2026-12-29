# AnaDam

AnaDam is a program for international draughts (10x10). You can play against
it, analyse positions, and let it play other draughts programs.

This repository holds the downloads and is the place to report problems.
The source code is not public.

## Download

Get the latest version from the [Releases](../../releases) page.

| File | For |
|---|---|
| `AnaDamSetup-<version>-x64.exe` | Windows 10 or 11, 64-bit: installer |
| `AnaDam-windows-x64-<version>.zip` | the same program as a zip file, no installation |
| `AnaDam-linux-x64-<version>.tar.gz` | Linux, 64-bit (x86-64), no installation |
| `AnaDam-macos-arm64-<version>.zip` | macOS 13 or newer on Apple Silicon (M1 and later), no installation |
| `AnaDam-egtb6.zip` | optional: endgame database up to 6 pieces (1 GB) |
| `AnaDam-egtb6-labels.zip` | optional: distances for the 6-piece database (1.5 GB), "wins in X moves" and the way through |

An iPhone and iPad version is in beta test; see the thread on [damforum.nl](https://damforum.nl/viewtopic.php?t=8924).

## Windows: install and start

With the installer: start `AnaDamSetup-<version>-x64.exe` and follow the
steps. It installs for your own account only and does not ask for
administrator rights. AnaDam is then in the Start menu; remove it again
under Windows Settings > Apps.

With the zip file: unzip it anywhere, for example in your Documents folder,
and start `AnaDam.exe` in the unzipped folder. Nothing is written outside
that folder. To remove AnaDam, delete the folder.

In both cases the settings are kept in the registry
(`HKEY_CURRENT_USER\Software\xaljox\Dammen64`).

Windows may show a "Windows protected your PC" message the first time,
because the program is not signed. Choose "More info" and then "Run anyway".

Your computer needs a processor with AVX2 (Intel from 2013, AMD from 2015).
On an older processor the program will not start.

## Linux: unpack and start

Unpack `AnaDam-linux-x64-<version>.tar.gz` anywhere and start `AnaDam` in the
unpacked folder (`./AnaDam` in a terminal, or double-click it in the file
manager). Nothing is written outside that folder, except the settings in
`~/.config/xaljox/Dammen64.conf`. To remove AnaDam, delete the folder.

It needs a 64-bit Linux with glibc 2.35 or newer (Ubuntu 22.04, Debian 12,
Fedora 36 and later) and the usual desktop libraries. If it does not start,
install the X11 cursor library: `sudo apt install libxcb-cursor0` (Debian,
Ubuntu) or `sudo dnf install xcb-util-cursor` (Fedora). The processor needs
AVX2, as on Windows. The engine without the board is `anadam-engine`.

## macOS: unpack and start

Unzip `AnaDam-macos-arm64-<version>.zip` and move the folder `AnaDam` where
you like, for example to Applications. The program is not signed by Apple,
so the first time macOS refuses to open it: right-click (or Control-click)
`AnaDam.app`, choose Open, and confirm. If macOS says the app is damaged,
run once in Terminal: `xattr -dr com.apple.quarantine <path to the AnaDam folder>`.
It needs a Mac with Apple Silicon (M1 or later) and macOS 13 or newer. The
engine without the board is `anadam-engine` in the same folder.

## What it does

- Play against the computer. "Normal" has 8 levels, from beginner to strong.
  "Pro" lets you set thinking time or search depth, the number of threads and
  pondering.
- A built-in opening book (about 92,000 positions); in Pro it can be switched
  off under Settings > Play > Opening book.
- Analysis of any position, and a hint when you are stuck.
- A graph of the game, which shows where the evaluation jumped.
- Set up a position, or load and copy it as FEN.
- Play other programs over DXP (DamExchange): Settings > Play > Pro, set
  "Engine white" or "Engine black" to DXP.
- A 5-piece endgame database is included (folder `egtb`). When the game is
  decided by the database, AnaDam shows in how many moves, and you can step
  through the way it is played out.
- English, Dutch and French.

## Documentation

- User manual: [English](docs/AnaDam-manual.pdf), [Nederlands](docs/AnaDam-handleiding.pdf). Installing,
  playing, hint and move values, the graph, the settings, editing positions, DXP and the engine without the board.
- How the engine works, for draughts players and programmers: English ([read here](docs/AnaDam-architecture.md),
  [PDF](docs/AnaDam-architecture.pdf)), Nederlands ([hier lezen](docs/AnaDam-architectuur.md),
  [PDF](docs/AnaDam-architectuur.pdf)). The board, the search, the evaluation, learning, the endgame
  database and match results, including what did not work.

## Endgame database with 6 pieces

The download includes the endgame database up to 5 pieces. The database up
to 6 pieces is a separate download, because it is 1 GB:

1. Download `AnaDam-egtb6.zip` and unzip it anywhere; you get a folder
   `egtb6`. It contains all tables from 2 to 6 pieces.
2. Optional: download `AnaDam-egtb6-labels.zip` and unzip it into the same
   folder `egtb6` (files `*.egtb.zd`, 1.5 GB). With them AnaDam also shows
   in how many moves a 6-piece position is won and the way it is played
   out; without them it only shows won, lost or draw. These files replace
   nothing in the standard installation.
3. In AnaDam open Settings > Play, choose Pro, and at "Database" press
   "Choose…" and select the folder `egtb6`.

AnaDam remembers the folder. It is even simpler to put the folder `egtb6`
next to `AnaDam.exe`: both the program and the engine without the board then
use it by themselves (the engine prints which tables it found). For the
engine you can also name a folder: `anadam-engine hub --endgame <folder>`, or
the Hub parameter `set-param name=endgame value=<folder>`.

The tables are loaded when they are first needed; with all 6-piece tables in
use AnaDam can take up to 1 GB of memory more.

## The engine without the board

`anadam-engine.exe` is the same engine without a window, for use in other draughts
programs and for engine matches.

    anadam-engine hub                 engine for a GUI that speaks the Hub protocol
    anadam-engine dxp --port 27531    wait for a DXP connection and play

Run `anadam-engine` without arguments for all options (threads, hash size,
endgame folder, time control).

## Feedback

Bugs, wrong moves, unclear screens, wishes: open an
[issue](../../issues) here or reply in the
[forum thread](https://damforum.nl/viewtopic.php?t=8924). Please mention the
version, shown at the bottom of Settings > Play (for example "AnaDam · engine
2026-11-28 · d514451"), and add the position as FEN when it is about a move.

## Licences

AnaDam itself is free to use; see `LICENSE.txt` in the download.

AnaDam uses these libraries, which are included in the download:

- **Qt 6** (The Qt Company and contributors), used under the GNU Lesser
  General Public License version 3. The Qt libraries are the separate
  `Qt6*.dll` files and the `platforms`, `styles` and other plugin folders next
  to `AnaDam.exe`. You may replace them with your own build of the same Qt
  version. The source code of Qt is available from
  <https://download.qt.io/official_releases/qt/>. The licence texts are in
  the folder `licenses`.
- **Zstandard** (Meta Platforms, Inc.), BSD licence, see
  `licenses/zstd-LICENSE.txt`.
- The Microsoft Visual C++ runtime libraries (`vcruntime140*.dll`,
  `msvcp140*.dll`), redistributed under the Visual Studio licence terms.

AnaDam is written by Jimmy Venema.
