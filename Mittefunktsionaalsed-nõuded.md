# Mittefunktsionaalsed nõuded

## Androidi rakendus

1. Rakendus peaks töötama vähemalt 97%-l android telefonidest
2. Kasutajakonto loomine ei tohi võtta kauem kui 3 minutit
3. Esmakordsel kasutajal ei tohiks esimese uuringuga liitumine võtta rohkem kui 1 minut eeldustel, et ta teab, millistest uuringutest on huvitatud ning uuringud on saadaval
4. Mitte rohkem, kui üks kasutaja kümnest (olenemata sellest, kas on algaja või mitte) ei tohiks hätta jääda alarmide seadistamisega (helitugevus, alarmi tüüp)
5. Igast põhivaatest peab igasse teise põhivaatesse jõudma 2 puudutusega 
6. Peale sisse logimist peab iga sätte muutmiseni jõudma maksimaalselt 3 puudutusega
7. Küsimustele vastamine (protsess mitte vastuse mõtlemine) ei tohi valmistada raskuski vähemalt 90%-le kasutajatest
8. Sellest, et kasutaja jaoks huvi pakkuvaid uuringuid ei ole, peab kasutaja teada saama vähemalt 2 minuti jooksul peale uuringute otsimise alustamist

## Back-end (Veebirakendus)

5. Rakendus peab suutma vastata vähemalt 100-le uuringute listi ja uuringute sisu päringule sekundis
6. Rakendus peab suutma vastu võtta vähemalt 100 uuringu vastust sekundis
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