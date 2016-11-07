## Rollid projektis
* Kalle Ever - Projektijuht, back-end arendus
* Kaspar Kliimask - Web back-end arendus, andmebaasi disain&implementeerimine
* Madis Kariler - Androidi arendus, verifitseerimine, disain
* Joosep Tenn - Android arendus, wiki korrashoid, disain, testimine 

## Suhtlusvahendid
* Meeskonnasisene suhtlus - Discord, Facebook, arutelud koolis, kohtumised vähemalt 2 korda nädalas
* Kliendiga suhtlus - e-mail, telefonikõne, kohtumised kord nädalas. Kiired küsimused e-mailiga, mille pealkiri algab sõnaga "Kiire"
* Mentoriga suhtlus - kohtumised kord nädalas, e-mail

## Töö protsess
**Kuidas klient aru saab, mida ja kuidas me täpselt ehitame?**
* Enne iteratsiooni lõppu tutvustame kliendile iteratsiooni jooksul tehtud tööd (näitame olemasolevaid vaateid või nende mockup’e, tutvustame funktsionaalsust)

**Kuidas me veendume, et klient on meie lahenduse ettepanekuga nõus?**
* Räägime kliendiga ning veendume, et ta on lahendusega nõus. Vajadusel arutleme lahenduse aspektide üle ning kuulame kliendi arvamust ja/või ettepanekuid.

**Kuidas me tiimisiseselt lahendusi ehitame (kes jagab ülesandeid, kes implementeerib jne)?**
* Projektijuht, kes tegeleb põhiliselt back-endiga jaotab põhiliselt selle haruga seonduvaid ülesanded. Androidi rakendusega seotud ülesandeid täpsustab ja jagab Androidi haru juht. Ülesannete jaotamine käib vastavalt defineeritud rollidele ning omavaheliste kokkulepete alusel. Meeskonna liige, kellele ülesanne on antud vastutab täielikult ülesande valmissaamise eest.

**Millal me otsustame, et mingi lahendus on väärt kliendile näitamist?**
* Funktsionaalsus on valmis kliendile demomiseks, kui selles puuduvad suuremad bug-id (väljaarvatud juhul kui “bug” on põhjustatud sellest, et mõni teine funktsionaalsus on veel implementeerimata)

**Kuidas me kliendilt tagasisidet saame?**
* Iganädalasel kohtumisel tutvustame kliendile selleks hetkeks tehtud tööd ning saame tagasisidet.

**Milline on meie definitsioon "valmis lahendusest"?**
* Kui funktsionaalsus töötab nii nagu oli ette nähtud ning puuduvad bug-id.


## Skoop

### Iteratsioon 1
1. Kliendiga on jõutud ühisele arusaamale selle osas, mis kursuse jooksul valmib
2. Valmis on osade vaadete mockup'id
3. Valmis on projektiplaan, esialgsed funktsionaalsed- ja mittefunktsionaalsed nõuded ning osad use case'id

### Iteratsioon 2

1. Android  
  1. Aktiivsete uuringute kuvamine     
    1. Uuringust lahkumine   
  2. Küsimustikud    
    1. Vabateksti ja valikvastustega tüübi küsimused    
    2. Kuvamine   
    3. Vastuste salvestamine telefoni mällu    
    4. Teadete ribas uuest küsimustikust teavitamine (ok / refuse / postpone)    
  3. Seaded     
    1. Alarmi seadistamine (heli ja/või vibratsioon)    
    2. "Piiksuvaba" perioodi seadistamine    
  4. Töötav kasutaliides kõikidele 2. iteratsioonis implementeeritud funktsionaalsustele.      
2. Back-end
  1. Sisselogimine
  2. Uuringute loomine
    1. Uuringu sätted
    2. Küsimuste lisamine
    3. Sündmuste lisamine
    4. Uuringu salvestamine
  3. Uuringute list
  4. Uuringute andmete vaatamine

### Iteratsioon 3

1. Suhtlus Androidi rakenduse ja Back-endi vahel
  1. Kasutaja uuringute listi päring (koos uuringute sisuga)
  2. Uuringu vastuste edastus serverisse
  3. Eventide andmete edastus serverisse
  4. Offline muudatuste syncimine (ainult vastuste ja eventi tulemuste osa)
2. Android
  1. Sisselogimine ja registreerimine otse Androidi rakendusest
  2. Seaded
    1. Keele valiku seade (keeltest implementeeritud ainult inglise keel)
  3. "Event"-ide käsitlemine
    1. "Event"-i valimine
    2. Ajakulu salvestamine
    3. "Event"-i teadete ribasse ilmumine
    4. "Event"-i peatamine
3. Back-end
  1. Uuringu muutmine/kustutamine
  2. Uuringute ligipääsu jagamine
  3. Uuringu tulemuste allalaadimine
  4. Piiratud ligipääsuga uuringutesse osalejate lisamine

### Iteratsioon 4

1. Valideerimine ja verifitseerimine
2. Android    
  1. Võimalikud "Nice-to-have" funktsionaalsused
    1. GPS koordinaatide salvestamine Eventide puhul
    2. "My Events" vaade.
    3. Erinevad keeled (võimalus neid lisada)
    4. "Info" nupp "My Studies" vaates, kus oleks näha uuringu tüüpi (public/private) ja uuringu "beepide" algus ja lõppaega.
    5. Nice-to-have küsimustetüüpide support
    6. Rohkem teavitushelinaid
  2. Uuringutega ühinemise funktsionaalsus ("Join Studies" vaade)
  3. Andmete "syncimise" lõpetamine (Uuringu enda andmete uuendamine rakenduses)
  4. Bugide parandused
3. Back-end
  1. "Nice-to-have" funktsionaalsused - küsimuste tüübid
  2. Uute administratiivkontode loomine
  3. Administratiivkonto parooli muutmine