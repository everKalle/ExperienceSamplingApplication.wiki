# Mittefunktsionaalsed nõuded

## Androidi rakendus

1. Kasutajakonto loomine ei tohi võtta kauem kui 3 minutit
2. Esmakordsel kasutajal ei tohiks esimese uuringuga liitumine võtta rohkem kui 1 minut eeldustel, et ta teab, millistest uuringutest on huvitatud ning uuringud on saadaval
3. Mitte rohkem, kui üks kasutaja kümnest (olenemata sellest, kas on algaja või mitte) ei tohiks hätta jääda alarmide seadistamisega (helitugevus, alarmi tüüp)
4. Igast põhivaatest peab igasse teise põhivaatesse (aktiivsed uuringud, uuringutega liitumine, sündmused ja seaded) jõudma 2 puudutusega 
5. Peale sisse logimist peab iga sätte muutmiseni jõudma maksimaalselt 3 puudutusega
6. Sellest, et kasutaja jaoks huvi pakkuvaid uuringuid ei ole, peab kasutaja teada saama vähemalt 2 minuti jooksul peale uuringute otsimise alustamist [[Verifitseerimine](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Mittefunktsionaalsete-n%C3%B5uete-verifitseerimine#sellest-et-kasutaja-jaoks-huvi-pakkuvaid-uuringuid-ei-ole-peab-kasutaja-teada-saama-v%C3%A4hemalt-2-minuti-jooksul-peale-uuringute-otsimise-alustamist)]
7. Peale seda kui kasutaja vajutab nupule, nõustumaks küsimustikule vastama, peaks kasutaja ette vastav küsimustik ilmuma vähemalt 5 sekundiga.
8. Kasutajal ei tohi esimesel korral küsimustiku avamine võtta rohkem kui 20 sekundit, arvestades aega küsimustiku notification'i ilmumisest ja eeldades, et kasutajal on soov küsimustikule vastata ning kasutaja on tutvunud rakenduse help vaatega (või siis juba teab, et küsimustiku saab avada teadete alt). [[Verifitseerimine](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Mittefunktsionaalsete-n%C3%B5uete-verifitseerimine#kasutajal-ei-tohi-esimesel-korral-k%C3%BCsimustiku-avamine-v%C3%B5tta-rohkem-kui-20-sekundit-arvestades-aega-k%C3%BCsimustiku-notificationi-ilmumisest-ja-eeldades-et-kasutajal-on-soov-k%C3%BCsimustikule-vastata-ning-kasutaja-on-tutvunud-rakenduse-help-vaatega-v%C3%B5i-siis-juba-teab-et-k%C3%BCsimustiku-saab-avada-teadete-alt)]

## Back-end (Veebirakendus)

5. Rakendus peab suutma vastata vähemalt 100-le uuringute listi ja uuringute sisu päringule sekundis [[Verifitseerimine](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Mittefunktsionaalsete-n%C3%B5uete-verifitseerimine#uuringute-listi-ja--sisu-p%C3%A4ringutele-vastamine)]
6. Rakendus peab suutma vastu võtta vähemalt 100 uuringu vastust sekundis
7. Üksiku küsimuse (sõltumata küsimuse tüübist) seadistamine ei tohi võtta kauem kui 2 minutit
8. "Custom event"-i seadistamine ei tohi võtta kauem kui 1 minut.

# Projekti läbiviimiseks kasutatavad tehnoloogiad:

**Üldine:**
* VCS: Github

**Veebirakendus:**
* Raamistik: CodeIgniter + Bootstrap
* Andmebaas: MySQL

**Androidi rakendus:**
* Android Studio
* CI: GreenhouseCI