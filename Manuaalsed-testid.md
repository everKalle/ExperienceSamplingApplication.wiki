# Android

### F1 - Kasutaja peab saama rakendusse sisse logida kasutades tuvastuseks e-maili aadressi ja parooli 

Esmalt avaneb kasutajale selline vaade:

![Login1](http://i.imgur.com/8I3oTed.png)

Kui kasutaja sisestas aga vigase parooli, siis tuleb selle kohta ka teade:

![Login2](http://i.imgur.com/a1OU5zK.png)

Ning vigase emaili sisestamisel saab selliste teate:

![Login3](http://i.imgur.com/RRpsyFS.png)

### F2 - Kasutaja peab saama uuringutega liituda (mitmega)

Uuringutega liitumiseks peab kasutaja valima navigatsiooni menüüst Join Studies:

![join1](http://i.imgur.com/wipKaFe.png)

Seejärel avaneb vaade, kus saab uuringuid otsida nii nimepidi kui ka filtreid kasutades. Antud näites otsitakse uuringut, mille nimes esineb sõna uuring:

![join2](http://i.imgur.com/eTDEBOx.png)

Peale vajalike andmete sisestamist tuleb kerida vaates alla ning vajutada Search:

![join3](http://i.imgur.com/Od6yzut.png)

Avaneb otsingutulemuste vaade, mis võimaldab ühineda mitme uuringuga:

![join4](http://i.imgur.com/QCraQHZ.png)

Uuringuga ühinemisel küsitakse ka kinnitust:

![join5](http://i.imgur.com/U3DJ34w.png)

Peale uuringutega ühinemist on uued uuringud kasutaja My Studies vaates:

![join6](http://i.imgur.com/cfdPbI3.png)

### F3 - Kasutaja peab saama uuringutest lahkuda

Uuringust lahkumine käib läbi My Studies vaate, kasutades Quit nuppu:

![Leave1](http://i.imgur.com/sFan90P.png)

Samuti küsitakse kinnitust:

![Leave2](http://i.imgur.com/s95W3Rz.png)

Uuring eemaldatakse koos teatega:

![Leave3](http://i.imgur.com/oVkXcll.png)

### F4 - Kasutaja peab saama näha kõiki oma aktiivseid uuringuid

![aktiivne](http://i.imgur.com/cfdPbI3.png)

### F5 - Kasutaja peab saama uue küsimuste sessiooni alguses märguande

Uue küsimuste sessiooni alguses tuleb kasutajale teadeteribasse teade, kus on valikud „ok“, „refuse“ ja „postpone“

![Marguanne1](http://i.imgur.com/e9zG94L.png)

Kui kasutaja vajutab „ok“, siis avaneb küsimustik:

![Marguanne2](http://i.imgur.com/kvk0Uz7.png)

Kui kasutaja vajutab „refuse“, siis kaob teade lihtsalt ära.
Kui kasutaja valib „Postpone“, siis kaob teade ära, kuid ilmub vaade nagu „ok“ puhul „postpone“ aja möödudes.

### F6 - Kasutaja peab saama küsimustele vastata:

Kasutaja saab liikuda edasi kasutades next nuppu:
 eelmine pilt

Küsimusi on mitut tüüpi – nii vabatekstiga kui ka valikvastustega. Küsimustele vastamise lõpetamiseks tuleb vajutada submit või cancel (kui ei tahagi midagi serverile saata):

![Kysimustik2](http://i.imgur.com/L7fzTPO.png)

### F7 - Kui kasutaja võtab mingist uuringust osa, siis peab rakendus pidevalt töötama ning taaskäivituma peale seadme väljalülitamise järgset sisselülitamist 
Ka peale taaskäivitamist on rakendus aktiivne, aktiivsete uuringute teated ilmuvad endiselt.

### F8 - Ajutiselt peab rakendus andmed salvestama telefoni mällu ning saatma need kas kord päevas või otsekohe peale andmete kogumist veebiserverile

See nõue on täidetud, kuid visuaalset kinnitust sellele saada on keerulisem. Kehtivus on kontrollitud logi-sõnumitega Androidi poolel ja 
andmebaasi jälgimisega back-end poolel.

### F9 - Kasutaja peab saama mõõta erinevate uuringtes määratud sündmuste aega

Kasutaja avab kõigepealt navigatsioonimenüüst "My Studies" vaate, kui juba lahti pole ning vajutab mõnel olemasoleva uuringu juures 
nupule "Event", mille järel avatakse dialoogiaken, kust kasutaja valib sobiva sündmuse ning vajutab "Start". Seejärel avab kasutaja
süsteemi teavitusteala, kus on nähtaval selle sündmusenimeline teavitus, mille kõrval on näha jooksmas aega. 

![events1](http://i.imgur.com/r7IrFUl.png)
![events2](http://i.imgur.com/pp2F1lv.png)
![events3](http://i.imgur.com/xwzXxJb.png)

### F10 - Kasutaja peab saama seadistada nn "piiksuvaba" perioodi, mille jooksul kasutajale ei saadeta teadete ribasse teateid ega käivitata ühtegi alarmi

Kasutaja vajutab rakenduse "Action bari" peal paremal üleval piiksuvabade perioodide seadistamise nupule, mille järel avatakse dialoogiaken, kus leidub 
vastav kasutajaliides, mille abil piiksuvabu perioodi luua ning olemasolevaid muuta saab. Kasutaja vajutab nupule "Add new", misjärel näidatakse 
kasutajale akent, kus ta saab valida endale sobiva algus ja lõppaja. Sobivad valikud tehtud, vajutab kasutaja nupule "Set", mille järel on näha 
piiksuvabade perioodide aknas vastavat perioodi. Selle perioodi toimimine on testitud, kasutades uuringut, ning sättides piiksuvaba periood kindlale ajale, 
samal ajal jälgides ja veendudes, et sellel perioodil tõesti küsimuste teavitusi kasutajale ei näidata.

![beeps1](http://i.imgur.com/r7IrFUl.png)
![beeps2](http://i.imgur.com/cApmZld.png)
![beeps3](http://i.imgur.com/u0yjjOw.png)
![beeps4](http://i.imgur.com/o2NPEmM.png)

### F11 - Kasutajal peab olema võimalik konfigureerida küsimustiku algust tähistavat alarmi

Kasutaja valib navigatsioonimenüüst "Settings" vaate ning avab mitmeid valikuaknaid. Alustuseks alarmi tüüp, seejärel alarmi toon (helin) ning lõpuks alarmi helitugevus.

![settings1](http://i.imgur.com/OBuoTRq.png)
![settings2](http://i.imgur.com/73lJz9Y.png)
![settings3](http://i.imgur.com/5M151Ag.png)
![settings4](http://i.imgur.com/Cyvi5lh.png)
![settings5](http://i.imgur.com/33wZ7Bt.png)

# Backend

###1. Administraatoril peab olema võimalik rakendusse sisse logida kasutades tuvastuseks e-maili aadressi ja parooli      
1. Logimise vaade:          
![](http://i.imgur.com/TBFgCi8.png)
2. Peale sisse logimist avatakse uuringute listi vaade:          
![](http://i.imgur.com/bSqrCAZ.png)

###2. Ülemkontol (Super-administraatoril) peab olema võimalik luua uusi kontosid
1. On võimalik luua konto e-maili aadressi põhjal:       
![](http://i.imgur.com/Kgzxamp.png)
![](http://i.imgur.com/rohtjI4.png)
2. Sisestatud e-mailile saadetakse järgnev kiri:        
![](http://i.imgur.com/VHJb3AR.png)
3. Kirjas olevale lingile klikkides avaneb konto aktiveerimine:       
![](http://i.imgur.com/QXWxjGn.png)
4. Pärast parooli sisestamist on konto aktiveeritud:       
![](http://i.imgur.com/48fhu9p.png)

###3. Administraatoril peab olema võimalik luua uut uuringut        
Uuringu loomine         
![](http://i.imgur.com/mJrDyCN.png)
3.1. Administraatoril peab olema võimalik lisada uuringusse küsimusi          
Küsimuste lisamine:          
![](http://i.imgur.com/nfjemjJ.png)
3.2. Administraatoril peab olema võimalik lisada uuringusse sündmusi           
Sündmuste lisamine           
![](http://i.imgur.com/PDSpumq.png)              
Loodud uuring:
![](http://i.imgur.com/wxVcNEz.png)

###4. Administraatoril peab olema võimalik oma uuringuid muuta 
1. Uuringu muutmiseks on uuringu vaate lõpus olemas nupud:        
![](http://i.imgur.com/cmSEyfT.png)
2. Uuringu muutmise vaade on identne loomise vaatega, välja arvatud "Ainult seaded ja tekst" variandis, kus küsimuste ja sündmuste muutmise vaade on järgnev:        
![](http://i.imgur.com/HWdo8MY.png)
3. Uuring enne muutmist:          
![](http://i.imgur.com/koLKSzK.png)
4. Uuring pärast muutmist:         
![](http://i.imgur.com/4mFKLjF.png)

###5. Administraatoril peab olema võimalik oma uuringuid kustutada 
1. Uuringu kustutamiseks on uuringu vaate lõpus nupp:          
![](http://i.imgur.com/zipRMDS.png)
2. Nupul klikkides palutakse uuringu kustutamine kinnitada:           
![](http://i.imgur.com/yTTJoSS.png)

###6. Administraatoril peab olema võimalik anda teis(te)le administraatori(de)le ligipääs oma uuringule 
1. Uuringu vaate juures on selle jaoks sektsioon, siinjuures on juba kasutajale "Teine kasutaja" ligipääs antud:          
![](http://i.imgur.com/xIwaJCJ.png)
2. Nime kasti kirjutades antakse nimekiri kõigist sisestatud sõnega sobivatest nimedest:           
![](http://i.imgur.com/Wjrd98i.png)

###7. Administraatoril peab olema võimalik laadida uuringu tulemused alla CSV failina
1. Uuringu vaate juures on sektsioon, kus saab laadida CSV failina alla küsimustike vastused/sündmuste tulemused:          
![](http://i.imgur.com/muV2DGO.png)
2. Küsimuste vastuste CSV-fail avatud Excelis:           
![](http://i.imgur.com/xuAM7QE.png)
3. Sündmuste tulemuste CSV-fail avatud Excelis:           
![](http://i.imgur.com/XewylDm.png)

###8. Administraatoril peab olema võimalik lisada piiratud ligipääsuga uuringu(te)sse osalejaid e-maili aadressi abil 
1. Uuringu vaate juures on selle jaoks sektsioon, siinjuures on juba "test@gmail.com" osalejaks lisatud:          
![](http://i.imgur.com/Khh646K.png)
2. Nime kasti kirjutades antakse nimekiri kõigist sisestatud sõnega sobivatest e-maili aadressidest:           
![](http://i.imgur.com/JvMgDvX.png)

###9. Rakendus peab võimaldama järgnevaid päringuid: [Päringud back-endi](https://github.com/everKalle/ExperienceSamplingApplication/wiki/P%C3%A4ringud-back-endi)        
_Testitud läbi Androidi rakenduse testimise_