# 2. Iteratsioon

## Android rakendus:

**Implementeeritud:**
* Teadete saatmine ning uuringu küsimustele vastamine ("ok", "postpone" ja "refuse")
* Piiksuvaba perioodi seadistamine
* Alarmi tüübi ja heli muutmine
* lokaalne andmebaas (telefoni mällu salvestamine)
* Rakenduse pidev töötamine (ka peale seadme taaskäivitamist)

**Known bugs**
* Võimalik luua kattuvate aegadega piiksuvabasid perioode
* Võimalik seadistada selline piiksuvaba periood, et küsimusi ei saagi saata
* Küsimustiku postpone ei pruugi korralikult töötada, telefoni peal ei töötanud, emulaatoris töötas - peame täpsustavalt uurima milles probleem.
* Küsimustikule vastamine salvestab vastused korralikult, kuid rakendus ise crashib peale seda, kaotades kõik järgmised "piiksud" ehk notificationeid rohkem ei saadeta.


## Back-end:

**Implementeeritud:**
* Uuringute list
* Uuringu detailide vaatamine
* Uuringu loomine
* Login süsteem

**Known bugs**
* Võimalik luua uuring, mille algus- ja või lõppkuupäev on varasem uuringu loomise kuupäevast [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/71)
* Uuringu detailses vaates näidatakse kestvust kasutaja jaoks valedes ühikutes [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/72)