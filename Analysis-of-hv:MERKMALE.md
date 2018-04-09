[...]<br>
Bauform:                       HdO RIC mit P-Hörer &#xd;<br>
Bauart-Nr.:                    DHI 7117&#xd;<br>
Schutzklasse:                  IP 67 &#xd;<br>
Gerät baugleich mit:           - &#xd;<br>
Anzahl der Kanäle:             20-kanalig &#xd;<br>
Verstärkung:                   70 dB bei 1,6 kHz &#xd;<br>
OSPL 90:                       134 dB &#xd;<br>
Signalverarbeitung:            digital &#xd;<br>
Mikrofone:                     2 Richtmikrofone &#xd;<br>
Mikrofonsystem:                dual mit Richtcharakteristik &#xd;<br>
Ausgangsschalldruckbegrenzung: ja (MPO) &#xd;<br>
Einstellbare Parameter:        alle digital programmierbar &#xd;<br>
Verstärkungsregelung:          automatisch, manuell &#xd;<br>
AGC-Regelsysteme:              AGC I, Anzahl 20 &#xd;<br>
                               AGC O, Anzahl 20&#xd;<br>
Klangblenden:                  ja/Verstärkung in 20 Bändern individuell&#xd;<br>
                               einstellbar &#xd;<br>
Schaltung mehrerer &#xd;<br>
Programme möglich:             ja/6 &#xd;<br>
Hochfrequenzbereich &#xd;<br>
transponierende Software:      - &#xd;<br>
Störschall unterdrückende &#xd;<br>
Softwareauslegung:             ja &#xd;<br>
Rückkopplungsauslöschung:      ja &#xd;<br>
Batterietyp:                   ZL 312 &#xd;<br>
Telefonspule:                  ja &#xd;<br>
Audioeingang:                  ja &#xd;<br>
Fernbedienung optional:        ja &#xd;<br>
Wireless:                      ja &#xd;<br>
Sonstige Ausstattungen:        Rückkopplungsmanagement, Störge- &#xd;<br>
                               räuschreduktion, Sprachanhebung, &#xd;<br>
                               SoundSmoothing, eWindScreen, &#xd;<br>
                               DataLogging, e2e wireless 2.0, &#xd;<br>
                               TrueEar, SpeechFocus, Soundbril- &#xd;<br>
                               liance, AutoPhone, Situationser- &#xd;<br>
                               kennung, Tinnitus Noiser etc.&#xd;<br>
[...]<br>

# Battery (Batterietyp:)

There are 4 types of hearing aid batterys (10, 13, 312, 675) plus the accu variants. But in our Database we've got 69 (and NULL) different values:<br>
[...]<br>
Batterietyp:<br>
ID | Battery<br>
04 | ZL 675<br>
04 | 675<br>
00 | k.A.<br>
02 | ZL 13<br>
00 | -<br>
01 | ZL 10<br>
03 | ZL 312<br>
02 | 13<br>
02 | ZL 2<br>
03 | ZL 3<br>
00 | ?<br>
03 | 312<br>
00 | ZL 312/13<br>
02 | ZL 13/ZL 2<br>
00 | ZL -<br>
02 | 13 (PR48)<br>
03 | 312 (PR41)<br>
00 | herstellerspezifischer, vom Anwender<br>
01 | 10<br>
00 | ZL 10/ ZL 312<br>
00 | ZL 10/ZL 312<br>
00 | ZL<br>
00 | ZL 13/ZL 312 optional<br>
00 | ZL 13/312<br>
00 | ZL 13/ 675<br>
02 | ZL 30<br>
01 | 10A<br>
01 | 10 (PR70)<br>
03 | 312 (PR41) )<br>
03 | ZL 312 (PR41)<br>
03 | ZL 312(PR41)<br>
02 | Typ 13 (PR48)<br>
00 | ZL 13/ZL 312<br>
00 | 13/312<br>
00 | 312/10<br>
00 | ZL 312 oder ZL 13<br>
00 | ZL 312 oder ZL 10<br>
00 | ZL 10 oder ZL 312<br>
00 | ZL 13 oder ZL 312<br>
01 | A10<br>
00 | ZL 312/ZL 13<br>
00 | ZL 13/ ZL 312<br>
02 | 320<br>
04 | ZL 4<br>
00 | ZL 10/13<br>
03 | ZL 12<br>
00 | ZL 10/ZL 312 optional<br>
00 | ZL 10 oder ZL312<br>
01 | ZL 102<br>
01 | ZL 10A<br>
00 | ZL 10/312<br>
00 | ZL 312/10<br>
03 | ZL 313<br>
01 | ZL 10 A<br>
00 | ZL 13 und 312<br>
00 | ZL 312 und 13<br>
00 | ZL 312, 10<br>
03 | Typ 312 (PR41)<br>
01 | Typ 10 (PR70)<br>
00 | herstellerspezifischer,vom Versicherten<br>
00 | herstellerspezifischer, vom Versicherten<br>
00 | herstellerspezifischer, vom<br>
00 | nicht vom Versicherten wechselbarer<br>
00 | herstellerspezifischer,<br>
03 | ZL 310<br>
03 | 312 (LR 41)<br>
02 | 13 (LR 48)<br>
02 | 13 (PR 48)<br>
03 | 312 (PR 41)<br>
[...]

ZL means 'Zink Luft' (Zinc Air). This ist the normal battery used for hearing aids.<br>
There could be two batteries for one HMV, if the coustomemade device provides two faceplates.<br>
<br>
The best solution here is a translation table. For the<br>
13.20.12.5471;Snap P,;320 -> 312<br>
13.20.14.1029;SOUL Economy Mini Canal (Noiser),;ZL 310 -> ZL 312<br>
13.20.14.1111;SOUL Economy 3G Mini Canal (Noiser);ZL 310 -> ZL 312<br>
13.20.12.1197;CLEAR 440 C4-9;ZL 30 -> is wrong! Should be ZL 13<br>
13.20.12.5968;Nera CIC Power 85;ZL 102 -> ZL 10<br>
13.20.12.6247;Ria Kanal 75;ZL 313 -> ZL 312<br>
13.20.12.5736;Latitude 4 ITC Dir Power 117/55,;ZL12 -> ZL 312<br>
13.20.12.5851;Vega:S Bizz2-45,;ZL 12 -> ZL 312<br>
ZL 2 -> ZL 13?<br>
ZL 3 -> maybe ZL 312?<br>
ZL 4 -> ?<br>

# Vendor
The vendor is as different as the batterys above.<br>
<br>
ID | Vendor<br>
01 | AS AUDIO-SERVICE GmbH<br>
02 | audifon GmbH & Co. KG<br>
01 | Audio Service GmbH<br>
03 | auric Hörsysteme GmbH & Co. KG<br>
03 | auric Hörsyteme GmbH & Co.KG<br>
04 | Beltone A/S<br>
04 | Beltone Deutschland GmbH<br>
05 | Bernafon GmbH<br>
05 | Bernafon Hörgeräte AG<br>
05 | Bernafon Hörgeräte GmbH<br>
06 | BHM-Tech Produktionsgesellschaft mbH<br>
07 | Bruckhoff & Partner GmbH -<br>
07 | Bruckhoff hannover gmbh<br>
08 | Coselgi A/S<br>
08 | Coselgi S.p.A.<br>
09 | Ear Teknik Isitme ve Odiometri Cihazlari San. Tic, A.S.<br>
10 | ExSilent B.V . <br>
10 | ExSilent BV <br>
11 | GN Hearing GmbH Deutschland, Geschäftsbereich Interton<br>
12 | GN ReSound A/S<br>
13 | GN ReSound GmbH<br>
14 | Hansaton Akustik GmbH<br>
14 | IBA Hörtechnologie -<br>
11 | Interton A/S<br>
11 | INTERTON Hörgeräte GmbH<br>
12 | IntriCon Inc.<br>
13 | KIND Hörgeräte<br>
13 | KIND Hörgeräte GmbH & Co. KG<br>
14 | Koob Hörgeräte GmbH<br>
15 | Linke KG<br>
16 | MICROSON S.A.<br>
00 | nicht besetzt<br>
17 | Octicon A/S<br>
17 | Oticon A/S<br>
17 | Oticon GmbH<br>
18 | Phonak AG<br>
18 | Phonak GmbH<br>
19 | SEBOTEK Hearing Systems<br>
20 | SIEMENS Audiologische Technik GmbH<br>
20 | SIEMENS Audiologische Technik GmbH, Abt. H AU CRM MK DE P-MK<br>
21 | Signia GmbH<br>
21 | Sivantos GmbH<br>
22 | Sonetik AG<br>
23 | Sonic Innovations, Inc.<br>
24 | Sonova AG<br>
25 | Starkey Hearing Technologies, Inc.<br>
25 | Starkey Lab. Inc. World Headquaters<br>
25 | Starkey Laboratories (Germany) GmbH<br>
25 | Starkey Laboratories Inc. World Headquarters<br>
25 | Starkey Laboratories, Inc.  (Starkey Hearing Technologies)<br>
26 | Unitron Hearing<br>
26 | Unitron Hearing GmbH<br>
26 | Unitron Hearing Ltd.<br>
27 | Widex  A/S<br>
27 | Widex A/S<br>
27 | Widex micro-technic GmbH<br>
<br>
57 vendors could be 27, with simple transformation.<br>
