# 2. Iteratsioon

## Android rakendus:

**Implementeeritud:**
* Teadete saatmine ning uuringu küsimustele vastamine ("ok", "postpone" ja "refuse")
* Piiksuvaba perioodi seadistamine
* Alarmi tüübi ja heli muutmine
* lokaalne andmebaas (telefoni mällu salvestamine)
* Rakenduse pidev töötamine (ka peale seadme taaskäivitamist)

**Known bugs**
* Võimalik luua kattuvate aegadega piiksuvabasid perioode [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/77)
* Võimalik seadistada selline piiksuvaba periood, et küsimusi ei saagi saata. [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/76)
* Küsimustiku postpone ei pruugi korralikult töötada, telefoni peal ei töötanud, emulaatoris töötas - peame täpsustavalt uurima milles probleem. [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/75)
* Jutumärgid kasutaja sisendis FreeText küsimuse puhul, võivad probleeme tekitada. [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/66)


## Back-end:

**Implementeeritud:**
* Uuringute list
* Uuringu detailide vaatamine
* Uuringu loomine
* Login süsteem

**Known bugs**
* Võimalik luua uuring, mille algus- ja või lõppkuupäev on varasem uuringu loomise kuupäevast [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/71)
* Uuringu detailses vaates näidatakse kestvust kasutaja jaoks valedes ühikutes [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/72)

***

# 3. Iteratsioon

## Android rakendus:

**Implementeeritud:**
* Rakenduse back-endiga ühendamine
* Andmete sync (syncitakse hetkel ainult uuringu küsimuste vastuseid ja sündmuste tulemusi)
* Helitugevuse muutmine
* Eventide käsitlemine (kõik peale My Events vaate)

**Known bugs**
* Uuringu andmeid peale seda, kui kasutaja on sisse loginud, enam ei uuendata [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/65)
* Helitegevuse muutmise aken ei pruugi osades telefonides ekraanile ära mahtuda [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/96)
* Kui kasutaja välja logib offlines, olles vahepeal offlines ka sündmusi jooksutanud või küsimustele vastanud, kustutatakse kasutaja syncimata tulemused ära [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/97)
* Mõnel seadmel võib heli mitte mängida, kui media volume maas [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/98)

## Back-end:

**Implementeeritud:**
* Uuringute muutmine
* Uuringute kustutamine
* Teisele administraatorile uuringule ligipääsu andmine
* Privaatsesse uuringusse osalejate lisamine
* Uuringu tulemuste CSV-failina alla laadimine
* Sündmuste tulemuste CSV-failina alla laadimine
* [Päringud](https://github.com/everKalle/ExperienceSamplingApplication/wiki/P%C3%A4ringud-back-endi)

**Known bugs**      
Osade eksisteerivate uuringute juures näeb minimaalne aeg piiksude vahel vigane välja:
![](http://i.imgur.com/qMJEBxz.png)
Siin ei ole tegelikult tegu veaga, kuna aeg on käsitsi muudetud oluliselt väiksemaks (testimise lihtsustamiseks) kui tegelikult uuringu loomisel võimalik.

***

# 4. Iteratsioon

## Android rakendus:

**Implementeeritud:**
* Lõpetatud ja parandatud uuringute andmete uuendamine serverist
* Implementeeritud My Events vaade
* Lisatud parem tagasinupu (backbutton) tugi rakendusele
* Implementeeritud parooli vahetamise funktsionaalsus
* Implementeeritud uuringuga liitumine otse rakendusest, koos filtreerimise ja sõneotsinguga
* Mitmeid bugfixe


**Known bugs**
* Kui taustal toimunud uuringu andmete uuendamise tõttu on uuringu mõned andmed muutunud ja kui kasutajal on samal ajal My Studies vaade lahti, siis seda vaadet automaatselt uue infoga ei uuendata (vaates sinise nupu kaudu uuringute uuendamisel aga kajastatakse uus info kohe vaates)

## Back-end:

**Implementeeritud:**
* Uuringute täieliku muutmise võimalus
* Uute administratiivkontode loomine
* Keelte tugi

**Known bugs**      
* Uuringutes osalejate arv ja administraatorite arv, kellega uuring on jagatud, ei uuenda aktiivselt. Vajalik lehe taaslaadimine.       
![](http://i.imgur.com/RORA1y4.png)