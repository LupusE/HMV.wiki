[...]
> Bauform:                       HdO RIC mit P-Hörer &#xd;
> Bauart-Nr.:                    DHI 7117&#xd;
> Schutzklasse:                  IP 67 &#xd;
> Gerät baugleich mit:           - &#xd;
> Anzahl der Kanäle:             20-kanalig &#xd;
> Verstärkung:                   70 dB bei 1,6 kHz &#xd;
> OSPL 90:                       134 dB &#xd;
> Signalverarbeitung:            digital &#xd;
> Mikrofone:                     2 Richtmikrofone &#xd;
> Mikrofonsystem:                dual mit Richtcharakteristik &#xd;
> Ausgangsschalldruckbegrenzung: ja (MPO) &#xd;
> Einstellbare Parameter:        alle digital programmierbar &#xd;
> Verstärkungsregelung:          automatisch, manuell &#xd;
> AGC-Regelsysteme:              AGC I, Anzahl 20 &#xd;
>                                AGC O, Anzahl 20&#xd;
> Klangblenden:                  ja/Verstärkung in 20 Bändern individuell&#xd;
>                                einstellbar &#xd;
> Schaltung mehrerer &#xd;
> Programme möglich:             ja/6 &#xd;
> Hochfrequenzbereich &#xd;
> transponierende Software:      - &#xd;
> Störschall unterdrückende &#xd;
> Softwareauslegung:             ja &#xd;
> Rückkopplungsauslöschung:      ja &#xd;
> Batterietyp:                   ZL 312 &#xd;
> Telefonspule:                  ja &#xd;
> Audioeingang:                  ja &#xd;
> Fernbedienung optional:        ja &#xd;
> Wireless:                      ja &#xd;
> Sonstige Ausstattungen:        Rückkopplungsmanagement, Störge- &#xd;
>                                räuschreduktion, Sprachanhebung, &#xd;
>                                SoundSmoothing, eWindScreen, &#xd;
>                                DataLogging, e2e wireless 2.0, &#xd;
>                                TrueEar, SpeechFocus, Soundbril- &#xd;
>                                liance, AutoPhone, Situationser- &#xd;
>                                kennung, Tinnitus Noiser etc.&#xd;
[...]

# Battery (Batterietyp:)

There are 4 types of hearing aid batterys (10, 13, 312, 675) plus the accu variants. But in our Database we've got 69 (and NULL) different values:
[...]
Batterietyp:
> ID | Battery
> 04 | ZL 675
> 04 | 675
> 00 | k.A.
> 02 | ZL 13
> 00 | -
> 01 | ZL 10
> 03 | ZL 312
> 02 | 13
> 02 | ZL 2
> 03 | ZL 3
> 00 | ?
> 03 | 312
> 00 | ZL 312/13
> 02 | ZL 13/ZL 2
> 00 | ZL -
> 02 | 13 (PR48)
> 03 | 312 (PR41)
> 00 | herstellerspezifischer, vom Anwender
> 01 | 10
> 00 | ZL 10/ ZL 312
> 00 | ZL 10/ZL 312
> 00 | ZL
> 00 | ZL 13/ZL 312 optional
> 00 | ZL 13/312
> 00 | ZL 13/ 675
> 02 | ZL 30
> 01 | 10A
> 01 | 10 (PR70)
> 03 | 312 (PR41) )
> 03 | ZL 312 (PR41)
> 03 | ZL 312(PR41)
> 02 | Typ 13 (PR48)
> 00 | ZL 13/ZL 312
> 00 | 13/312
> 00 | 312/10
> 00 | ZL 312 oder ZL 13
> 00 | ZL 312 oder ZL 10
> 00 | ZL 10 oder ZL 312
> 00 | ZL 13 oder ZL 312
> 01 | A10
> 00 | ZL 312/ZL 13
> 00 | ZL 13/ ZL 312
> 02 | 320  [13.20.12.5471;Snap P,;INTERTON Hörgeräte GmbH]
> 04 | ZL 4
> 00 | ZL 10/13
> 03 | ZL 12
> 00 | ZL 10/ZL 312 optional
> 00 | ZL 10 oder ZL312
> 01 | ZL 102
> 01 | ZL 10A
> 00 | ZL 10/312
> 00 | ZL 312/10
> 03 | ZL 313
> 01 | ZL 10 A
> 00 | ZL 13 und 312
> 00 | ZL 312 und 13
> 00 | ZL 312, 10
> 03 | Typ 312 (PR41)
> 01 | Typ 10 (PR70)
> 00 | herstellerspezifischer,vom Versicherten
> 00 | herstellerspezifischer, vom Versicherten
> 00 | herstellerspezifischer, vom
> 00 | nicht vom Versicherten wechselbarer
> 00 | herstellerspezifischer,
> 03 | ZL 310
> 03 | 312 (LR 41)
> 02 | 13 (LR 48)
> 02 | 13 (PR 48)
> 03 | 312 (PR 41)
[...]

ZL means 'Zink Luft' (Zinc Air). This ist the normal battery used for hearing aids.
There could be two batteries for one HMV, if the coustomemade device provides two faceplates.

The best solution here is a translation table. For the 
> 13.20.14.1029;SOUL Economy Mini Canal (Noiser),;ZL 310 -> ZL 312
> 13.20.14.1111;SOUL Economy 3G Mini Canal (Noiser);ZL 310 -> ZL 312
> 13.20.12.1197;CLEAR 440 C4-9;ZL 30 -> is wrong! Should be ZL 13
> 13.20.12.5968;Nera CIC Power 85;ZL 102 -> ZL 10
> 13.20.12.6247;Ria Kanal 75;ZL 313 -> ZL 312
> 13.20.12.5736;Latitude 4 ITC Dir Power 117/55,;ZL12 -> ZL 312
> 13.20.12.5851;Vega:S Bizz2-45,;ZL 12 -> ZL 312
> ZL 2 -> ZL 13?
> ZL 3 -> maybe ZL 312?
> ZL 4 -> ?

# Vendor
The vendor is as different as the batterys above.

> ID | Vendor
> 01 | AS AUDIO-SERVICE GmbH
> 02 | audifon GmbH & Co. KG
> 01 | Audio Service GmbH
> 03 | auric Hörsysteme GmbH & Co. KG
> 03 | auric Hörsyteme GmbH & Co.KG
> 04 | Beltone A/S
> 04 | Beltone Deutschland GmbH
> 05 | Bernafon GmbH
> 05 | Bernafon Hörgeräte AG
> 05 | Bernafon Hörgeräte GmbH
> 06 | BHM-Tech Produktionsgesellschaft mbH
> 07 | Bruckhoff & Partner GmbH -
> 07 | Bruckhoff hannover gmbh
> 08 | Coselgi A/S
> 08 | Coselgi S.p.A.
> 09 | Ear Teknik Isitme ve Odiometri Cihazlari San. Tic, A.S.
> 10 | ExSilent B.V . 
> 10 | ExSilent BV 
> 11 | GN Hearing GmbH Deutschland, Geschäftsbereich Interton
> 12 | GN ReSound A/S
> 13 | GN ReSound GmbH
> 14 | Hansaton Akustik GmbH
> 14 | IBA Hörtechnologie -
> 11 | Interton A/S
> 11 | INTERTON Hörgeräte GmbH
> 12 | IntriCon Inc.
> 13 | KIND Hörgeräte
> 13 | KIND Hörgeräte GmbH & Co. KG
> 14 | Koob Hörgeräte GmbH
> 15 | Linke KG
> 16 | MICROSON S.A.
> 00 | nicht besetzt
> 17 | Octicon A/S
> 17 | Oticon A/S
> 17 | Oticon GmbH
> 18 | Phonak AG
> 18 | Phonak GmbH
> 19 | SEBOTEK Hearing Systems
> 20 | SIEMENS Audiologische Technik GmbH
> 20 | SIEMENS Audiologische Technik GmbH, Abt. H AU CRM MK DE P-MK
> 21 | Signia GmbH
> 21 | Sivantos GmbH
> 22 | Sonetik AG
> 23 | Sonic Innovations, Inc.
> 24 | Sonova AG
> 25 | Starkey Hearing Technologies, Inc.
> 25 | Starkey Lab. Inc. World Headquaters
> 25 | Starkey Laboratories (Germany) GmbH
> 25 | Starkey Laboratories Inc. World Headquarters
> 25 | Starkey Laboratories, Inc.  (Starkey Hearing Technologies)
> 26 | Unitron Hearing
> 26 | Unitron Hearing GmbH
> 26 | Unitron Hearing Ltd.
> 27 | Widex  A/S
> 27 | Widex A/S
> 27 | Widex micro-technic GmbH

57 vendors could be 27, with simple transformation.

