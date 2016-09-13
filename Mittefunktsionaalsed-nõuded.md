# Mittefunktsionaalsed nõuded

## Androidi rakendus

1. Rakendus töötab vähemalt 97%-l android telefonidest
2. Rakenduse esmane seadistamine (tööle saamine) peale installeerimist ei tohiks kellelgi võtta rohkem kui 2 minutit
3. Esmakordsel kasutajal ei tohiks esimese uuringuga liitumine võtta rohkem kui 1 minut eeldusel, et ta teab, millistest uuringutest on huvitatud.
4. Mitte rohkem, kui üks kasutaja kümnest (olenemata sellest, kas on algaja või mitte) ei tohiks hätta jääda alarmide seadistamisega (helitugevus, alarmi tüüp)

## Back-end (Veebirakendus)

5. Rakendus peab suutma vastata vähemalt 100-le uuringute listi ja uuringute sisu päringule minutis
6. Rakendus peab suutma vastu võtta vähemalt 100 uuringu vastust minutis
7. Üksiku küsimuse seadistamine ei tohi võtta kauem kui 2 minutit
8. "Custom event"-i seadistamine ei tohi võtta kauem kui 1 minut.

# Projekti läbiviimiseks kasutatavad tehnoloogiad:

**Üldine:**
* VCS: Github

**Veebirakendus:**
* Raamistik: CodeIgniter + Bootstrap
* Testserver, CI: Amazon EC2
* Andmebaas: MySQL

**Androidi rakendus:**
* _//TODO: lisada raamistikud jms asjad_
* CI: GreenhouseCI