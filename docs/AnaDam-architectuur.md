# AnaDam: hoe de engine werkt

Dit document is voor dammers en programmeurs die willen weten hoe AnaDam denkt: wat we probeerden, wat het opleverde en waarom we kozen.
Ook proeven die mislukten staan erin, kort, want daar leer je vaak het meest van. Het werk liep van eind oktober tot eind december 2026.
De datums in de tekst zijn van dat jaar.

## Inhoud

1. Het bord
2. Zoeken
3. De eerste evaluatie: blokken van 4x6
4. De hybride stap: een enkele laag
5. Een tussenlaag
6. Leren
7. De eindspeldatabase
8. Waar het staat

## Hoe we meten

Een verandering moet een verbetering zijn, met een eerlijke vergelijking. Elke uitslag in Elo is een match tussen twee versies, of tegen een
ander programma, met partijparen: dezelfde opening twee keer, met de kleuren omgewisseld. Een opening is een paar willekeurige zetten vanaf
de beginstelling. Er zijn vier soorten matches, en de soort staat bij elk getal:

- **Op tijd**: beide kanten krijgen dezelfde tijd per zet, bijvoorbeeld 100 of 500 ms, op 1 thread. Dit is de eerlijkste maat: wat sneller
  is, komt dieper. Maar een match van 2000 partijen kost uren, en op een machine met veel processen tegelijk schommelt de snelheid.
- **Vaste diepte**: beide kanten zoeken even diep (in ply, halve zetten). Dat is alleen eerlijk als beide per stelling evenveel werk doen;
  het meet kennis, geen snelheid.
- **Vaste knopen**: elke kant mag per zet een vast aantal stellingen bekijken (bijvoorbeeld 60.000 of 200.000). Dat hangt niet af van hoe
  druk de machine is, dus we kunnen er veel tegelijk spelen. Tegen Scan krijgt Scan 1,3 keer zoveel knopen: dan rekenen beide ongeveer even
  lang. Een reeks op 60.000 knopen is 16.128 partijen, op 200.000 knopen 8.064.
- **Met een klok**: elke kant een klok, bijvoorbeeld 30 seconden plus 0,5 seconde per zet, en elk programma verdeelt zijn tijd zelf. Zo
  telt ook het tijdbeheer mee. Een klokmatch is alleen als geheel te vergelijken: een iets andere belasting geeft net een andere diepte of
  bij bijna gelijke zetten een andere keuze, en daarna is het een andere partij. Tussen twee versies met dezelfde openingen liep geen
  enkele partij zet voor zet gelijk; de eerste afwijking lag gemiddeld rond de negende halve zet. Per partij is dus niet te zeggen wat een
  wijziging deed.

Uitslagen tegen Scan zijn **absoluut**: +40 betekent 40 Elo sterker dan Scan in die opzet. Een verbetering zie je dan als het verschil met de
versie ervoor in dezelfde reeks ("+117 tegen +106"). Twee getallen naast elkaar ("+98 / +100") zijn twee reeksen met andere openingen.

Over de foutmarge: de marges in onze notities (± na een getal) zijn met de gewone formule berekend en zijn ongeveer twee keer te ruim, omdat
de partijen in paren gespeeld worden en de twee helften van een paar samenhangen. Bij 500 ms en 2000 partijen is de echte spreiding ongeveer
± 4; op 60.000 knopen ± 2,5 tot 4. Waar we een ± noemen, is het het getal uit de notities.

Scan (van Fabien Letouzey, open bron) is onze meetlat: een van de sterkste damengines, en omdat zijn broncode openbaar is kunnen we hem zelf
bouwen en nalezen. We gebruiken de versie die ook op lidraughts draait, zonder openingsboek, op 1 thread, tenzij er iets anders staat. Tot
half december speelden beide zonder eindspeldatabase; sinds 17 dec hebben beide de stellingen tot en met 5 stukken. Zonder database geeft
Scan remises in het eindspel weg, en dan meet je zijn eindspelfouten in plaats van de evaluatie. Met database is hij ongeveer 12 Elo
sterker. Let bij de matches op tijd op één ding: Scan stopt bij een stabiele zet eerder dan zijn tijd toelaat (zijn zoektocht kort de tijd
per diepte in). In onze matches op tijd per zet rekende AnaDam daardoor 1,4 tot 1,5 keer zo lang als Scan. Krijgt Scan zijn volle tijd, dan
is hij ongeveer 4 Elo sterker.

**Let op de openingen.** Op een vast aantal knopen speelt een engine dezelfde opening steeds bijna hetzelfde. Tot 26 dec begonnen onze
partijen met vier willekeurige zetten. Dat leek genoeg, maar vier reeksen van samen 32.400 partijen hadden maar ongeveer 4.000 verschillende
beginstellingen en 20.400 verschillende partijen. Een paar openingen komen heel vaak voor en trekken de uitslag, en een nieuwe reeks is dus
geen nieuwe meting. Twee versies die in alle vier de reeksen 7 tot 8 Elo verschilden, lagen met elke opening één keer geteld 3 ± 5 Elo uit
elkaar. Verschillen van minder dan ongeveer 10 Elo op vaste knopen in dit document zijn daarom onzeker, ook als twee reeksen hetzelfde
zeggen. Sinds 26 dec beginnen partijen op vaste knopen met tien willekeurige zetten die op een stelling in evenwicht uitkomen, en rekenen we
de marge uit met de opening als eenheid in plaats van de partij.

**Scheve openingen meten scherper.** Vanuit een opening in evenwicht eindigt 98 tot 99% van de partijen tussen twee sterke versies in remise. Sinds
28 dec beginnen we daarom ook in stellingen waarin een kant 0,2 tot 0,35 schijf beter staat, elke opening met beide kleuren. Dan zijn er
twee vragen die ertoe doen: hoe vaak wint de betere kant, en hoe vaak houdt de mindere kant remise. Twee dingen om op te letten. Een
engine die zelf de openingen uitzoekt, meet ze met zijn eigen evaluatie; om twee versies te vergelijken nemen we dus een vaste lijst. En
winst op de eigen vorige versie is ongeveer twee keer zo groot als winst op een ander programma: +43 tegen onszelf was +20 tot +24 tegen een
ander programma van gelijke sterkte.

**Let op het toeval bij het leren.** Een netwerk begint met willekeurige getallen. Leer je twee keer precies hetzelfde met alleen een ander
begin, dan schelen de twee uitkomsten vaak 5 Elo, en soms 10. Wie van tien kandidaten de beste kiest, kiest dus voor een deel geluk. Op 18
en 19 dec zochten we een dag naar de oorzaak van een verlies van 10 Elo dat er niet was: de versie waarmee we vergeleken (+125 / +126) was
zo'n gelukstreffer. Hetzelfde recept gaf met een ander begin +114 / +112 en +115 / +119. Sindsdien leren we elke vorm minstens drie keer, en
vergelijken we recepten in plaats van losse uitkomsten. Het verschil ontstaat aan het begin van het leren: langer doorleren, of de gewichten
van een paar rondes middelen, haalt het niet weg.

De machines in de tekst: een 16-kernige pc, een laptop en een Mac. Het leren van de lagen ging op de grafische kaart (GPU) van de laptop en
van de Mac.

## 1. Het bord

### Vijftig velden in een 64-bits getal

AnaDam bewaart een stelling als drie getallen van 64 bits: de witte stukken, de zwarte stukken en de dammen. Elk speelveld is een bit. Wat er
leeg is, wat van de tegenstander is en welke schijven kunnen zetten, volgt uit een paar logische bewerkingen op die getallen, voor alle
velden tegelijk.

De kunst zit in de nummering. Per twee rijen zijn er 11 bits: 5 velden, nog 5 velden en een **randbit** die nooit een stuk bevat. Veld 1 tot
en met 50 zitten zo in de bits 0 tot en met 53, met randbits op 10, 21, 32 en 43; de bits 54 tot en met 63 zijn ook rand. Met die indeling
zijn de buren van een veld altijd 5 of 6 bits verder (naar voren of naar achteren), en een slag gaat over 10 of 12 bits.

![Het bord in 64 bits](architectuur/bord-64.png)

*Het bord in 64 bits. In de witte cirkel het bitnummer, klein linksboven het veldnummer. Oranje: randbits waarop een stap over de rand van het bord uitkomt.*

### Draaien in plaats van schuiven

Een zet van alle witte schijven tegelijk een veld naar voren is dan: het getal 5 of 6 bits verschuiven en de lege velden erover leggen. Bij
gewoon schuiven vallen bits aan een kant van het getal af en komen er aan de andere kant nullen bij. AnaDam **draait** het getal in plaats
daarvan (`std::rotl` en `std::rotr` uit C++20, op x86 en arm een enkele instructie): wat er aan een kant af gaat, komt aan de andere kant
terug.

Dat kan zonder masker voor de rand, omdat elke stap van elk veld in elke richting uitkomt op een echt veld of op een randbit. Dat is voor
alle velden en richtingen nagerekend, ook voor slagen (stap plus stap): nul fouten. Een randbit staat nooit in het masker van de lege
velden of van de stukken van de tegenstander, dus een stap of slag die op een randbit uitkomt valt vanzelf weg bij de volgende EN-bewerking:

    nieuw = rotl(schijven, 5) & leeg;                        // een stap
    slag  = rotl(rotl(schijven, 6) & tegenstander, 6) & leeg;  // een slag
                                  // eerst het tussenveld, dan het doelveld

Draaien of schuiven maakt in snelheid geen meetbaar verschil (perft 10 vanaf de beginstelling: 2,33 tegen 2,34 seconde, in een vroege
versie). We houden het draaien omdat het verliesvrij is: een richting is gewoon een getal (+5, -5, +6, -6), en voor alle richtingen geldt
één regel in plaats van een uitzondering voor bits die van het getal vallen.

Het idee is ouder dan AnaDam. Het ontstond rond 1987, bij een afstudeerproject elektrotechniek aan de TU Delft: het hardware-ontwerp van
een chip die damt, met 61 bits en draaien modulo 61. Jaren later kwam het terug in een softwareversie voor een microcontroller (ESP32). Die
kwam stil te liggen door een embedded hardwareproject; toen dat klaar was en het volgende nog niet begonnen, begon AnaDam. Met 64 bits doet
de processor het draaien zelf.

### Zetten maken

- **Schijven** zetten en slaan voor alle schijven tegelijk, zoals hierboven. Een meerslag gaat stap voor stap verder vanaf het
  landingsveld.
- **De vliegende dam.** Voor elk veld en elke richting ligt de diagonaal vast in een tabel. Het eerste stuk op die lijn vind je met een
  bit-truc: naar hogere bits met `x & -x`, naar lagere bits met het tellen van voorloopnullen (`countl_zero`). De velden ervoor zijn de
  zetten van de dam. Dat gaat zonder lussen of sprongen; op 50.000 dammen 3,2 ns tegen 7,4 ns met de oude methode, en het hele zoeken werd
  ruim 20% sneller (25,0 naar 30,6 miljoen stellingen per seconde, 29 okt).
- **De Turkse slag**: geslagen stukken blijven tot het einde van de zet op het bord en kunnen niet nog een keer gepasseerd worden.
- **De meerderheidsregel**: alleen de slag met de meeste stukken (schijven en dammen tellen gelijk) mag. Dubbele eindstellingen (dezelfde
  stukken langs een andere weg geslagen) worden een keer gegeven.
- **Promotie** alleen als de zet op de laatste rij eindigt, niet als een schijf er tijdens een slag langs komt.

### Controle

Een zetgenerator met bit-trucs moet je niet op zijn woord geloven. Er zijn twee controles:

- **Perft**: het aantal stellingen na n zetten vanaf de beginstelling. AnaDam geeft tot en met diepte 10 precies de bekende waarden.
- **Een losse referentiegenerator**: een eenvoudige, trage zetgenerator op een gewoon 10x10-bord met veldnummers, zonder bit-trucs.
  Op 600.000 willekeurige stellingen met dammen (beide kanten aan zet) geven beide precies dezelfde zetten, en perft op diepte 3 en 4 in
  duizenden stellingen is gelijk. De test vangt ook fouten die er met opzet in gezet zijn.

Het maken en terugnemen van zetten kost in het zoeken geen geheugen van het besturingssysteem: elk niveau van de zoekboom schrijft zijn
zetten op een vaste stapel.

## 2. Zoeken

De zoektocht is een gewone alfa-beta (negamax), met de bekende onderdelen. Veel ervan lijkt op Scan: zijn broncode is openbaar, en waar hij
iets slim deed, hebben we het nagebouwd en gemeten. Hieronder per onderdeel wat het doet en wat het opleverde.

### Doorgaan en afkappen

In een zoekboom voor dammen werken twee krachten tegen elkaar in, en bijna alles in dit hoofdstuk hoort bij een van de twee.

- **Doorgaan waar het onrustig is.** Een stelling waarin nog geslagen moet worden, kun je niet beoordelen. Daarom lopen slagen door tot het
  bord rustig is, telt een gedwongen zet niet als ply, en kijkt de engine aan het eind nog naar offers (zie Verlengingen en Het blad).
- **Afkappen waar niets te halen is.** Een zoekboom bekijkt alle zetten die mogen, en de meeste zijn slecht. Het duidelijkst zijn de
  **weggeefzetten**: een schijf aanbieden die niet terugkomt. In onze bomen was dat 28% van alle zetten, en maar 4% daarvan bleek bij verder
  rekenen vrijwel even goed als de beste zet. Van de zetten die er na de slagen het best uitzagen, was dat 59%. Aan weggeefzetten wil je
  geen tijd besteden. Met de reducties hieronder kostte een zoektocht van 14 ply 0,39 miljoen knopen per stelling, zonder reducties 7,5
  miljoen.

Het lastige is dat een **combinatie** ook met weggeven begint. Het verschil is dat het materiaal een paar zetten later terugkomt, met winst.
Zolang je dat einde niet ziet, lijken de twee op elkaar. Wat weggeefzetten goed afkapt, kapt dus ook combinaties af, en die verdwijnen dan
achter de horizon. Andersom kun je niet elk offer doorrekenen, want dan kom je niet diep genoeg. Hoe we dat oplosten, staat onder
"Combinaties".

### Transpositietabel

Dezelfde stelling komt in de zoekboom langs veel wegen terug. De tabel onthoudt per stelling de waarde, de diepte en de beste zet. Elke
plaats in de tabel heeft twee vakjes: een voor de diepste zoektocht en een die altijd overschreven wordt. Zonder tabel tegen met tabel,
vroeg in het project: **+113 ± 12** voor de tabel (zelfspel op 20 ms per zet, 2016 partijen, 28 okt).

Op 13 nov namen we twee opslagregels van Scan over. Een knoop waarin geen zet boven alfa kwam, schrijft geen "beste" zet meer in de tabel
(die zet zegt niets) en laat de oude staan. En een diepere waarde van dezelfde stelling wordt niet overschreven. Dat scheelt op 14 ply 19% knopen,
samen met de verlenging voor een enkele zet (verderop) 28%. In zelfspel op 300.000 knopen per zet: **+22 ± 7**.

### Iteratieve verdieping en tijd

De engine zoekt eerst 2 ply diep, dan 3, enzovoort, met de beste zet van de vorige ronde vooraan. Is de tijd op midden in een ronde, dan
telt de beste van de zetten die al volledig doorgerekend zijn. Tegen de eerste tijdregeling: **+34 ± 11** (zelfspel, 20 ms per zet, 2016
partijen, 28 okt).

**Een zet die beter bleek, telt ook.** Tot 28 dec ging daar iets mis. Bleek in de laatste ronde een andere zet beter dan de zet van de
vorige ronde, maar was de tijd op voordat zijn precieze waarde bekend was, dan speelde de engine toch de oude zet. We vonden het door 165
vermijdbare fouten uit verloren partijen na te lopen: bij 59 daarvan wist de engine op dat moment al dat de zet slecht was. Nu telt een zet
waarvan bewezen is dat hij beter is, ook zonder precieze waarde. Dat gaf **+2,9 ± 1,2** (zelfspel, 100.000 knopen, 8140 partijen).

**Eerst de goede zet zoeken (29 dec).** Nog een geval uit een verloren partij. Zakt de beste zet in een nieuwe ronde ver, dan is de vraag
welke andere zet wel goed is. De engine liep de zetten op volgorde af en gaf elke zet die iets minder slecht was een precieze waarde, en
juist bij zetten die een stuk verliezen kost dat het meeste werk. De tijd was dan op voordat de goede zet aan de beurt kwam. Nu vraagt hij
eerst van alle zetten alleen of ze de oude waarde nog bijna halen (een nulvenster), en rekent hij de zet die dat haalt als volgende door.
Gemiddeld maakt het niets uit (0,0 ± 3,2, 8160 partijen op 0,02 seconde per zet), maar in zulke stellingen vindt hij de goede zet.

**Alleen hele rondes.** Een ronde die niet afkomt, is weggegooide tijd, en dat was 21% van het budget. Met een klok beslist de engine daarom
alleen nog aan het eind van een ronde of hij aan de volgende begint. Staat de beste zet al een paar rondes vast en is de waarde rustig, dan
stopt hij eerder. Schommelt het, dan mag de zet tot vier keer zo lang duren. Bij gemiddeld evenveel tijd is dat ongeveer +5 (zelfspel, 8140
partijen). Dat is meer dan elk onderdeel apart: eerder stoppen als de zet vaststaat, of meer tijd als de waarde schommelt, gaf half december
niets meetbaars.

**De klok volgt de partij.** Met een klok (zoveel zetten in zoveel minuten, of een begintijd met een toeslag na elke zet) verdeelt de engine
zijn tijd naar het aantal stukken: de meeste tijd gaat naar het middenspel, van 32 tot 16 stukken, weinig naar het eindspel. De oude
verdeling gaf elke zet hetzelfde deel van wat er nog op de klok stond, en liet zo 22% van de klok ongebruikt. Alle getallen van deze
verdeling zijn daarna afgesteld met 100.000 partijen met een klok: nog eens **+3,5 ± 2,2** (zelfspel, 16.000 partijen). Gericht extra tijd voor
bepaalde stellingen werkt als verzekering (zie Verlengingen).

### Openingsboek

AnaDam heeft een eigen openingsboek, gemaakt met de eigen engine: vanaf de beginstelling is elke stelling enkele seconden met meerdere
threads doorgerekend, de zetten binnen een kleine marge van de beste zijn opgenomen en verder uitgebouwd. De lijnen uit de partijen van het
onofficiele wereldkampioenschap voor programma's van 2024 zijn er ook in uitgebouwd, zodat het boek voor beide kleuren werkt. Samen ongeveer
92.000 stellingen.

In het boek speelt de computer de beste boekzet, of met Variatie een van de boekzetten die vrijwel even goed zijn, zonder te rekenen. Met een
klok houdt hij zo meer tijd over voor het middenspel. In de opening zijn de verschillen tussen zetten klein: op 28 ply liggen vanaf de
beginstelling alle eerste zetten behalve 35-30 binnen 0,01 schijf van elkaar, en welke bovenaan staat, wisselt per meting. Tegen Scan met
een klok, vanaf stellingen in evenwicht, gaf het boek geen meetbaar verschil (+20 met boek tegen +22 zonder, 2040 partijen); Scan bleef in
92% van de boekstellingen bij een van onze boekzetten.

### Zetvolgorde en historie

Alfa-beta is snel als de beste zet het eerst bekeken wordt. De zet uit de tabel gaat eerst, en wordt eerst geprobeerd voordat de andere
zetten gemaakt worden: kapt hij af, dan hoefde er niets gegenereerd of gesorteerd te worden (~8,5% minder tijd).

Daarna sorteren we zoals Scan op een **historietabel**: per beginveld en eindveld een getal, dat omhoog gaat als die zet een knoop
afkapt en omlaag als hij geprobeerd werd en niet afkapte. Wij sorteerden eerst op de evaluatie na elke zet. De historie is bijna perfect:
in 95% van de knopen die afkappen doet de eerste zet het al, tegen 85% met de evaluatie, en het sorteren hoeft de evaluatie niet meer aan
te roepen. Op 5 nov: **+30 ± 12** op vaste diepte 8, en **+42 ± 11** op 100 ms per zet (zelfspel), met ~38% minder tijd per diepte.

Sinds 28 dec is er een tweede historie: welke zet was eerder een goed antwoord op de zet die de ander net deed? Per eindveld van die vorige
zet houdt de engine een kleine tabel bij (samen 32 kB, zodat hij in de snelste cache past). Hij telt mee in de volgorde en bij het korter
zoeken hieronder. Vier matches gaven +2 tot +5 (zelfspel, 100.000 knopen, licht scheve openingen). Dezelfde vraag voor de eigen vorige zet,
twee halve zetten terug, voegde niets toe. Ook de evaluatie van de stelling na de zet nog mee laten tellen in de volgorde kostte meer rekentijd
dan het opleverde.

### PVS en reducties

Na de eerste zet zoeken we de rest eerst met een smal venster (PVS): alleen de vraag "is deze zet beter?". Alleen als het antwoord ja is,
wordt hij opnieuw met het volle venster gezocht. Op zichzelf bracht dat weinig (+2 ± 12, vaste diepte 8), maar de reducties en ProbCut
leunen erop.

**Late zetten minder diep (LMR).** Zetten achteraan in de volgorde zijn zelden de beste; die zoeken we minder diep, en opnieuw op volle
diepte als ze toch beter blijken. In november namen we de regels van Scan over: 1 ply minder vanaf de 2e zet, 2 ply vanaf de 5e. Op gelijke
diepte kost dat veel, **-88 ± 12** tegen geen reductie (vaste diepte 8), maar de zoektocht duurt maar 0,19 keer zo lang. In dezelfde tijd
komt de engine dus veel dieper, en dat wint: alles samen (historie, PVS, reducties) tegen de instellingen ervoor **+71 ± 10** op 100 ms en
**+81 ± 14** op 500 ms (zelfspel, 6 nov).

Een les: **snoeien kost op gelijke diepte altijd iets**, en hoeveel hangt af van de evaluatie. Met Scans eigen evaluatie in onze zoektocht
kostte dezelfde LMR en ProbCut op vaste diepte 8 ongeveer evenveel als bij Scan zelf (-153 tegen -150); met onze toenmalige evaluatie -195.
Een betere evaluatie maakt snoeien goedkoper, want een gereduceerde zoektocht leunt op ondiepe waarden.

**Van vaste regels naar een formule (28 en 29 dec).** Met het netwerk van hoofdstuk 5 en 6 was de evaluatie zo veel beter geworden dat ze zelf
mag zeggen welke zetten aandacht verdienen. De reductie is nu geen heel aantal ply per plaats in de rij meer, maar een optelsom in
zestienden van een ply, die pas aan het eind wordt afgerond:

| Wat telt mee | Richting |
|---|---|
| resterende diepte en plaats in de volgorde | hoe dieper de knoop en hoe later de zet, hoe korter (met de logaritme) |
| de evaluatie na de zet | een halve ply korter per kwart schijf onder alfa, tot twee ply |
| de evaluatie van de stelling zelf | bijna een ply korter per kwart schijf onder alfa, tot twee ply |
| antwoordhistorie | een goed antwoord op de vorige zet tot een ply langer, een slecht antwoord tot een ply korter |
| de zet dreigt een slag | bijna een ply langer |
| de zet is een offer | een halve ply langer |
| de stelling staat in de tabel, maar zonder goede zet | bijna een ply korter |
| de knoop ligt op de hoofdlijn | driekwart ply langer |
| soort stelling | een paar zestienden, per aantal stukken en naar wie een dam heeft |

Slagen en promoties worden nooit korter gezocht.

De getallen (samen met die van de volgende twee onderdelen een kleine dertig) zijn niet met de hand gekozen. De engine speelt tegen zichzelf,
waarbij alle getallen tegelijk een klein beetje worden verschoven, aan de ene kant omhoog en aan de andere omlaag; elk getal schuift
daarna een stukje in de richting die won (SPSA). Dat kostte in twee nachten een half miljoen korte partijen. Wat op nul uitkwam, is weggehaald:
een kortere zoektocht voor zetten ver van de tegenstander, voor zetten na een knoop die slecht begon, en voor damzetten.

| Stap | Winst | Meting |
|---|---|---|
| De formule, met een eerste afstelling | +2 ± 2 en +4 ± 2 | zelfspel, 100.000 knopen |
| Afgesteld op het nieuwe netwerk | +4,7 ± 2,3 | zelfspel, 100.000 knopen |
| De evaluatie erbij, in de reductie en bij het overslaan (zie hieronder) | +10,1 ± 2,5 | zelfspel, 20 ms per zet |
| Nog een keer afgesteld, met een eigen getal per soort stelling | +10,5 ± 1,7 | zelfspel, 100.000 knopen |
| Diezelfde laatste stap met vijf keer zoveel knopen | +6,0 ± 2,0 | zelfspel, 500.000 knopen |

(Vanuit licht scheve openingen, behalve de eerste regel.) Een onafhankelijke controle zegt hetzelfde. In 20.000 stellingen uit toernooipartijen tussen andere
programma's voorspelt de waarde van een zoektocht hoe de partij verder ging. De regels van 29 dec doen dat zo goed als die van de avond ervoor
met anderhalf keer zoveel rekenwerk (tussen 1,2 en 1,75 keer).

### Vlak bij het blad: afkappen op de evaluatie

Meer dan de helft van alle knopen ligt in de laatste paar ply. Daar is een goede evaluatie bijna een zoektocht waard. Sinds 28 dec, alleen in
knopen met een smal venster en niet op een combinatiepad:

- **Ver genoeg boven.** Met hooguit twee ply te gaan, een evaluatie die ruim boven het venster ligt (ongeveer 0,3 schijf per ply) en geen
  dreiging van de ander: klaar.
- **Ver genoeg eronder.** Ligt de evaluatie zo ver onder het venster, dan tellen alleen nog slagen en offers.
- **Zetten overslaan.** Met hooguit vier ply te gaan kijken we na elke rustige zet eerst naar de evaluatie. Blijft die onder alfa, met een
  marge van 0,07 schijf per ply, dan slaan we de zet over. Zetten die iets dreigen, offers en promoties niet.

In november kostte zetten overslaan ons nog 58 Elo (zie Wat niet werkte). Toen besliste de plaats in de volgorde, nu de evaluatie, en die is er
inmiddels goed genoeg voor.

### ProbCut

Ook van Scan: in een knoop met een smal venster eerst een snelle, ondiepe zoektocht met een lat die per ply iets hoger ligt. Komt die er ruim
boven, dan wordt de knoop niet verder gezocht. In het begin deed het bij ons niets (de ondiepe zoektocht overschreef de diepe waarden in de
tabel). Met de opslagregels van Scan ging het wel: op 14 ply 99,9 naar 64,9 miljoen knopen. Op het pad van een combinatie die bij de wortel
begint, staat ProbCut uit (zie "Combinaties").

De tabelregels, ProbCut en de verlenging voor een enkele zet werden op 14 nov samen standaard. Tegen Scan op de 16-kernige pc: op 100 ms
per zet **-16** tegen **-66** ervoor (4032 partijen), op 500 ms **-8** tegen **-49** (2040 partijen); rechtstreeks tegen de versie
ervoor op 500 ms **+31 ± 9** (Mac, 2016 partijen).

De vorm van nu kijkt op 30% van de diepte (eerst 40%) met een lat van 0,13 schijf per ply. In een rustige knoop proberen we het alleen als de
evaluatie zelf al driekwart schijf boven het venster ligt. Zo kost een poging die toch mislukt geen tijd.

### Verlengingen

- **Een enkele zet.** Heeft de kant aan zet maar een zet (vaak een slag), dan telt die zet niet als ply. Dit is een van de dingen die Scan
  op gelijke nominale diepte veel sterker maakte: bij gelijke nominale diepte ongeveer 100 Elo. Met een dam op het bord geldt het alleen
  voor slagen, anders kan een dam eindeloos heen en weer. Het is de enige verlenging die nu nog Elo oplevert: zonder kost het 6 ± 2
  (zelfspel, 30.000 knopen).
- **Onduidelijke stellingen.** Er zijn situaties die een paar keer per partij op het bord komen, in de zoekboom zelden, en waarin de
  evaluatie onzeker is. Komt een lijn in zo'n stelling uit, dan rekent hij een stuk verder door dan de horizon, en met een klok krijgt de
  zoektocht de eerste keer wat extra tijd, die per partij steeds kleiner wordt. Dat is vooral een verzekering: het komt te weinig voor om in
  een match veel te tellen (tegen Scan met 30 s + 0,5 s +17 tegen +14 zonder, 2040 partijen).

**Opgeruimd.** Na elke grote stap kijken we wat overbodig is geworden: elk onderdeel een keer uit, 8100 partijen. Op 28 dec verdwenen zo de
verlenging bij twee of drie rustige zetten (+0 / -0) en drie regels die damzetten naar een onbelangrijke lijn korter zochten (-1 / +0). In
november gaven die nog een paar Elo. Zo blijft de engine leesbaar, en het volgende onderdeel is makkelijker te beoordelen.

### Het blad: offers met terugslaan

Aan het eind van de zoektocht, in het blad, kijkt de engine eerst naar de stelling zoals hij is (de statische evaluatie) en daarna nog naar
alle slagen. Scan doet in een rustig blad meer: ook offers. Bij ons: alleen offers waarna wij na elk antwoord van de tegenstander kunnen
terugslaan. Dat vangt de korte schoten die vlak achter de horizon liggen. Op gelijke diepte is het veel waard: in zelfspel **+51** op 10 ply,
+33 op 12 ply, +24 op 14 ply (vaste diepte, 4032 partijen). Op tijd tegen Scan op 100 ms: +1 tegen -12 zonder (4032 partijen). Op 500 ms
was het niet aantoonbaar: de extra kennis kost ongeveer 0,7 ply. Het staat aan, mede voor de iPhone, die minder diep komt.

Met een dam op het bord doen we het sinds 29 dec niet meer. Daar moeten voor elk offer alle damslagen van de ander uitgewerkt worden, en dat is
duur: zonder komt de engine 21% sneller even diep. In sterkte maakt het niets uit: vanaf stellingen met een dam -0,7 ± 3,4 (20 ms per zet) en
+0,7 ± 3,5 (100 ms per zet), elk ruim 8000 partijen.

### Combinaties: zelf spelen en er niet in lopen

Dit onderdeel kostte het meeste uitzoekwerk, en de oplossing is uiteindelijk klein. Daarom staat het hier uitgebreid, met de omwegen erbij.

**Waarom een zoekboom een combinatie mist.** Een combinatie is een reeks van offers en gedwongen slagen die aan het eind meer oplevert dan
hij kostte. Een offer met de slag erop noemen we een **cyclus**. Na elk offer staat de kant die moest slaan een schijf voor. ProbCut kijkt
dan ondiep, ziet een stelling die ruim boven de lat ligt en kapt af, precies in de knopen waar de combinatie doorheen loopt. De reducties
maken het erger: een offer staat meestal achteraan in de zetvolgorde en wordt een of twee ply korter gezocht. Een voorbeeld uit een partij
tegen Tavola (24 dec), met vier offers achter elkaar: Tavola zag de winst na 20.000 knopen, onze zoektocht had 6,4 miljoen knopen nodig.
Zonder ProbCut en reducties op dat ene pad waren het er 34.000.

**Twee vragen met een heel andere prijs.**

- *Aanvallend*: heb ik een combinatie? Die begint altijd aan de wortel, met mijn eigen zet. Er is maar één beginpunt.
- *Verdedigend*: loop ik in een combinatie van de ander? Die begint een halve zet later, na mijn zet. Om dat altijd te zien, moet je na elke
  mogelijke zet kijken.

Combinaties die dieper in de boom beginnen, krijgen niets extra's. Komt zo'n stelling dichterbij, dan ligt de combinatie vanzelf bij de
wortel.

**De keten** (sinds 5 dec, voor beide vragen). Een lijn van offers en slagen die bij de wortel begint, loopt voorbij de horizon door. Hij
mag één offer naar keuze doen en daarna offers volgens twee patronen: een gedekt offer en een offer dat een gat maakt. Het idee voor die
twee patronen komt uit Scan; de code is eigen. De keten van de tegenstander volgen we alleen na onze beste wortelzet. Tegen Scan op 60.000
knopen +122 / +123 met de keten en +117 / +117 zonder, op 500 ms per zet +41 en +37.

**Aanvallend: niet snoeien zolang de combinatie loopt** (26 dec). Begint onze zet met een offer, dan staat ProbCut uit op elk pad dat daarna
alleen uit slagen en nieuwe offers van ons bestaat. Bij de eerste gewone zet gaat hij vanzelf weer aan. Het is een smal pad, en hoe dieper de
zoektocht, hoe kleiner zijn aandeel in de boom: gemiddeld 5% extra knopen per stelling op 11 ply, 4% op 13 ply en 2% op 15 en 17 ply (± 1).
In 29 stellingen waarin de zoektocht met 200.000 knopen een eigen combinatie miste, vond hij nu 18 keer minstens een kwart schijf meer. Vijf
keer zoveel knopen zonder deze regel leverde dat 13 keer op.

**Verdedigend: dezelfde regel, achter een poort** (26 dec). Dezelfde regel na elke eigen zet toepassen kan ook, maar is duur. Extra
knopen als er op geen enkel combinatiepad gesnoeid wordt:

| Stellingen | 11 ply | 13 ply | 15 ply | 17 ply |
|---|---|---|---|---|
| Middenspel, 20 tot 30 stukken | 44% | 32% | 23% | 15% |
| Alle fasen | 30% | 22% | 16% | 12% |

(Gemiddeld per stelling, ± 2,5; 1000 stellingen per regel, elk vier keer doorgerekend met een duizendste schijf ruis in de waardering.
Zoveel zijn er nodig: met alleen die ruis verschuift het totaal over 100 stellingen al tot 9% naar boven of beneden.)

En het is zelden nodig: in 40.000 stellingen uit onze partijen koos de engine er maar 6 keer een andere zet door, ongeveer één keer per 110
partijen. Daarom doen we het alleen als er een aanleiding voor is.

1. **De gewone zoektocht** loopt helemaal af en wordt niet aangeraakt. Hij geeft een zet, een waarde en een diepte.
2. **De poort** bekijkt alleen de zet die we willen spelen. Kan de ander daarna met alleen offers en slagen iets bereiken dat voor hem
   minstens een kwart schijf beter is dan de zoektocht zegt? De aanvaller mag alleen offeren en slaan, de verdediger alleen slaan. Dat is
   een heel smalle boom: ongeveer 1.400 knopen, hoe diep de zoektocht ook was.
3. **De poort weet wat de boom al gezien heeft.** ProbCut kijkt eerst op 40% van de diepte: wat binnen die diepte ligt, heeft hij gezien
   voor hij afkapt. Een cyclus is 2 ply, plus één ply omdat het offer gereduceerd kan zijn. Daaruit volgt hoeveel cycli de boom zeker gezien
   heeft. Alleen een langere combinatie opent de poort: tot en met 15 ply vanaf 2 cycli, van 16 tot 23 ply vanaf 3 cycli en van 24 tot 30
   ply vanaf 4 cycli. Zonder deze grens ging de poort bij 3,6% van de zetten open, en in 78% van die gevallen was het een gewone ruil:
   offer, slaan, terugslaan. Met de grens is het 0,8%, en er werd geen combinatie meer door gemist.
4. **De tweede boom**, alleen als de poort opengaat. Alle zetten worden opnieuw doorgerekend, ook de oorspronkelijke, nu zonder ProbCut en
   zonder reducties op elk pad van offers en slagen vanaf de wortel. Zo beoordeelt één boom alle zetten op dezelfde manier, en die beslist.
   De tabel en de historie zijn nog gevuld, dus dat gaat snel: gemiddeld 0,6 tot 0,8 keer de knopen van de gewone zoektocht. We wisselen
   alleen als een andere zet in diezelfde boom minstens een kwart schijf beter is.

De poort zegt dus niet dat een zet slecht is, alleen dat het de moeite waard is om beter te kijken.

**Wat "beter" hier betekent.** Niet wat een veel diepere zoektocht zou vinden, want met genoeg diepte verandert elk oordeel. Het criterium
is: welke zet zou de zoekboom zelf kiezen, als elke combinatie die aan de wortel begint (de onze) of direct na onze zet (die van de
tegenstander) helemaal was uitgespeeld, en de stelling erna gewoon beoordeeld was, op de normale diepte en met het normale stopcriterium?
Dat is precies wat de tweede boom uitrekent. De controle voegt dus geen eigen oordeel toe; ze herstelt alleen wat het snoeien had
weggelaten. Het zuiverst zou zijn om elke zoektocht zo te doen. Maar de situatie is zeldzaam en de prijs hoog, en met de poort krijgen we
dezelfde keuze voor een fractie van die prijs.

Aantal van 610 stellingen waarin AnaDam opnieuw de zet speelt waarmee hij in een partij in een combinatie liep, met tussen haakjes de
bereikte diepte:

| Knopen per zet | Geen voorziening | Met de keten | Keten, en nergens snoeien op combinatiepaden | Keten en poort |
|---|---|---|---|---|
| 20.000 | 108 (8,0 ply) | 21 (7,5) | 9 (5,9) | **3** (7,5) |
| 60.000 | 93 (10,3 ply) | 11 (9,9) | 1 (8,0) | **3** (9,9) |
| 200.000 | 58 (13,2 ply) | 6 (12,9) | 8 (10,9) | **1** (12,9) |
| 1 miljoen | 13 (17,0 ply) | 1 (17,1) | 7 (15,5) | **1** (17,1) |

Nergens snoeien op combinatiepaden helpt ook, maar kost hier anderhalve tot twee ply diepte. Vanaf 200.000 knopen per zet gaat het daarmee
vaker mis dan met de keten alleen. De poort houdt de diepte. En in 40.000 gewone stellingen uit partijen was de andere zet die hij opleverde
alle 6 keer beter, gemiddeld 0,7 schijf, en nooit slechter (beide zetten nagerekend met 3 miljoen knopen). De poort en de tweede boom
samen kosten 1,1% extra knopen bij 200.000 knopen per zet en 0,5% bij een miljoen. In partijen is geen verschil te meten (tegen Scan, 200.000
knopen per zet, 8.064 partijen: +93 met en +97 zonder, ± 4); daarvoor komt het te weinig voor. Het is een verzekering, en een goedkope.

In regels, voor wie het wil nabouwen:

    offer          een zet die geen slag is en waarna de ander moet slaan
    combinatiepad  begint aan de wortel met ons offer (aanvallend), of met een
                   offer als antwoord op onze zet (verdedigend); loopt door
                   zolang elke zet een slag is, of een nieuw offer van de kant
                   die begon

    in een knoop op een combinatiepad:
      gewone boom, aanvallend     geen ProbCut
      gewone boom, verdedigend    niets bijzonders
      tweede boom, beide          geen ProbCut, geen reductie, een eigen sleutel
                                  in de tabel; van wat de gewone boom daar
                                  opsloeg alleen de zet, niet de waarde

    na de gewone zoektocht (diepte d, N knopen, gekozen zet Z met waarde v):
      gezien = max(1, (0,4 * (d - 1)) / 3)     elke stap naar beneden afgerond
      als poort(stelling na Z, lat = 0,25 - v, gezien):
        voor diepte d - 8 tot en met d, samen hooguit 3 N knopen:
          zoek alle wortelzetten in de tweede boom, Z eerst
        B = de beste zet van de laatste diepte die af kwam
        speel B als waarde(B) >= waarde(Z) + 0,25, anders Z

    poort(stelling, lat, gezien):      gebruikt en vult geen tabel of historie
      aanvaller (aan zet)     moet hij slaan: alle slagen; anders alleen offers,
                              hooguit 6 op een pad
      verdediger              alle slagen; elke slag moet slecht aflopen
      niemand hoeft te slaan  goed voor de aanvaller als een zoektocht van 4 ply
                              de lat haalt; of als hij een schijf wint, een dam
                              haalt of een schijf vlak voor de damlijn krijgt en
                              die zoektocht hooguit 1 schijf onder de lat blijft
      open                    als dat lukt met een tak van meer dan 'gezien'
                              offers

Met variatie (kiezen uit bijna gelijke zetten) wordt eerst gekozen en gaat alleen die zet langs de poort. Elke zoektocht na de gewone heeft
een harde grens in knopen of tijd.

**Wat onderweg niet werkte.** Deze vormen hebben we gebouwd, gemeten en weggegooid:

| Vorm | Wat er misging |
|------|----------|
| Een aparte zoeker die een gevonden eigen combinatie meteen speelt (november, en opnieuw op 25 dec) | Hij beoordeelt de eindstelling met 4 of 5 ply, de boom met 15. Tegen Ares kostte dat 3 tot 4 partijen. Op 40.000 stellingen speelde hij 167 keer een eigen combinatie: 18 keer beter dan de zet van de boom, 60 keer slechter |
| Na elke diepte controleren in plaats van één keer aan het eind | De controle liet sporen na in de tabel en de historie. Van 1.504 veranderde zetten waren er 1.313 zonder dat er een combinatie gevonden was. Een controle die niets vindt, mag niets veranderen |
| De keten van de tegenstander volgen na elke wortelzet, niet alleen na de beste | +104 / +105 tegen +115 / +117 (tegen Scan, 60.000 knopen) |
| De zet afkeuren en apart uitrekenen hoe slecht hij is | Even goed, maar veel extra code, en zonder grens liep het in een eindspel vast |
| Het combinatiepad in de tweede boom geen diepte laten kosten | De boom ontploft: in 33 van 35 gevallen niet klaar binnen zijn knopen |
| In de tweede boom alleen het gevonden pad dieper | Dan zie je maar één volgorde van de offers. A-B-C is gevonden, maar C-B-A kan erger zijn |
| De eindstelling in de poort met 6 of 8 ply bevestigen in plaats van 4 | De poort gaat minder vaak open, maar wordt zelf duurder: samen 2,4% en 2,9% in plaats van 2,3% |

### Parallel zoeken

Er zijn twee manieren om met meer threads te zoeken, en AnaDam gebruikt ze sinds 29 dec allebei tegelijk.

- **Het werk verdelen.** Na de eerste zet van een knoop (die meestal de beste is) mogen andere threads de overige zetten nemen ("young
  brothers wait"). In oktober ging dat uitstekend: op de Mac 6 threads 4,4 keer en 12 threads 6,8 keer zo snel als 1 thread.
- **Zelf zoeken.** Elke thread zoekt dezelfde stelling vanaf de wortel, en alleen de transpositietabel is gedeeld. In oktober was dat veel
  minder: 6 threads +34 ± 20 tegen +109 ± 20 voor verdelen (600 partijen, 50 ms per zet).

Hoe beter het snoeien werd, hoe minder er per knoop te verdelen viel. Met de reducties van 29 dec leverde verdelen op de Mac bijna niets meer
op. Zelf zoeken heeft daar geen last van, maar veel threads doen dan hetzelfde. Dus nu vanaf 4 threads: de helft zoekt zelf de stelling door,
elk met een andere reeks dieptes, zodat ze elkaar vooruit helpen via de tabel en de historie. De andere helft springt bij waar een knoop te
verdelen valt.

| Bereikte diepte in 50 ms | 1 thread | 4 | 8 | 12 | 16 |
|---|---|---|---|---|---|
| Mac (M3 Max), alleen verdelen | 17,0 | 18,9 | 18,6 | 18,2 | |
| Mac, half om half | 17,0 | **19,2** | **19,8** | **20,0** | |
| 16-kernige pc, alleen verdelen | | | 20,7 | | 20,6 |
| 16-kernige pc, half om half | | | **21,2** | | **21,3** |

Alleen verdelen of alleen zelf zoeken is allebei minder dan de mengvorm. In partijen op de Mac, 12 threads aan beide kanten en 20 ms per zet:
**+13,9 ± 7,4** voor de mengvorm (800 partijen, licht scheve openingen).

Hoeveel threads zin hebben, hangt ook van de processor af. De 16-kernige pc (AMD Ryzen 9 9955HX) heeft twee groepen van 8 kernen, elk met een
eigen cache van 32 MB. 8 threads op een groep deden er 9,85 seconden over, 4 + 4 verdeeld over de twee groepen 13,5 (12 dec): de gedeelde
gegevens moeten dan tussen twee caches heen en weer. Daarom zet de engine zijn threads op de kernen van een cachegroep, een kern per thread
(Linux en Windows; macOS laat dat niet toe).

### Snelheid

Een paar dingen maakten de engine flink sneller, steeds met precies dezelfde zoekuitkomst (zelfde knopen, zelfde waarden):

- **Vooruit ophalen**: de plaats in de tabel voor de volgende zet alvast uit het geheugen halen terwijl de vorige nog gezocht wordt, de
  tabel netjes op cache-regels leggen en op Linux grote geheugenpagina's gebruiken: samen 15 tot 20% minder tijd.
- **De tabelzet zonder zetten te maken**: zie Zetvolgorde.
- **De evaluatie zelf** (27 dec): zie "De rekenkern" in hoofdstuk 5. Een luie evaluatie, die het dure deel overslaat als een goedkope
  schatting ver buiten het venster ligt, zat er tot 25 dec in. Met de huidige evaluatie is er geen goedkope schatting meer die goed genoeg
  is: om op 0,3% fouten uit te komen mocht hij maar 18% van de evaluaties overslaan.
- **Profielgestuurd compileren** (PGO): de compiler optimaliseert met een profiel van echte partijen. Op de Mac 6 tot 8% minder tijd, op de pc
  wisselend. De uitgaven worden er sinds half december mee gebouwd.

### Wat niet werkte

| Idee | Uitslag | Meting |
|----------|----|------|
| Rustige zetten na de beste helft overslaan (5 nov; naar de evaluatie werkt het nu wel, zie Vlak bij het blad) | -58 ± 10 | zelfspel, 100 ms |
| Een offer dat netto een stuk kost niet doorrekenen | -60 ± 11 | zelfspel, 100 ms |
| Een hele knoop minder diep als de statische eval ver onder alfa ligt (6 nov; nu wel) | -27 en -34 ± 12 | zelfspel, vaste diepte 8 |
| Een regel op de statische eval voor de reductie (11 nov; nu wel) | -8 ± 5 | zelfspel, vaste diepte 10 |
| De enige goede zet een ply verlengen (singuliere zet) | -2,7 ± 2,5 | zelfspel, 100.000 knopen |
| Twee offers in plaats van een in het blad | -2,8 ± 2,0 | zelfspel, 100.000 knopen |
| De zet die we willen spelen nog een keer door de ogen van de tegenstander bekijken: zijn antwoorden aan de wortel in plaats van een stuk korter | -2,0 ± 3,1 | zelfspel, 20 ms |
| Geen offers in het blad als de evaluatie ver onder alfa ligt | -3,0 en -5,7 ± 2 | zelfspel, 100.000 knopen |
| Een geleerde reductie (klein netwerk) | +111 / +105 tegen +120 | tegen Scan, 60.000 knopen |
| Gedwongen lijnen voorbij de horizon doorzoeken | -6 tegen -4 | tegen Scan, 500 ms |
| De loper (doorbraak) verlengen | -31 ± 14 | zelfspel, 500 ms |
| Elke stelling met een eerste dam 2 ply verlengen | +102 tegen +120 | tegen Scan, 60.000 knopen |
| Alle damzetten naar een dode lijn overslaan (niet alleen vlak bij het blad) | +104 tegen +118 | tegen Scan, 60.000 knopen |
| Een wachtende dam als "passen" (nul-zet) | +88 tegen +90 | tegen Scan, 200.000 knopen |
| Een vervolg berekenen na de tabelzet (ETC) | gelijk, geen tijdwinst | knopen en tijd |
| Eerder stoppen bij een stabiele beste zet | +19 tot +24 tegen +23 | tegen Scan, 20 s + 0,2 s |
| Meer tijd als de waarde schommelt | +14 / +30 tegen +15 / +28 | tegen Scan, 20 s + 0,2 s |
| Een smal venster rond de vorige waarde (aspiratie, een halve schijf) | +121 / +124 tegen +121 / +121 | tegen Scan, 60.000 knopen |
| Aan de wortel de scherpste van de bijna gelijke zetten kiezen | +79 (binnen 0,016 schijf) en +57 (binnen 0,05) tegen +84 | tegen Scan, 200.000 knopen |
| Idem, de rustigste | +79 en +49 tegen +84 | tegen Scan, 200.000 knopen |

Twee patronen. Een regel die op vaste diepte veel knopen scheelt, verliest vaak op tijd, omdat juist de zetten die hij weglaat de combinaties
en offers zijn: het werk in een zoekboom zit niet in de knopen die afkappen, maar in het bewijs dat niets beter is. En een idee dat een keer
mislukte, kan later wel werken. Drie regels uit deze tabel leunen op de evaluatie, en werden pas goed toen die goed genoeg was.

Over scherp spelen: een klein netwerk op de getallen van de laag kan van een stelling rond 0 goed voorspellen of er nog een beslissing valt.
Tegen Scan won AnaDam met 20 tot 27 stukken 10% van de partijen uit het rustigste vijfde deel en 44% uit het scherpste, met overal ongeveer
1% verlies. Toch leverde het niets op om daarop te sturen: afwijken van de beste zet kost meer dan de scherpte oplevert.

## 3. De eerste evaluatie: blokken van 4x6

De evaluatie zegt hoe goed een stelling is zonder verder te rekenen, in schijven: +1,00 is een schijf voor. Ze wordt in de bladen van de
zoekboom miljoenen keren per seconde aangeroepen. In het eerste deel van het project was ze een optelsom van tabellen en termen.

### Termen met de hand (eind oktober)

We begonnen met een tiental termen die een dammer zou noemen: materiaal, de dam, beweeglijkheid, de achterste rij, tempo, het centrum,
paren, een vrije loper (een schijf die niet meer tegen te houden is), de beweeglijkheid van de dam. De gewichten zochten we met SPSA in
zelfspel: duizenden partijen waarin de getallen telkens een beetje veranderen. Tegen de eerste schatting met de hand: +80 op 4 ply en +90
op 6 ply (vaste diepte, 1000 partijen, ± 15).

Daarna kwamen er patronen bij die je niet makkelijk met de hand weegt: **driehoeken** (de eigen en vijandelijke schijven in de driehoek
achter een contactveld) +35 ± 11, en de **kegel** (kan een opgerukte schijf nog tegengehouden worden?) +46 ± 12, beide in zelfspel op
20 ms per zet.

Een vroege les: **beter voorspellen is niet beter spelen.** Alle gewichten tegelijk passen op de uitslag van partijen (Texel-tuning) gaf een
lagere fout op de controleset, maar speelde **-64 ± 11** slechter (zelfspel, 20 ms). Wat wel werkte: leren op de **zoekwaarde**, de waarde
die een zoektocht van een paar ply aan de stelling geeft. Vuistregel: leer op de zoekwaarde wat de zoektocht kan zien, op de uitslag wat
erachter ligt.

### Blokken: een tabel per opstelling

Een **blok** is een rechthoek op het bord. Elk veld in het blok heeft drie standen (leeg, wit, zwart), dus een blok van 12 velden heeft
3^12 = 531.441 opstellingen. Per opstelling staat er een getal in een tabel, geleerd uit miljoenen stellingen. Zo leert de evaluatie
vormen die geen dammer met een term zou beschrijven: welke schijven elkaar steunen, wat vastzit, waar een schot dreigt.

De eerste blokken waren 3 rijen van 8 velden. Op vaste diepte 8 wonnen ze +42 ± 13, maar op 20 ms per zet verloren ze -9 ± 11: ze maakten
elke evaluatie 1,45 keer zo duur. Pas toen de index van een blok per bordrij uit een tabel kwam (een opzoeking per rij in plaats van per
veld), werden ze winst: **+51 ± 15** op 500 ms per zet en +53 ± 15 op 1 seconde (zelfspel, 31 okt). Kennis loont meer naarmate er meer
denktijd is.

### Scans indeling, en waar het gat zat

Scan doet dit ook, en zijn evaluatie is openbaar. Volgens zijn broncode (eval.cpp): 8 overlappende rechthoeken van 4 kolommen bij 6 rijen,
dus 12 velden en 3^12 opstellingen per tabel, met een waarde voor het middenspel en een voor het eindspel. Daarnaast materiaal, een tabel
voor de dam, de beweeglijkheid van de dam, de balans links en rechts, en een regel voor remiseachtig materiaal. Zijn tabellen hebben een waarde
voor bijna elke opstelling, ook voor opstellingen die in partijen nooit voorkomen.

Op 31 okt stonden we op 100 ms per zet **-333 ± 18** tegen Scan (13,5 tegen 24,0 ply). Om eval en zoektocht uit elkaar te halen, speelden we
op gelijke diepte tegen Scan met handicap 1. Dat is een instelling van de Scan-versie van lidraughts: zijn rustzoeker doet dan in de bladen
alleen slagen, zoals de onze toen. Daar verloren we -128 (8 ply) en -114 (10 ply). Toen bouwden we een proefversie van **onze zoektocht met
Scans evaluatie**: +11 ± 17 op 8 ply en +57 ± 16 op 10 ply tegen hetzelfde Scan. Het verschil op gelijke diepte zat dus helemaal in de
evaluatie, en niet in een losse term, maar in het geheel: een evaluatie die als een geheel geleerd is, met tabellen die overal een
redelijke waarde hebben.

Daaruit volgden de stappen van de weken erna:

- **Volle dekking.** Elke opstelling van een 4x6-blok krijgt een waarde als som van de 3x3-vierkanten erin, plus een correctie voor
  opstellingen die vaak genoeg voorkomen. Tegen de 3x8-blokken: **+60 ± 11** op 100 ms en **+55 ± 15** op 500 ms (zelfspel, 31 okt).
- **Dammen uit de blokken.** Een blok kijkt alleen naar de schijven; een dam staat nu hier en dan daar, zijn invloed regelt de zoektocht. Met
  de damgewichten samen opnieuw geleerd: gelijk (-1 ± 11 op 100 ms), maar eenvoudiger.
- **Blokken per fase**: een tabel voor het middenspel en een voor het eindspel, vloeiend gemengd naar het aantal stukken. Met nieuwe labels:
  **+58 ± 11** op 100 ms en +53 ± 14 op 500 ms (zelfspel, 1 nov).
- **Twaalf blokken**: Scans acht plus vier blokken in het midden van het bord: +32 ± 12 (zelfspel, vaste diepte 8).
- **Wie aan zet is.** Dezelfde opstelling is meer waard als jij aan zet bent. Tabellen apart voor "aan zet" en "niet aan zet" overschoten
  (-10 ± 12); het gemiddelde plus een deel (alpha) van het verschil werkte: +33 ± 12 op vaste diepte 8, +11 ± 10 op 100 ms.

Begin november was de evaluatie: 12 blokken van 4x6, in 4 fasen, per kant aan zet, met materiaal, dammen, lopers, driehoek en kegel ernaast.

### De houttabel

Hout is materiaal: hoeveel schijven en dammen elke kant heeft. Onze labels (de zoekwaarden waarop we leren) **overschatten een voorsprong
met dammen aan beide kanten** sterk. Een voorbeeld uit 4 miljoen partijstellingen: drie dammen en een schijf tegen twee dammen scoort in
werkelijkheid 50%, het label zegt 96%. Ook Scans zoekwaarde op 16 ply zegt 94%. Leren op zulke labels leert de verkeerde les.

De **houttabel** zet al het materiaal in een opzoeking: per verhouding (dammen 0-3 en schijven 0-20 per kant) een factor en een verschuiving
die de rest van de evaluatie bijstellen, geleerd op de **uitslag** van partijen. Bij veel remiseachtig materiaal deelt hij de evaluatie
dus naar beneden. Tegen Scan op 100 ms (4032 partijen, 12-13 nov): zonder -98, met Scans eigen remiseregel -79, met de houttabel **-71**;
in zelfspel op vaste diepte 10 **+21 ± 5**.

Van deze tabel is nu alleen het deel voor schijven nog over. Wat een dam waard is, en hoe remiseachtig een verhouding is, weet het netwerk
sinds eind december zelf (zie "Wat er van de houttabel overbleef" in hoofdstuk 6).

### Het centrum

Waar zag Scan iets wat wij niet zagen? In 116 momenten uit onze verloren partijen zag Scan voordeel en wij niet. In 82 daarvan zag onze
zoektocht met Scans evaluatie het al op 1 ply: geen kwestie van diepte. Het patroon: de tegenstander bezet het centrum in onze helft
(velden 27-29, gesteund vanaf 22-23), wij zijn teruggedrongen. Scan geeft ongeveer 0,16 schijf per extra schijf op die velden. Bij ons hief
een geleerde term voor het centrum op wat de blokken zagen. Ons vermoeden: zelfversterking, omdat we leren op labels uit onze eigen
zoektocht. De term weglaten maakte het niet beter (-113 ± 6, zelfspel, vaste diepte 10): hij hield de evaluatie in evenwicht met de
blokken. Het probleem zat in het geheel, en daarom zochten we een vorm die het geheel leert (hoofdstuk 4).

### Waar het eindigde

Met de nieuwe zoekregels uit hoofdstuk 2 stond deze evaluatie half november vlak onder Scan: op 100 ms per zet **-12 ± 6** (16-kernige
pc, 4032 partijen), op 500 ms per zet **-8 ± 9** (2040 partijen). Na een correctie van de meetopzet (de foutmarge, en Scans tijdgebruik) was
het op 500 ms **-4**: dicht bij Scan, met 1,4 keer zoveel rekentijd.

Daarna liep het vast. Elke stap die tegen onszelf winst gaf, was tegen Scan gelijk of een stap terug. De weg van -333 naar -4 kwam vooral
van buiten: Scans zoekideeën, de houttabel op de uitslag, snelheid. Met veel bijstellen was het niveau van Scan misschien te halen, maar we
wilden ook iets nieuws proberen: een kleine neurale laag, in de geest van NNUE uit het schaken.

### Wat niet werkte

| Idee | Uitslag | Meting |
|----------|----|------|
| Alle gewichten passen op de uitslag | -64 ± 11 | zelfspel, 20 ms |
| Blokken van 3x10 in plaats van 3x8 | -12 ± 11 | zelfspel, 100 ms |
| Fasetabellen met harde grenzen in plaats van vloeiend | -19 ± 11 | zelfspel, 100 ms |
| Een vaste bonus voor wie aan zet is | -50 en -27 ± 12 | zelfspel, vaste diepte 8 |
| De middenblokken uit in het eindspel | -14 en -12 ± 6 | zelfspel, vaste diepte 10 |
| De laatste fase leren op de uitslag | -29 ± 6 | zelfspel, vaste diepte 10 |
| Labels op 14/15 ply in plaats van 12/13 | -6 ± 5 | zelfspel, vaste diepte 10 |
| Een tabel per verhouding schijven, op de uitslag | -128 tegen -74 | tegen Scan, 100 ms |

## 4. De hybride stap: een enkele laag

### Het idee

Een tabel per blok telt de blokken los op. Wat niet in één blok past, zoals "deze vleugel is sterk en die zwak", ziet een som van tabellen
niet. Een **laag** kan dat wel: elk blok geeft niet één getal maar een rij getallen (een vector), alle vectoren worden opgeteld, en pas
daarna wordt er een knik toegepast. Zo kunnen blokken elkaar versterken of opheffen.

In gewone woorden:

- Een blok is nu een vierkant van **4x4 velden**; daarin liggen 8 speelvelden. Elk veld heeft drie standen: leeg, een eigen schijf of een
  schijf van de ander, bekeken vanuit een kant. Een blok heeft dus 3^8 = 6561 opstellingen.
- Per opstelling heeft de laag een los getal en een vector van bijvoorbeeld 128 getallen (de **breedte**).
- De evaluatie is: de som van de losse getallen, plus de som van alle vectoren met een knik (negatieve getallen worden 0), maal een vaste
  rij gewichten.
- Na een zet veranderen maar een paar velden. Alleen de blokken waarin een veld veranderde worden bijgewerkt: oude vector eraf, nieuwe
  erbij. Dat maakt het snel genoeg voor een zoektocht.

Dit lijkt op NNUE uit het schaken, maar de invoer is anders: geen afzonderlijke stukken op velden, maar opstellingen van een blok. De laag
gebruikt de kennis van de blokken van hoofdstuk 3 en voegt het samenspel toe.

Een voorproef buiten de engine (19 nov, 10 miljoen stellingen zonder dammen): een laag boven 16 blokken voorspelde de labels met bijna de
helft minder fout dan dezelfde blokken los opgeteld (0,0056 tegen 0,0099).

### Negen of zestien blokken

Er zijn twee natuurlijke indelingen. **Negen blokken** (rijen en kolommen 1-4, 4-7 en 7-10) overlappen weinig: een veld ligt gemiddeld in
1,4 blokken, een zet raakt ongeveer 3 blokken. **Zestien blokken** (begin op rij en kolom 1, 3, 5, 7) overlappen meer: een veld ligt in 2,6
blokken, een zet raakt er ongeveer 5. Zestien voorspelde ongeveer 4% beter, maar per blok bijwerken bleek de dure stap, niet de breedte.
Instructies per evaluatie in het middenspel, t.o.v. de oude blokken: 9 blokken x 64 breed 1,15x, 9 x 128 1,28x, 16 x 64 1,34x. Dus: **9
blokken, breed**.

### Wat erbij kwam

- **Wie aan zet is.** De laag rekent twee keer: vanuit wit en vanuit zwart. De uitkomst mengt beide, met een gewicht (alpha) voor wie aan zet
  is: 0,45. Het hele gewicht naar de kant aan zet was slechter (zoals bij de blokken), en het gewicht meeleren ook. Zie "Wie aan zet is"
  hieronder.
- **Dammen als invoer.** In de blokken tellen dammen als leeg. Daarom krijgt de laag per veld nog een regel "eigen dam hier" en "dam van de
  ander hier". Tegen Scan op 60.000 knopen: zonder +33, met +51 (breedte 128).
- **Minder losse termen.** De laag nam veel over: balans, beweeglijkheid van de dam, veilige zetten konden weg. De evaluatie werd: de
  houttabel (materiaal, hoofdstuk 3), een paar termen voor lopers, en de laag.

Op 20 nov werd de laag standaard: 9 blokken, breedte 160, met dammen. Tegen Scan op 500 ms per zet **+17 / +17** (2040 partijen per reeks),
waar de oude evaluatie -4 / -7 stond. Voor het eerst duidelijk boven Scan op tijd (wel met de 1,4 keer rekentijd uit "Hoe we meten").

### Wie aan zet is

Dit is een van de punten waarop AnaDam duidelijk anders werkt dan Scan. Scan geeft een stelling een waarde vanuit wit en draait voor zwart
alleen het teken om: wie aan zet is, verandert de waarde verder niet. In dammen bestaat geen pas, en wachtzetten zijn schaars. Wie aan zet
is, moet iets doen. Vaak is dat een voordeel (een tempo, een slag of offer die klaarstaat), soms een nadeel (zetdwang). AnaDam laat de
waarde daarom afhangen van wie aan zet is.

**Een voorbeeld.** Wit heeft een schijf op 32, zwart een schijf op 26, verder niets.

- *Wit aan zet:* 32-27. Zwart heeft nu maar een zet, 26-31, en wit slaat 27x36. Wit wint.
- *Zwart aan zet:* 26-31. De schijven raken elkaar niet meer, beide halen een dam: remise.

Dezelfde stelling is dus winst of remise, alleen door wie aan zet is. De evaluatie van AnaDam ziet het, zonder te zoeken: +0,26 schijf
met wit aan zet, -0,46 met zwart aan zet. Een evaluatie die alleen het teken omdraait, geeft beide keren hetzelfde getal.

Zo'n verschil is niet zeldzaam. In de eindspeldatabase (2 tot 5 schijven, geen dammen, willekeurige stellingen waarin geen van beide kan
slaan) hangt de uitslag in 19% van de stellingen af van wie aan zet is: in 17% is aan zet zijn beter (bijvoorbeeld winst tegen remise), in
2% slechter (zetdwang). In 1% verliest wie aan zet is, welke kant dat ook is.

**Hoe groot het verschil is.** Gemeten op 5 en 6 nov: dezelfde stelling twee keer doorgerekend (10 ply), een keer met wit en een keer met
zwart aan zet.

- In stellingen uit partijen was aan zet zijn gemiddeld 0,28 schijf waard. De mediaan was maar 0,03; in 9% was het meer dan een schijf, en
  in 27% was aan zet zijn juist een nadeel.
- In de bladen van de zoekboom was het gemiddeld 0,65 schijf (mediaan 0,12). Alfa-beta bekijkt ook stellingen na slechte zetten, en daar
  staat vaak tactiek klaar voor wie aan zet is.
- Een evaluatie die niet weet wie aan zet is, zat in die bladen gemiddeld 0,4 schijf te laag voor de kant aan zet.
- Bij een eerste dam (dam en n schijven tegen n+2 tot n+4 schijven) was het met 12 ply gemiddeld 1,4 schijf (mediaan 0,5; 8 dec).

**Hoe.** De evaluatie kent beide gezichtspunten. Bij de blokken waren dat aparte tabellen voor "eigenaar van het blok aan zet" en "niet aan
zet". De eerste lagen rekenden twee keer, vanuit wit en vanuit zwart, met dezelfde gewichten. De uitkomst was het gemiddelde van beide, plus
een deel (alpha) van het verschil ten gunste van wie aan zet is. Sinds 25 dec rekent de laag één keer, vanuit wie aan zet is (zie "Eén blik
in plaats van twee" in hoofdstuk 5).

**Waarom niet het hele verschil.** Leer je het volle verschil, dan gaat de wortelwaarde per iteratie heen en weer: oneven dieptes geven een
andere waarde dan even dieptes. Op 1000 stellingen schommelde de waarde van diepte naar diepte zonder kant aan zet rond +0,09 en -0,09
schijf, met het volle verschil rond -0,17 en +0,15. Bij alpha ongeveer 0,37 was de schommeling weg. De labels komen uit een zoektocht, en
een zoektocht stopt bij voorkeur in een blad dat gunstig uitvalt; met het volle verschil leert de evaluatie die voorkeur mee. Wat goed
werkte lag daaronder: 0,25 bij de blokken, 0,45 bij de laag. Er blijft dus een kleine schommeling over, en dat is goed: aan zet zijn is echt
iets waard. De vorm van 25 dec, met een tussenlaag en één blik, gebruikt het hele verschil wel en speelt minstens zo goed. Waarom het daar
wel kan, hebben we niet uitgezocht.

**Wat het opleverde.**

- Blokken: +33 ± 12 bij vaste diepte 8 en +11 ± 10 op 100 ms per zet (zelfspel, 6 nov).
- Laag (9 blokken, breedte 32, tegen Scan op 20.000 knopen): alpha 0 -46, 0,3 -35, 0,6 -36, 1 -54. Zowel niets als alles is slechter.

**Waar het doorwerkt.**

- *Evaluatie:* tot 25 dec twee gezichtspunten in plaats van een, en de menging met alpha. Dat kostte rekenwerk: de laag hield beide sommen
  bij.
- *Leren:* de labels komen uit een zoektocht en bevatten zelf al een voorkeur voor wie aan zet is. Daarom leren we de menging niet mee
  (alpha meeleren was slechter), maar zetten we hem vast.
- *Transpositietabel:* wie aan zet is zit in de sleutel. Een waarde omdraaien voor dezelfde opstelling met de ander aan zet kan niet: waar
  we het maten (23 nov) week die omgedraaide waarde gemiddeld 0,26 tot 0,38 schijf af, en in 15 tot 27% meer dan een halve schijf.
- *Eerste dam:* daar is het verschil het grootst (gemiddeld 1,4 schijf). Het verschil dempen maakte de evaluatie daar slechter.
- *Zoeken:* de waarde aan de wortel verschilt meer van diepte tot diepte. Een aspiratievenster (de wortel zoeken met een smal venster rond
  de vorige waarde) moet daarom breder zijn dan in een programma zonder kant aan zet. Een venster van een halve schijf scheelde 14% knopen
  op 14 ply, maar in partijen werd de engine er niet dieper of sterker van. Zoeken met alleen even of alleen oneven reducties maakte geen
  meetbaar verschil (+3 ± 8,5).

### Breder, en beter leren

**Leren op de GPU.** Het leren gebeurt in PyTorch op de grafische kaart van de laptop (Nvidia) of de Mac. Breedte 128 op 41 miljoen
stellingen: ongeveer 35 seconden per ronde over de hele set, 21 rondes in een kwartier. Op de processor duurde dat uren.

**De breedte** (zelfde leerset van 215 miljoen stellingen, tegen Scan op 60.000 knopen): 160 breed +65 / +67, 192 breed +68 / +72, **256 breed
+80 / +80**, 384 breed +77 / +79. Op x86 met AVX2 kostte 256 tegen 160 nauwelijks iets (+0,3% instructies), op de Mac (arm) 12,5% per knoop.

**Weging naar onzekerheid.** We maten waar fouten in de laag het meest kosten: zetten we er met opzet ruis op, dan kostte dat het meest in
stellingen waar het materiaal gelijk staat, en bijna niets waar één kant al ver voor staat. Daarom tellen stellingen bij het leren mee naar
hoe ver de houttabel en de lopers uit het evenwicht zijn: gewicht 1 binnen een halve schijf, 0,8 tot anderhalve schijf, 0,3 tot drie
schijven, 0,07 daarboven. Breedte 256 zonder weging +80 / +80, met weging **+86 / +87** (tegen Scan, 60.000 knopen).

**Een mix van partijen.** De leerstellingen komen uit onze eigen partijen. We mengden er stellingen bij uit partijen tegen Scan en uit
partijen met scheve sterkte (in elke vierde partij speelt een kant 2 ply minder diep, zodat er ook fouten en uitgespeelde voordelen in
zitten). Breedte 256 met weging en mix: **+98 / +100** tegen Scan op 60.000 knopen; op 500 ms per zet **+34** (2040 partijen), waar de
laag van 160 breed +22 haalde. Dat werd op 28 nov de standaard.

Tegen Kingsrow (versie 1.63, zonder boek en database, 1 thread, 500 ms per zet) zagen we deze stappen niet: alle varianten +21 tot +29.

## 5. Een tussenlaag

### Waarom opnieuw kijken

Een tweede laag na de eerste (een **tussenlaag**) maakt de evaluatie rijker: de 2 x 256 getallen na de knik gaan naar 32 getallen, weer met
een knik, en dan naar de uitkomst. Maar die stap is een gewone matrixvermenigvuldiging, elke evaluatie opnieuw: 512 x 32 = 16.384
vermenigvuldigingen. Die kosten hangen alleen af van de breedte, niet van het aantal blokken. Daarmee draait de afweging van hoofdstuk 4
om: met een tussenlaag is **16 blokken x 128** goedkoper dan 9 blokken x 256, terwijl het evenveel invoer heeft.

Daarbij telt de iPhone mee: op arm doet een vectorinstructie (NEON) 8 getallen van 16 bits tegelijk, op x86 (AVX2) 16. Wat op een pc
nauwelijks iets kost, kost op een telefoon twee keer zoveel.

### De vormproef

Alle vormen leerden we koud op dezelfde set van 108 miljoen stellingen (3-4 dec). Tegen Scan, op 60.000 en op 200.000 knopen per zet:

| Vorm | 60.000 knopen | 200.000 knopen |
|---|---|---|
| 9 blokken x 256 (de standaard toen) | +99 / +103 | +78 |
| 9 x 256, tussenlaag 32 | +105 / +111 | +82 |
| **16 x 128, tussenlaag 32** | +106 / +108 | +79 |
| 16 x 96, tussenlaag 32 | +103 / +104 | |
| 16 x 64, tussenlaag 32 | +97 / +98 | |
| 16 x 128 zonder tussenlaag | +98 / +98 | |
| 16 x 64, twee tussenlagen van 16 | +98 / +95 | |
| 9 x 128, tussenlagen 32 en 16 | +101 / +104 | |

De tussenlaag is ongeveer 8 Elo waard. 16 x 128 en 9 x 256 zijn met tussenlaag even sterk; rechtstreeks tegen elkaar op 500 ms per zet: +1 ± 8
(zelfspel, 16-kernige pc en Mac). Maar tot dezelfde diepte is 16 x 128 op x86 ~10% en op arm ~25% sneller. Daarom **16 blokken x 128 met een
tussenlaag van 32**, met drie extra rondes leren: tegen Scan op 60.000 knopen **+117 / +117**, op 500 ms per zet **+40** (2040 partijen, de
standaard ervoor +35), tegen Kingsrow op 500 ms **+37 ± 9** (ervoor +32). Standaard sinds 5 dec.

### Bijwerken of opnieuw optellen

Bij elke zet de veranderde blokken bijwerken scheelt rekenwerk, maar het vraagt ook dat je de sommen van de vorige stelling bewaart en
terugzet. Bij 16 blokken raakt een zet er gemiddeld ongeveer 5. We maten beide (zelfde knopen, zelfde uitkomst): op x86 (AVX2) even snel,
op arm (NEON) is bijwerken sneller. De engine werkt dus overal bij. In het middenspel veranderen er per evaluatie gemiddeld 5,5 velden en
zo'n 16 blokvectoren.

### Een derde laag

Nog een tussenlaag (128 -> 32 -> 32 -> 1) won op 60.000 knopen tegen Scan ongeveer 7 Elo (+113 / +114), maar kost 5% per knoop. Op 500 ms
per zet rechtstreeks: **-1 ± 8** (zelfspel). Geen winst; eruit. Op 24 dec opnieuw geprobeerd op de laag van nu (192 -> 32 -> 32 -> 1), drie
keer geleerd met een ander begin: tegen Scan op 200.000 knopen +90 / +85 / +92, zonder derde laag +96 / +90 / +88. Weer geen winst, al is
een verschil van een paar Elo zo niet te zien.

Op 26 dec een derde keer, met een betere meting: 10 in plaats van 4 willekeurige openingszetten, zodat bijna alle partijen verschillend
zijn. Weer elke vorm drie keer geleerd, 8064 partijen per keer tegen Scan op 200.000 knopen (± 4 per getal). De rekenlus van de lagen is
intussen zonder sprongen, dus een laag erbij kost nog maar weinig:

| Achter de blokken | Elo | Verloren partijen | Extra tijd per knoop, pc | Mac |
|---|---|---|---|---|
| 192 -> 32 (nu) | +94 / +93 / +96 | 96 / 82 / 93 | | |
| 192 -> 32 -> 32 | +97 / +97 / +98 | 62 / 58 / 82 | 2 tot 5% | 1 tot 2% |
| 192 -> 64 -> 64 | +97 / +102 / +96 | 81 / 85 / 82 | 5 tot 8% | 9 tot 10% |

Over de drie keer samen +3,4 ± 3,1 voor twee lagen van 32 en +4,6 ± 3,1 voor twee lagen van 64. Een derde laag helpt dus een beetje. Op
tijd is dat nog niet gemeten; hij zit nog niet in de engine.

### Eén blik in plaats van twee

Tot 25 dec las de laag een stelling twee keer, vanuit wie aan zet is en vanuit de ander, uit dezelfde tabel. Dat leek nodig omdat de waarde
afhangt van wie aan zet is. Maar dat weet de eerste blik al: hij kijkt altijd vanuit wie aan zet is. Wat voegt de tweede dan toe? We leerden
vijf vormen op dezelfde set, even lang (19 tot 23 dec), en vergeleken de fout op stellingen die niet meededen met het leren:

| Vorm | Fout (x 1000) |
|----------|----|
| Eén blik, breedte 128 | 7,67 |
| Twee blikken uit dezelfde tabel, breedte 128 (de vorm van toen) | 7,29 |
| De tweede keer niet het gedraaide bord, maar per blok een vaste, willekeurig gekozen andere regel uit de tabel | 6,94 |
| Twee blikken, elk met een eigen tabel van breedte 128 | 6,83 |
| **Eén blik, breedte 256** | 6,90 |

Het tweede gezichtspunt zelf droeg dus niets bij: een willekeurige andere regel deed het beter. De winst zat in de extra getallen. En
doordat een regel twee rollen moest spelen (voor wie aan zet is en voor wie dat niet is), ging er iets verloren.

In partijen is het verschil klein. Elke vorm drie keer geleerd, tegen Scan op 200.000 knopen gemiddeld: +85 voor de vorm van toen, +89 voor
twee eigen tabellen van 128, +91 voor één blik van 192. Rechtstreeks tegen de vorm van toen op 500 ms per zet: +2 / +0 / +1 voor één blik
van 192. We kozen die laatste: de eenvoudigste, en op de Mac 5 tot 12% meer knopen per seconde.

### De tussenlaag sneller

Een profiel liet zien dat de tussenlaag 19% van de tijd kostte, en vooral door sprongen die de processor niet kon voorspellen: na de knik is
een groot deel van de 256 getallen 0, en de lus sloeg die over met een test per groep. Nu zet de engine eerst de getallen die niet 0 zijn op
een rij (via een tabel per bitmasker) en rekent daarna een rechte lus zonder sprongen. Zelfde uitkomst, 12 tot 20% minder tijd (x86 12-16%,
Mac 20%). De laatste stap rekent met een expliciete fma-instructie, zodat x86 en arm precies dezelfde getallen geven.

### Hoeveel blokken, en hoe breed?

Meer blokken zien meer velden in samenhang. Maar elk blok is ook een regel erbij om op te zoeken en op te tellen. Daar staat iets tegenover:
met meer blokken kan de vector smaller, en een smalle vector maakt de stap naar de tweede laag goedkoper. Het rekenwerk per stelling bestaat
dus uit twee delen die tegen elkaar in werken. De eerste laag kost blokken x breedte optellingen, de tweede laag breedte x 32
vermenigvuldigingen.

We vergeleken vier indelingen met ongeveer evenveel optelwerk: negen blokken die elkaar nauwelijks overlappen, de zestien van nu, die
zestien plus een band van vier over het midden (twintig), en die zestien plus negen die een veld schuin verschoven zijn (vijfentwintig).

| Vorm | Eerste laag: optellen | Tweede laag: alles uitrekenen | Tweede laag: alleen wat niet nul is |
|---|---|---|---|
| 9 blokken x 384 | 3.456 | 12.288 | ongeveer 830 |
| 16 blokken x 192 | 3.072 | 6.144 | 640 tot 800 |
| 20 blokken x 160 | 3.200 | 5.120 | niet geteld |
| 25 blokken x 128 | 3.200 | 4.096 | ongeveer 480 |

Reken je de tweede laag helemaal uit, dan zijn 25 smalle blokken veruit het goedkoopst. Maar de engine slaat de nullen over (zie De
tussenlaag sneller), en dat draait het om. Na de knik zijn van 384 getallen er ongeveer 26 niet nul, van 192 ongeveer 20 tot 25 en van 128
ongeveer 15. De tweede laag kost dan bijna niets meer, hoe breed de vector ook is. Wat overblijft is het opzoeken en optellen van de
blokken, en daar zijn 25 blokken juist duurder. Gemeten: 52 instructies per knoop minder in de tweede laag, 203 meer in de eerste.

Dat is de snelheid. De kennis meet je in partijen. Elke vorm drie keer geleerd op dezelfde 248 miljoen stellingen, 8100 partijen per keer
tegen Scan op 200.000 knopen per zet (27 dec); het verschil is met 16 x 192 -> 32, per opening vergeleken:

| Vorm | Tegen Scan | Verschil | Tijd per knoop, pc |
|---|---|---|---|
| 9 x 384 -> 32 -> 32 | +97 / +95 / +93 | -1,3 ± 3,1 | +2 tot +4% |
| 16 x 128 -> 32 -> 32 | +92 / +92 / +90 | -4,8 ± 3,1 | -8 tot -10% |
| 16 x 192 -> 32 | +97 / +97 / +94 | | |
| 16 x 192 -> 32 -> 32 | +98 / +98 / +100 | +1,9 ± 3,1 | 0 tot +1% |
| 16 x 256 -> 32 -> 32 | +97 / +102 / +102 | +3,6 ± 3,1 | +5 tot +7% |
| 16 x 256 -> 64 -> 64 | +103 / +105 / +103 | +6,8 ± 3,1 | +14 tot +17% |
| 20 x 160 -> 32 -> 32 | +93 / +92 / +93 | -3,4 ± 3,0 | |
| 20 x 160 -> 64 -> 64 | +96 / +95 / +95 | +0,4 ± 3,1 | |
| 25 x 128 -> 32 -> 32 | +93 / +96 / +94 | -2,2 ± 3,1 | ongeveer +2% |
| 25 x 128 -> 64 -> 64 | +97 / +98 / +97 | +1,0 ± 3,1 | |

Hoe je het optelwerk verdeelt maakt voor de sterkte dus weinig uit: negen brede of vijfentwintig smalle blokken, alles ligt binnen een paar
Elo. Een bredere vector en grotere lagen erachter helpen wel, maar kosten tijd. De vuistregel is dat 10% meer rekentijd ongeveer 3 Elo kost
(bij een halve seconde per zet). Van de +6,8 van de grootste vorm blijft dan 2 tot 3 over. Kennis en snelheid houden elkaar hier bijna in
evenwicht. Zestien blokken kosten de minste tijd van de indelingen die we op tijd maten en verliezen niets aan kennis, dus daar bleven we
bij.

**Het optimum schuift mee met de rekenkern.** Op 5 dec was 16 x 128 even sterk als 9 x 256 en vooral goedkoper, want de tweede laag was toen
een grote post. Sinds de nullen echt overgeslagen worden, is breedte daar bijna gratis en telt vooral het optelwerk. Ook het apparaat doet
ertoe: een pc telt meer getallen tegelijk op dan een telefoon, dus daar is breedte goedkoper. Na elke versnelling hoort de vorm dus opnieuw
bekeken te worden.

Een eerdere, kleinere proef (25 dec, 50 miljoen stellingen, twee lagen van 64) gaf hetzelfde beeld: 16 x 128 +57 / +57 / +52, 25 x 80 +56 /
+50 / +57.

### De rekenkern (27 dec)

Tot dan hield de engine per stelling de som van de 16 regels bij: verandert er iets op het bord, dan alleen de blokken bijwerken die
veranderen. Dat klinkt zuinig, maar tussen twee evaluaties in het middenspel verandert er iets in 9 van de 16 blokken, en elk veranderd blok
kost een regel eraf en een regel erbij. Alles elke keer opnieuw optellen is dus evenveel werk, en veel eenvoudiger. De nieuwe kern doet dat,
met regels van 8 in plaats van 16 bits (per kolom een eigen schaal), en met de breedste rekeninstructies die de processor heeft: AVX2 of
AVX-512 op een pc, NEON op een Mac of telefoon. De uitkomst is overal precies gelijk. Tijd per knoop in het middenspel: **-12%** op een pc met
AVX2, **-22%** met AVX-512, **-14%** op de Mac. Het afronden naar 8 bits kost 0,1 Elo, en het netwerk is half zo groot.

### Kwadraat en zeven soorten stellingen (27 en 28 dec)

Twee kleine veranderingen maken het netwerk slimmer zonder het breder te maken.

**Een kwadraat na de knik.** Elk van de 192 getallen gaat na de knik in het kwadraat voordat het de volgende laag in gaat. Een kwadraat van een
som bevat de producten van alle paren: zo kan het netwerk "dit blok én dat blok" uitdrukken, en niet alleen "dit plus dat". De fout bij het
leren zakt 3 tot 4%, twee matches gaven +5 ± 3 en +5 ± 2 (zelfspel, 30.000 knopen), en het kost 3 tot 5% rekentijd.

**Eigen regels per soort stelling.** Dezelfde opstelling in een blok betekent in de opening iets anders dan in het eindspel of met een dam op het
bord. Daarom heeft elke opstelling nu een gemeenschappelijk deel plus een eigen deel per soort: vier soorten zonder dam, naar het aantal
stukken (31 of meer, 23 tot 30, 15 tot 22, minder), en drie met een dam (van wie aan zet is, van de ander, van allebei). Bij het rekenen zijn het
gewoon andere regels, dus het kost bijna niets: 2 tot 3% tijd voor **+6 ± 2** (zelfspel, 30.000 knopen). In november mislukten aparte tabellen per
fase nog. Het verschil is het gemeenschappelijke deel: wat overal geldt, leert het netwerk van alle stellingen samen.

Het geheugen valt mee, omdat van de 6561 mogelijke opstellingen per blok de meeste nooit voorkomen. Een kleine tabel wijst per opstelling de
regel aan; er zijn er 25.103, keer zeven soorten.

Grotere blokken (4x5, zoals sommige andere programma's) weten meer: de fout zakt 5 tot 9%. Maar de vier keer zoveel regels passen niet meer in het
snelle geheugen, dus elke knoop kost 8 tot 15% meer. Samen: gelijk (+1 ± 2). Hetzelfde geldt voor breder: 254 in plaats van 190 getallen is +3 ± 2
bij evenveel knopen en +1 ± 1 bij evenveel tijd.

### De vorm nu

- 16 blokken van 4x4 (overlappend, om de twee velden), plus per veld een regel voor een eigen dam en een dam van de ander.
- Per opstelling een regel van 192 getallen van 8 bits: 190 voor de vector en 2 voor een losse waarde. Zeven keer, een keer per soort stelling.
- Een blik: altijd vanuit wie aan zet is (voor zwart wordt het bord gedraaid en worden de kleuren gewisseld).
- De som van alle regels, de knik, het kwadraat, en dan 192 -> 32 -> 32 -> 1.
- Samen **34 MB**, ingepakt (zstd) 20 MB. Het zit in het programma zelf.
- Ernaast een kleine tabel voor het aantal schijven van beide kanten en vijf gewichten voor lopers vlak voor de damlijn. De rest weet het netwerk.

## 6. Leren

### Waarop we leren

Een leerstelling heeft een **label**: een getal dat zegt hoe goed de stelling is. Tot eind december was dat de waarde die een zoektocht van 4
tot 12 ply met de beste versie van dat moment eraan gaf. Zo leert de evaluatie in één keer te zien wat anders zoveel ply rekenen kost. De
uitslag van de partij als label is grof (winst, remise, verlies) en hangt af van alle fouten die later nog gemaakt werden; daarmee verloren we
elke keer. Sinds 28 dec zit het label ertussenin, en dat was een van de grootste stappen van december: zie "Leren waar de partij heen gaat".

De stellingen kwamen voor ongeveer 95% uit de **zoekboom**: bladen van zoektochten in partijen, de stellingen die de evaluatie in het echt te
zien krijgt. Ongeveer 5% waren gespeelde partijstellingen. Bij de blokken van hoofdstuk 3 lieten we stellingen met 5 stukken of minder weg:
daar beslist de eindspeldatabase toch, en duizenden databaseremises met label 0 leerden de evaluatie dat dammen in het eindspel niets waard
zijn.

### Rondes

Labels uit een oudere versie zijn minder goed dan die van de nieuwste. Daarom gaat het in **rondes**: met de nieuwste versie opnieuw
labelen, opnieuw leren, en meten. De leerset groeide van 15 miljoen stellingen (19 nov) via 68 miljoen naar ruim 200 miljoen. Opnieuw
labelen op 12 ply haalt 16 tot 30 stellingen per seconde per proces; de hele set kost op drie machines samen een dag of meer. Met de blokken
van hoofdstuk 3 bracht een ronde ongeveer +12 (zelfspel, vaste diepte 10). Met de laag was het kleiner: de nieuw gelabelde set tegen de oude
op 500 ms per zet +4 (zelfspel, zes reeksen op drie machines).

Half december begonnen we met een nieuwe set: 192 miljoen stellingen uit zelfspel vanaf tien willekeurige zetten. We gebruiken er de helft
van (zie hieronder), en dezelfde stellingen nog eens met de ander aan zet als die niet kan slaan: samen 186 miljoen. De tien willekeurige
zetten zijn belangrijk. Met zes willekeurige zetten speelde elke opening zich op vaste knopen steeds hetzelfde uit, en was per ply maar 7
tot 8% van de stellingen verschillend. Met tien was het 65 tot 68%.

### Een keuze uit de set

Niet elke stelling leert evenveel. We kiezen stellingen met een kans naar hoe ver de laag ernaast zit (minstens 0,1) en wegen ze bij het
leren met 1 gedeeld door die kans, zodat het gemiddelde klopt. De helft van de set (108 miljoen stellingen) dekt 99% van de fout. Tegen Scan op
60.000 knopen (breedte 128): alles +64, de helft +62, een derde +56. Met de helft leren is twee keer zo snel, en kost bijna niets. Zonder de
weging was de keuze slechter dan willekeurig.

### Dieper labelen loont niet meer

Zelfde 8,5 miljoen stellingen, breedte 128, tegen Scan op 60.000 knopen: het oude label +28 / +28, gelabeld op 12 ply +34 / +36, op 14 ply
+32 / +35. Tussen 12 en 14 ply zit niets meer; meer stellingen helpen meer dan diepere labels. Maar ondiep labelen met veel meer stellingen
in dezelfde rekentijd haalde het toen ook niet in: een hele ronde op 4 ply gaf +85 / +87, tegen +98 / +100 voor de standaard. Dat veranderde
eind december (zie hieronder).

**Alleen de onrustige stellingen dieper** (10 dec) werkt wel. Op 8 ply labelen kost ruim een kwart van de tijd van 12 ply. Waar een dieper
label anders uitvalt, is vooraf te zien: aan hoeveel de waarden op 4, 6 en 8 ply van elkaar verschillen. De onrustigste 20% van de
stellingen vangt 76% van de verschuiving tussen 12 en 14 ply. Weer op 8 miljoen stellingen, breedte 128, tegen Scan op 60.000 knopen: alles
op 12 ply +23 / +24, alles op 8 ply met de onrustigste 10% op 14 ply +26 / +28, met de onrustigste 20% +29 / +26. Minstens zo goed dus, in
naar schatting de helft van de rekentijd.

### Meer stellingen, minder diep (27 dec)

Hoeveel stellingen heb je nodig? Hetzelfde netwerk geleerd op een kwart, de helft en alles van 354 miljoen stellingen scheelde ongeveer 11 en 4
Elo: elke verdubbeling levert nog iets op. En hoe diep moet het label zijn? Dezelfde 36 miljoen stellingen, gelabeld op 4 ply met het beste
netwerk van dat moment, leerden iets beter dan met hun oude labels van 8 tot 14 ply. Zo'n label kost een achtste van de tijd.

Waarom is 4 ply genoeg? We rekenden 120.000 stellingen tot 14 ply door en keken wat er tussen 4 en 14 ply nog verandert. Dat is best veel, maar
van dat verschil is maar 3% te voorspellen uit de stelling zelf. De rest is per stelling anders: een slag die net verderop ligt, een zet die
toch niet kan. Dat kan een evaluatie niet leren, en het hoort bij het zoeken.

Er zit een voorwaarde aan. Een ondiep label is zo goed als het netwerk dat het geeft. Begin je met een engine die alleen hout telt en leer je
steeds opnieuw van zijn eigen labels op 4 ply, dan stond hij na een, twee en drie rondes op -734, -643 en -538. De kennis zit in het netwerk dat
labelt, niet in de diepte.

### Leren waar de partij heen gaat (28 dec)

Een label van 4 ply ziet niet waar een stelling naartoe gaat. Een schijf die over twintig zetten verloren gaat, een vleugel die vast komt te
staan: dat ligt voorbij elke horizon. De uitslag weet het wel, maar is te grof. Het midden bleek veel beter: neem de partij die vanuit de
stelling gespeeld werd, en gebruik **de waarde van 16 en 32 halve zetten later, samen met de uitslag**, gemiddeld als winstkans.

| Netwerk, tegen dat van dezelfde ochtend | Uitslag |
|---|---|
| Alleen de regels zonder dam bijgeleerd op het nieuwe label | +14,6 ± 2,9 en +15,2 ± 4,4 |
| Het hele netwerk | **+22,7 ± 3,9**, +22,3 ± 3,8 en +22,5 ± 4,9 |
| Idem, vanuit andere openingen dan in de leerset | +18,4 ± 3,8 |

(Zelfspel, 100.000 knopen, licht scheve openingen, ongeveer 4000 partijen per match.) Tegen een ander programma van gelijke sterkte ging het van
-14 ± 5 naar -4 ± 4. In november probeerden we zoiets ook al, met de waarde van een enkel later moment en de eerste evaluatie; toen verloor het
(-27 ± 5). Nu middelen we over meer momenten, in winstkans, en kan het netwerk veel meer onthouden.

**Rare stellingen horen erbij.** Leer je alleen van stellingen uit partijen, dan voorspelt het netwerk partijen beter dan ooit, en speelt het 70
Elo slechter. De zoekboom zit namelijk vol stellingen die geen verstandige speler op het bord krijgt, en daarvan had het netwerk geen idee meer.
Een stelling mag zo raar zijn als hij wil, als de waardering maar klopt. Daarom begint nu de helft van de zelfspelpartijen in een stelling uit een
zoekboom, en krijgen die stellingen zo hetzelfde soort label.

**Ondiep spelen is beter dan diep spelen.** Het label is ruizig, want elke partij had ook anders kunnen lopen. Dan telt vooral het aantal
partijen. In dezelfde rekentijd leerde een netwerk van partijen op 4 ply beter dan van partijen op 8 ply: **+8,0 ± 3,8**. De drie computers samen
spelen zo ongeveer een miljoen bruikbare stellingen per minuut.

**Veel verschillende openingen.** Na tien willekeurige zetten lijkt elke partij anders, maar dat valt tegen: als je alleen licht scheve stellingen
toelaat, blijven er ongeveer 1600 echt verschillende openingen over. Na 18 willekeurige zetten zijn het er miljoenen. De partijen beginnen nu met
14 tot 22 willekeurige zetten.

**Generaties.** Met het nieuwe netwerk nieuwe partijen spelen, daarvan leren, en opnieuw. Elke cyclus duurde tien tot dertig minuten. Na negen
generaties was het netwerk nog eens **+18 ± 4** sterker, na twaalf +20 ± 4; daar vlakt het af. Waarschijnlijk zit het netwerk in deze vorm nu aan zijn
grens.

### Wat er van de houttabel overbleef

De houttabel bestond omdat labels een voorsprong met dammen overschatten. Een label dat zegt waar de partij heen gaat, weet dat zo'n voorsprong
vaak remise wordt. De tabel werd dus stap voor stap overbodig: zonder de correctie op de uitslag +1,4 en -0,6 ± 3,4, en zonder de factor die bij
gelijk materiaal alles met 0,66 tot 0,78 vermenigvuldigde -0,1 ± 2,4 (het netwerk telkens opnieuw geleerd). Alleen de waarde van schijven staat er
nog in.

### Wat niet werkte

| Idee | Uitslag | Meting |
|----------|----|------|
| De helft van het doel op de uitslag | +95 / +96 tegen +98 / +100 | tegen Scan, 60.000 knopen |
| Een positioneel label (zoekwaarde min de verandering in materiaal) | -68 / -69 tegen +59 / +61 | tegen Scan, 60.000 knopen |
| Extra stellingen rond de wendingen in partijen | +116 / +118 tegen +117 / +117 | tegen Scan, 60.000 knopen |
| Stellingen uit partijen tegen Kingsrow erbij | gelijk | tegen Scan en Kingsrow, 500 ms |
| De rustige broers van elke stelling erbij | +39 / +41 tegen +64 / +68 | tegen Scan, 60.000 knopen |
| Aparte tabellen per fase in de laag, zonder gemeenschappelijk deel (november) | +70 tot +78 tegen +78 / +81 | tegen Scan, 60.000 knopen |
| Labels van meerdere rondes middelen | binnen de ruis | tegen Scan, 60.000 knopen |
| Stellingen in evenwicht zwaarder laten tellen | +55 (licht) en +41 (sterk) tegen +53 | tegen Scan, 200.000 knopen |
| Partijen vanuit scheve openingen erbij | +86 / +90 / +88 tegen +96 / +90 / +88 | tegen Scan, 200.000 knopen |
| Een eigen tussenlaag voor stellingen zonder dam, met een dam aan een kant en met dammen aan beide kanten | +89 / +88 / +89 tegen +96 / +90 / +88 | tegen Scan, 200.000 knopen |
| Een eigen laag zodra er in de partij een dam op het bord staat | +89 / +92 / +89 tegen +91 / +89 / +89 | tegen Scan, 200.000 knopen |

De uitslag als enige leerdoel is twee keer geprobeerd, bij de blokken en bij de laag, en beide keren verloor het. Naast de waarden van later in
de partij voegt hij ook nu weinig toe.

**Overeenkomst met andere programma's voorspelt geen sterkte.** Lieten we stellingen in evenwicht zwaarder tellen, dan kwam het oordeel van
de laag veel dichter bij dat van drie andere sterke programma's: de samenhang in volgorde ging van 0,70 naar 0,75 (lichte weging) en 0,81
(sterke). In partijen was de lichte weging gelijk en de sterke 12 Elo slechter. Met de fout bij het leren is het net zo: grotere tabellen
verlagen hem, omdat ze meer uit het hoofd leren, zonder dat ze sterker spelen. We gebruiken zulke maten om fouten te vinden. Welke vorm
beter is, zeggen alleen partijen.

Een maat die wel bruikbaar bleek: hoe goed voorspelt de evaluatie, zonder te zoeken, waar een partij heen gaat? Over twintig netwerken liep dat mee
met de sterkte. Maar ook die maat is te bedriegen (het netwerk dat 70 Elo verloor, scoorde er het hoogst op), dus kijken we altijd ook naar de fout op
stellingen uit de zoekboom.

## 7. De eindspeldatabase

### Wat erin staat

Voor elke stelling met hooguit 6 stukken weet de database of het winst, remise of verlies is (voor wie aan zet is). Er is een tabel per
verdeling van het materiaal, bijvoorbeeld een witte schijf en twee witte dammen tegen een zwarte dam. Een stelling krijgt een nummer uit de
plaatsen van de stukken (witte schijven op 6-50, zwarte op 1-45, dammen op 1-50), en in de tabel staan per nummer **2 bits**: winst,
remise, verlies of ongeldig. Zwart aan zet wordt gespiegeld naar wit aan zet.

Tot en met 6 stukken zijn het 58,6 miljard plaatsen, 14,6 GB aan 2-bitswaarden. Ingepakt is het 155 tabellen en ongeveer 1 GB (een losse
download). Tot en met 5 stukken is het 35 MB; dat zit in elk pakket en in de app.

### Speeltabellen: zonder slagstellingen

Een stelling waarin de kant aan zet moet slaan, vraagt de engine nooit op: hij slaat eerst. In bijna de helft van de plaatsen moet er
geslagen worden (tot en met 5 stukken is maar 48% rustig). Die plaatsen blijven in de nummering, zodat opzoeken een rekensom blijft, maar ze
krijgen de waarde van de stelling ervoor. Dat geeft lange reeksen van dezelfde waarde, en die pakken bijna voor niets in. Alternatieven die
we maten: de slagstellingen ook uit de nummering halen (52 MB tot en met 5 stukken, en elke opzoeking 2,1 µs door het natellen) en ook de
stellingen weglaten waarin de ander kan slaan (39% kleiner, maar die stellingen moet de zoektocht dan zelf uitrekenen). We bleven bij de
eenvoudige vorm.

### Inpakken en opzoeken

Elke tabel is opgedeeld in blokken van 4 kB (16.384 stellingen), elk apart ingepakt met zstd op niveau 19. Een hoger niveau maakt kleiner
en het uitpakken niet trager. Het bestand wordt alleen gelezen (gemapt), dus processen delen één kopie in het geheugen. Elke thread heeft
een eigen cache van uitgepakte blokken, zonder sloten. Een opzoeking in een blok dat al uitgepakt is kost 0,04 µs, de eerste keer in een
blok 3,4 µs. Een grotere cache (16.384 in plaats van 256 blokken) maakte eindspelen met een dam ruim 30% sneller: 11,6 naar 7,9 seconden op
een testset, met precies dezelfde knopen.

De zoektocht vraagt de database op in elke knoop met weinig genoeg stukken, voor de transpositietabel. Een remise is meteen 0. Een winst
wordt een heel grote waarde plus de gewone evaluatie, zodat de engine ook in een gewonnen stelling vooruitgang zoekt.

**Als er sinds de wortel alleen damzetten zonder slag zijn gedaan**, stopt een winst of verlies volgens de database het zoeken niet. De
engine rekent dan zelf verder, met herhaling en de remiseregels, want die kent de database niet. Alleen de uitslag ligt vast: een winst
blijft boven 0, een verlies blijft eronder. Zou hij meteen stoppen, dan was in een gewonnen dameindspel elke winnende zet even goed, en
verspeelde hij de winst door herhaling of de 25-zettenregel.

**Een fout die er bijna twee maanden in zat.** Van 30 oktober tot 26 december vroeg de engine de database in die knopen helemaal niet. Hij
zag dan ook niet dat een damzet een remise weggaf. Een voorbeeld uit een partij tegen Scan: wit heeft een dam op 45, zwart heeft dammen op 6
en 19 en een schijf op 35, en wit is aan zet. Volgens de database houden 45-34, 45-29, 45-18 en 45-12 remise, en verliezen 45-7, 45-1 en
45-50. De engine gaf alle zetten ongeveer -2,5 schijf en speelde 45-7. Nu ziet hij na 7.500 knopen dat 45-29 remise is.

| Tegen Scan, 200.000 knopen per zet, 8064 partijen | Winst | Verlies | Verloren vanuit een databaseremise | Elo |
|------------------------------|-----|-----|----------|------|
| Beide met database t/m 5 stukken, voor de reparatie | 2174 | 69 | 32 | +93 ± 4 |
| Idem, erna | 2167 | **37** | **0** | +94 ± 4 |
| Alleen AnaDam met database, voor de reparatie | 2405 | 53 | 20 | +104 ± 4 |
| Idem, erna | 2449 | **30** | **0** | +108 ± 4 |

In Elo valt het binnen de marge. Het gaat om de verliezen: die halveren, en het aantal winstpartijen blijft op peil. Een remise in deze
knopen als een achtste van de evaluatie laten tellen in plaats van 0 hielp niet (+94 en +104).

**Als de partij na een regelremise doorgaat (29 dec).** Een dam alleen tegen drie stukken is remise na 16 zetten van elke kant, tegen minder
stukken na 5 zetten, en sinds 2024 (FMJD-reglement, bijlage 1, artikel 6.3) ook tegen drie stukken na 5 zetten als die dam op de lange lijn
staat. Niet elk programma past die regels toe. Voor onze zoektocht was de partij bij zo'n grens voorbij: daar was elke zet remise, ook een
zet die de dam weggaf. Speelde de ander door, dan verloor AnaDam zo een remise-eindspel. We vonden de fout doordat we bij een ander
programma iets soortgelijks zagen. Nu geldt een regel niet meer zodra de partij er voorbij is, wordt een
stelling waarin geslagen moet worden altijd doorgerekend, en telt bij een regelremise mee wat de database ervan vindt. In 15.822 stellingen
rond en na zo'n grens gaf de engine eerst 1633 keer de uitslag weg, nu geen enkele keer.

### Bouwen en controleren

De tabellen zijn retrograde gebouwd, van klein naar groot. Geen zet is verlies. Een zet naar een verlies van de ander is winst. Leiden alle
zetten naar een winst van de ander, dan is het verlies. Dat herhaalt zich tot er niets meer verandert; de rest is remise. Tot en met 5
stukken kostte dat 310 seconden op 16 threads. De tabellen met 6 stukken bouwde een laptop in een paar uur, met hooguit 3,8 GB geheugen:
alleen de tabel in de maak en de tabellen waar hij naartoe kan staan in het geheugen.

Gecontroleerd met een losse oplosser voor alleen dammen (tot en met 3 tegen 1, dezelfde aantallen) en een aparte controle die voor elke
stelling de waarde naast die van de zetten erna legt: 0 fouten in 1,57 miljard stellingen met 5 stukken en 0 in 46,2 miljard met 6.

### In hoeveel zetten

De database weet alleen winst, remise of verlies. Voor "wit wint in 4 zetten" en het pad dat de GUI laat zien, zijn er aparte
**afstandsbestanden**. Per gewonnen of verloren rustige stelling staat er één byte: de afstand tot het einde gedeeld door N (N = 12 ply),
naar beneden afgerond. De precieze afstand volgt uit een korte zoektocht van hooguit N ply tussen de labels: de winnaar bekijkt alleen
zetten die volgens de database winnen, de verliezer alle zetten. Tot en met 5 stukken is dat 41,6 MB; een opzoeking duurt gemiddeld 4,7 ms,
99% binnen 0,09 seconde. Op 42.000 teststellingen gaf het 0 verschillen met de echte afstand. Voor 6 stukken zijn er afstandsbestanden van
1,5 GB, een losse download. Een tabel met de beste zet per stelling (200-400 MB) en een volle afstand per stelling (170 MB) vielen af.

De zoektocht gebruikt de afstanden niet, alleen de GUI.

### Wat het oplevert

In zelfspel op 20 ms per zet (2016 partijen, 30 okt): de database tot en met 5 stukken tegen zonder **+14 ± 11**; tot en met 6 stukken tegen
tot en met 5 **+21 ± 11**, maar pas nadat de zoektocht herhaling en de remiseregels zelf bijhield (zonder dat eerst -18 ± 10: de engine won
een databasestelling en speelde hem daarna remise). Tot half december zijn de matches tegen Scan **zonder** database aan beide kanten, sinds
17 dec met de stellingen tot en met 5 stukken aan beide kanten. Voor Scan scheelt dat ongeveer 12 Elo (AnaDam +126 / +124 zonder zijn
database, +114 / +113 met).

## 8. Waar het staat

### Tegen Scan, in de tijd

Steeds Scan zonder boek en zonder database, 1 thread, met zijn eigen tijdbeheer (zie "Hoe we meten"); AnaDam ook op 1 thread, zonder
database, tenzij anders vermeld. Openingen van vier willekeurige zetten, partijparen.

| Datum | Wat er veranderde | Tijd per zet | Partijen | Tegen Scan |
|------|----------|-----|----|-------|
| 31 okt | eerste blokken | 100 ms | | **-333 ± 18** (13,5 tegen 24,0 ply) |
| 7 nov | historie, Scans LMR, blokken per kant aan zet | 100 ms | 2016 | -164 ± 12 (18,1 tegen 22,2 ply) |
| 13 nov | houttabel | 100 ms | 4032 | -66 ± 7 |
| 14 nov | tabelregels, ProbCut, enkele zet | 100 ms | 4032 | -16 ± 6 |
| 14 nov | idem | 500 ms | 2040 | -8 ± 9 |
| 19 nov | opgeschoonde eval, nieuwe meetopzet | 500 ms | 2040 | -4 (spreiding ± 4) |
| 21 nov | de laag (9 blokken x 160) | 500 ms | 2040 | **+17 / +17** |
| 28 nov | breedte 256, weging, mix | 500 ms | 2040 | +34 |
| 5 dec | 16 blokken x 128 met tussenlaag | 500 ms | 2040 | **+40** |
| 6 dec | met de keten (combinaties) | 500 ms | 2040 | **+41** |
| 13 dec | klok, openingen in evenwicht, verlenging in onduidelijke stellingen | 30 s + 0,5 s | 2040 | **+17** (spreiding ± 3) |
| 29 dec | netwerk per soort stelling, zoeken naar de evaluatie, leren waar de partij heen gaat; openingen in evenwicht, beide met een database t/m 5 stukken | 100 ms | 2040 | **+115 ± 8** (655 winst, 2 verlies) |

De ± in deze tabel komt uit de notities en is ongeveer twee keer te ruim (zie "Hoe we meten"); bij 500 ms en 2040 partijen is de echte
spreiding ongeveer ± 4 tot 5. En AnaDam had in deze matches 1,4 tot 1,5 keer zoveel rekentijd als Scan gebruikte; met volle tijd is Scan
ongeveer 4 Elo sterker. Met openingen die in evenwicht zijn (in plaats van willekeurig) was het op 6 dec **+31 ± 5**: 185 winst, 1824 remise,
7 verlies (2016 partijen, 500 ms, Mac).

Op vaste knopen (60.000 per zet, Scan 1,3 keer zoveel, 16.128 partijen) liep het van -23 (19 nov) via +50 (20 nov) naar **+117 / +122**
(5 dec).

### Tegen andere programma's

| Datum | Tegenstander | Opzet | Partijen | Uitslag (AnaDam) | Gespeeld door |
|------|------------|-------|-----|---------|------|
| 29 dec | Kingsrow 1.63, openingen in evenwicht; AnaDam met database t/m 5 stukken, Kingsrow zonder; de vorige versie: +98 ± 7 | 100 ms per zet | 2016 | **+133 ± 8** Elo (737 winst, 1 verlies) | Jimmy Venema |
| 25 dec | Kingsrow 1.63, openingen in evenwicht; AnaDam met database t/m 5 stukken, Kingsrow zonder; de versie van 13 dec: +41 ± 5 | 500 ms per zet | 2040 | **+43 ± 5** Elo | Jimmy Venema |
| 8 dec | Kingsrow 1.63, zonder boek en database, 1 thread | 500 ms per zet | 2016 | **+41 ± 9** Elo | Jimmy Venema |
| 5 dec | Kingsrow 1.63, zonder boek en database, 1 thread | 500 ms per zet | 2016 | +37 ± 9 Elo | Jimmy Venema |
| 3 dec | GWD 8.1299, beide met een database tot en met 6 stukken | 500 ms per zet | 2016 | **+46 ± 9** Elo | Jimmy Venema |
| 3 dec | GWD 8.1299 | 100 ms per zet | 2040 | +101 ± 10 Elo | Jimmy Venema |
| 30 nov | Ares, AnaDam van 30 nov | 30 s + 0,5 s per zet | 660 | 1 winst, 649 remise, 10 verlies | Joost Buijs |
| 2 dec | Ares, AnaDam van 1 dec (database tot en met 6) | 30 s + 0,5 s per zet | 660 | 1 winst, 658 remise, 1 verlies | Joost Buijs |
| 2 dec | Kingsrow (instelling niet vermeld) | 30 s + 0,5 s per zet | 660 | 13 winst, 644 remise, 3 verlies | Joost Buijs |
| 8 dec | Ares, AnaDam van 6 dec | 30 s + 0,5 s per zet | 660 | 5 winst, 651 remise, 4 verlies | Joost Buijs |
| 1 dec | Damage 18.1, AnaDam van 30 nov zonder database | 80 zetten in 1 minuut | 158 | 5 winst, 152 remise, 1 verlies | Bert Tuyt |
| 2 dec | Damage 18.1, AnaDam van 1 dec met database tot en met 6 | 80 zetten in 1 minuut | 158 | 6 winst, 152 remise, 0 verlies | Bert Tuyt |
| 7 dec | Damage 18.1 met een nieuw netwerk | | 158 | 3 winst, 154 remise, 1 verlies | Bert Tuyt |
| 1 dec | Moby Dam, de engine zonder bord via DXP | 80 zetten in 1 minuut | 660 | 66 winst, 456 remise, 3 verlies (135 zonder uitslag) | Harm Jetten |

De matches op het forum speelden de tegenstanders met hun eigen instellingen en op hun eigen computers; ze zijn kort en geven daarom een
ruwe indruk. Wat opvalt: tegen Ares en Damage eindigt bijna alles in remise. Van de 10 verliezen tegen Ares op 30 nov kwamen er 3 tot 4 door
de oude combinatiezoeker (hoofdstuk 2). Met de versie van 1 dec en de database tot en met 6 stukken was het 1-1.

### Tegen onze eigen vorige uitgave

De uitgave van 29 december tegen die van 26 december, openingen in evenwicht, 1 thread, de pakketten zoals ze te downloaden zijn. De ± komt
uit de spreiding tussen de partijparen.

| Denktijd | Partijen | Winst | Remise | Verlies | Elo |
|------|-----|-----|-----|-----|------|
| 100 ms per zet | 2040 | 126 | 1910 | 4 | **+21 ± 4** |
| 5 s per partij + 0,1 s per zet | 2040 | 92 | 1947 | 1 | **+16 ± 3** |
| 500 ms per zet | 1020 | 22 | 997 | 1 | **+7 ± 3** |

Hoe meer denktijd, hoe meer partijen remise worden. Het verschil in Elo wordt daardoor kleiner, maar de verhouding tussen winst en verlies
niet.

### Wat er nog ligt

- **Sterkere partijen om van te leren.** Het netwerk leert van partijen met heel weinig denktijd. Een proef met 800 stellingen (29 dec), elk
  ongeveer 24 keer uitgespeeld, liet zien dat wie er in zulke partijen beter voorstaat dat op matchsterkte vaak niet doet: de samenhang met
  partijen op 100.000 knopen per zet is 0,19. Met 20.000 knopen per zet is die 0,76. Leren van sterker gespeelde partijen is dus de volgende
  stap.
- **De vorm van het netwerk.** Breder, of blokken van 4x5. Dat kost rekentijd, en die moet eerst ergens anders vandaan komen.
- **Rekentijd.** Op een Mac of telefoon gaat ongeveer de helft van de tijd naar het netwerk, op een pc een derde. Elke evaluatie die niet nodig is of
  goedkoper kan, is daar het meest waard.
- **Het openingsboek** is gemaakt met de engine van half december en moet een keer worden nagerekend met die van nu.
- **Sterkte en tijd.** Tussen sterke programma's eindigt bijna elke partij in remise. Verschillen meten kost daardoor steeds meer partijen; licht scheve
  openingen helpen, maar lossen het niet op.
