### Android

## Üldinfo
Kokku sooritati 2 testi 5 isiku peal. Testisime ainult usability nõudeid. 

3 inimest olid vanuses 30-50 ja ülejäänud 2 olid vanuses 18-30. Kõik testitavad olid nutitelefonide kasutajad, mis on niikuinii antud rakenduse kasutamisel eelduseks.

Esmalt avasime testitavate jaoks rakenduses help vaate ning lasime neil selle läbi lugeda, et nad oleksid rakenduse olemusega testidega alustades kursis. 
Seejärel seletasime neile, mida nad tegema peavad. Me ei maininud ajalimiidi olemasolu ega seda, et tuleks võimalikult kiiresti tegutseda. Ajamõõtmiseks kasutasime telefonide stoppereid.

# Sellest, et kasutaja jaoks huvi pakkuvaid uuringuid ei ole, peab kasutaja teada saama vähemalt 2 minuti jooksul peale uuringute otsimise alustamist

## Kirjeldus
Palusime testitavatel otsida üles uuring nimega „Jakobi uuring“, mis oli ka tegelikult olemas.
## Algne seisund
Testitavatel oli rakendus lahti ning sisse logida polnud enam tarvis (My Studies vaates). Testkontol polnud ühtegi aktiivset uuringut. 
## Edukas stsenaarium 
Testitav avab navigatsiooni menüü ning valib sealt Join Studies. Avanevas vaates tuleb sisestada tekstikasti kas terve uuringu nimi või osa sellest, ühtegi  vaikevalikut vaates muuta vaja ei ole.
Seejärel ilmuvad uuringu tulemused, kus peab ka sees olema Jakobi uuring.
## Tulemused 
| Testitav      | Aeg           |
| ------------- |:-------------:|
|      1        |    37 sek     |
|      2        |    40 sek     |
|      3        | 1 min 11 sek  | 
|      4        | 1 min 18 sek  |
|      5        |    53 sek     |

## Ilmenenud probleemid 
Kahel testitaval võttis küllatki kaua aega navigatsiooni menüü leidmine (20-30 sek), teised leidsid selle väga kiiresti (3-5 sek). 
1 testitav kasutas nutitelefoni back nuppu liiga palju, mistõttu sulges testi käigus 2 korda rakenduse. 
Kõige rohkem aega võttis otsimise vaatega tutvumine, kus on küllaltki palju valikuid ja filtreid. Üldiselt erilisi probleeme ei tekkinud ning testitavad lõpetasid kõvasti kiiremini.

# Kasutajal ei tohi esimesel korral küsimustiku avamine võtta rohkem kui 20 sekundit, arvestades aega küsimustiku notification'i ilmumisest ja eeldades, et kasutajal on soov küsimustikule vastata ning kasutaja on tutvunud rakenduse help vaatega (või siis juba teab, et küsimustiku saab avada teadete alt).

## Kirjeldus 
Palusime testitavatel piiksu kuulmise järel lahti võtta uuringu küsimustik. 
## Algne seisund 
Rakendus oli juba testkontoga sees ning sellel kontol oli üks aktiivne uuring nimega „1mintime“. Testimise ajal oli rakendus taustal.
## Edukas stsenaarium
Testitav avab piiksu kuuldes teadeteriba ning valib vastava uuringu teates Ok.  Seejärel avaneb küsimustik.
## Tulemused
| Testitav      | Aeg           |
| ------------- |:-------------:|
|      1        |    27 sek     |
|      2        |    12 sek     |
|      3        |    12 sek     | 
|      4        |     7 sek     |
|      5        |     9 sek     |
## Ilmenud probleemid 
Ühele testitavale valmistas raskusi teadete riba avamine - proovis puudutusega avada, kuid tuli alla tõmmata.
Ülejäänud testijate jaoks tundus see olevat lihtne ülesanne ning neil ei tekkinudki probleeme. 
      
       

***
      
       
### Backend

# Uuringute listi ja -sisu päringutele vastamine

Testitud on kahte päringut:
* Avalike uuringute listi päring `https://experiencesampling.herokuapp.com/index.php/study/get_public_studies`
* Ühe kasutaja uuringu päring `https://experiencesampling.herokuapp.com/index.php/study/get_participant_studies`

Järgnevatel piltidel vaadeldakse peamiselt `Throughput` veergu.

##Testid testserveris
Kuna testserveris kasutatava andmebaasi (ClearDB) plaan on üsna limiteeritud ja ei luba korraga üle kümne ühenduse, siis sai seal teha ainult väga piiratud mahuga teste.       
       
###Testimisel kasutatud andmed
* Avalike uuringute listis oli testide teostamisel 23 avalikku uuringut
* Testitud kasutaja osales kahes uuringus
* 5 kasutajat
* Iga kasutaja teeb 20 päringut

###Avalike uuringute listi päring
![Serveris avalikud uuringud](http://i.imgur.com/mhfU7Us.png)

###Ühe kasutaja uuringute listi päring
![Serveris kasutaja uuringud](http://i.imgur.com/rP7kl97.png)

##Testid lokaalselt     
       
###Testid 1: Testimisel kasutatud andmed
* Avalike uuringute listis oli testide teostamisel 23 avalikku uuringut
* Testitud kasutaja osales kahes uuringus
* 50 kasutajat
* Iga kasutaja teeb 10 päringut

###Avalike uuringute listi päring
![Lokaalselt avalikud uuringud 50/10](http://i.imgur.com/R9y6wh2.png)

###Ühe kasutaja uuringute listi päring
![Serveris kasutaja uuringud 50/10](http://i.imgur.com/nLgamGR.png)

###Mõlemad päringud korraga
![Serveris kasutaja uuringud 50/10](http://i.imgur.com/Vv2ewqE.png)

***

###Testid 2: Testimisel kasutatud andmed
* Avalike uuringute listis oli testide teostamisel 23 avalikku uuringut
* Testitud kasutaja osales kahes uuringus
* 100 kasutajat
* Iga kasutaja teeb 20 päringut

###Avalike uuringute listi päring
![Lokaalselt avalikud uuringud 100/20](http://i.imgur.com/3QNaemn.png)

###Ühe kasutaja uuringute listi päring
![Serveris kasutaja uuringud 100/20](http://i.imgur.com/IBHpfWY.png)

###Mõlemad päringud korraga
![Serveris kasutaja uuringud 100/20](http://i.imgur.com/gQmR3Y8.png)