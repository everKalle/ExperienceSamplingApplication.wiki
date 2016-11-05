# Use Case UC-A-1: Androidi rakendusse sisselogimine      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 1.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Uuringus osaleja või isik, kes soovib mõnest uuringust osa võtta.      
 
### **Tegevuse eesmärk:**   
1. Logida rakendusse sisse.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutajal on süsteemis vähemalt üks konto.    
2. Rakendus on avatud ning kasutajal on ees vaade e-maili- ja parooliväljaga.        

### **Järeltingimused:**    
1. Kasutaja on enda e-maili ja parooliga edukalt sisse loginud.    
2. Kasutaja on suunatud rakenduse avalehele.     
    

## **Sündmused eduka stsenaariumi puhul**    

<== 1. Rakendus küsib kasutaja käest e-maili aadressi ja parooli.    
==> 2. Kasutaja sisestab e-maili aadressi ja parooli.     
==> 3. Süsteem (a) kontrollib et antud e-maili aadressi ja parooliga konto eksisteerib ja (b) logib kasutaja süsteemi sisse ning suunab rakenduse avalehele.  

## **Sündmused alternatiivstsenaariumite puhul**    

### **2a. Sisestatud e-maili aadress ja/või parool on valed**       
<== 1. Süsteem (a) tuvastab et antud e-maili aadressi ja parooliga kontot ei eksisteeri ning (b) annab sellest kasutajale teada.    
==> 2. Kasutaja sisestab õige õige e-maili aadressi ja parooli.     
    3. Jätkub eduka stsenaariumi punktist 3.     

***

# Use Case UC-A-2: Uuringuga liitumine      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 2.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Isik, kes soovib mõnest uuringust osa võtta.      
 
### **Tegevuse eesmärk:**   
1. Liituda avaliku uuringuga.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutaja on rakendusse sisse loginud.    

### **Järeltingimused:**    
1. Kasutaja on uuringuga edukalt liitunud.    
    

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Kasutaja valib rakenduse peamenüüst valiku "Join studies" ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#peamen%C3%BC%C3%BC)).         
<== 2. Rakendus avab uuringute otsingu vaate.            
==> 3. Kasutaja sisestab otsingusse märksõna ja/või valib sobiva algus- ja/või lõppkuupäeva          
==> 4. Kasutaja vajutab nupul "Search"            
<== 5. Rakendus (a) teeb back-endi päringu aktiivsete avalike uuringute kohta (seotud use case: [UC-B-11](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-11-aktiivsete-avalike-uuringute-nimekirja-tagastamine)), (b) filtreerib sealt vastavalt otsingutingimustele sobivad uuringud, (d) jätab ära uuringud, milles kasutaja juba osaleb ning (d) kuvab nendest nimekirja ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#otsingutulemuste-kuvamine)).         
==> 6. Kasutaja vajutab uuringul, millega ta soovib liituda.      
<== 7. Rakendus palub kinnitada uuringuga liitumise.        
==> 8. Kasutaja (a) kinnitab liitumise või (b) katkestab liitumise.       
<== 9a. Kui kasutaja kinnitas liitumise siis rakendus (a) teeb päringu back-endi vastava uuringu andmete kohta (seotud use case: [UC-B-12](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-12-kindla-uuringu-andmete-tagastamine)), (b) salvestab andmed seadme mällu ning (c) lisab uuringu kasutaja aktiivsete uuringute listi.        
<== 9b. Kui kasutaja tühistab liitumise, siis rakendus jääb otsingutulemuste vaatesse.     


## **Sündmused alternatiivstsenaariumite puhul**    

### **4a. Otsingutingimustele vastavat uuringut ei eksisteeri**       
<== 1. Süsteem teavitab kasutajat, et otsingutulemustele vastavaid uuringuid ei leitud.    
==> 2. Kasutaja muudab otsingutingimusi.     
    3. Jätkub eduka stsenaariumi punktist 4.          

### **4a. Võrguühendus puudub**       
<== 1. Süsteem teavitab kasutajat, et otsingut ei ole võimalik teostada ilma võrguühenduseta.    
==> 2. Kasutaja lubab seadmes võrguühenduse.       
    3. Jätkub eduka stsenaariumi punktist 4.          

***

# Use Case UC-A-3: Uuringust lahkumine      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 3.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Isik, kes soovib uuringust lahkuda.      
 
### **Tegevuse eesmärk:**   
1. Lahkuda uuringust, milles kasutaja osaleb.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutaja on rakendusse sisse loginud.    
2. Kasutaja osaleb vähemalt ühes uuringus.     
3. Kasutaja paikneb aktiivsete uuringute vaates ([UC-A-4](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-4-aktiivsete-uuringute-vaatamine)).

### **Järeltingimused:**    
1. Kasutaja on uuringust edukalt lahkunud.    
    

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Kasutaja vajutab uuringu juures nupul "Quit" ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#aktiivsete-uuringute-vaade)).        
<== 2. Rakendus palub kinnitada uuringust lahkumise.      
==> 3. Kasutaja (a) kinnitab lahkumise või (b) katkestab lahkumise.      
<== 4a. Kui kasutaja kinnitas lahkumise, siis rakendus (a) eemaldab uuringuga seonduvad andmed seadme mälust (väljaarvatud vastused, mida pole veel back-endi saadetud), (b) eemaldab uuringu kasutaja aktiivsete uuringute nimekirjast ning (c) ei alusta enam selle uuringuga seonduvaid küsimuste sessioone.       
==> 4b. Kui kasutaja katkestas lahkumise, siis rakendus (a) jätab uuringuga seonduvad andmed seadme mällu ning (b) jätkab küsimuste sessioonide alustamist.       

## **Sündmused alternatiivstsenaariumite puhul**    

Puuduvad    

***

# Use Case UC-A-4: Aktiivsete uuringute vaatamine      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 4.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Isik, kes osaleb uuringu(te)s.      
 
### **Tegevuse eesmärk:**   
1. Näha nimekirja uuringutest, milles kasutaj osaleb.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutaja on rakendusse sisse loginud.    

### **Järeltingimused:**    
1. Kasutaja näeb nimekrija uuringutest, milles ta osaleb.    
    

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Kasutaja valib rakenduse peamenüüst valiku "My studies" ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#peamen%C3%BC%C3%BC)).      
<== 2. Süsteem (a) avab uuringute nimekirja vaate ning (b) kuvab seal kõik aktiivsed uuringud, milles kasutaja osaleb. ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#aktiivsete-uuringute-vaade)).

## **Sündmused alternatiivstsenaariumite puhul**    

### **2a. Kasutaja ei osale hetkel uuringu(te)s**       
<== 1. Süsteem kuvab aktiivsete uuringute nimekirja asemel teksti, mis teavitab kasutajat, et aktiivsed uuringud puuduvad.     

***

# Use Case UC-A-5: Küsimuste sessiooni algus      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 5.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Isik, kes osaleb uuringu(te)s.      
 
### **Tegevuse eesmärk:**   
1. Saada märguanne küsimuste sessiooni algusest.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutaja on rakendusse sisse loginud.    
2. Kasutaja osaleb vähemalt ühes uuringus.    

### **Järeltingimused:**    
1. Kasutaja saab märguande küsimuste sessiooni algusest.    
    

## **Sündmused eduka stsenaariumi puhul**    

<== 1. Süsteem tuvastab eelmise sessiooni toimumise aja ning uuringu seadistuste põhjal, et uus küsimuste sessioon peaks hetkel algama.      
<== 2. Süsteem (a) lisab teadete ribasse teate küsimuste sessiooni alguse kohta ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#uue-k%C3%BCsimustiku-teade)) ning (b) kui kasutaja on seadistustest seda lubanud, siis ka helisignaali ja/või vibratsiooniga.          
==> 3. Kasutaja valib teate juures (a) OK, (b) Refuse või (c) Postpone       
<== 4a. Kui kasutaja valib OK, siis rakendus alustab küsimuste sessiooni ([UC-A-6](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-6-k%C3%BCsimuste-sessioon-k%C3%BCsimustele-vastamine)).         
<== 4b. Kui kasutaja valib Refuse, siis rakendus ei alusta küsimuste sessiooni ning tegevus katkestub.       
<== 4c. Kui kasutaja valib Postpone, siis rakendus alustab alustab küsimuste sessiooni N minuti pärast, kus N on määratud uuringu koostamisel. 

## **Sündmused alternatiivstsenaariumite puhul**    

### **2a. Kasutaja ignoreerib märguannet**       
<== 1. Süsteem kuvab teadet kuni 1 minut, pärast seda käsitletakse olukorda nagu kasutaja oleks valinud Refuse ning küsimuste sessiooni alustamine katkestatakse.     

### **3a. Kasutaja lükkab vastamise edasi, aga soovib vastamist alustada enne kui edasilükkamise aeg täis on**       
==> 1. Kasutaja avab edasilükkamise perioodi jooksul rakenduse.      
<== 2. Süsteem alustab küsimuste sessiooni ([UC-A-6](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-6-k%C3%BCsimuste-sessioon-k%C3%BCsimustele-vastamine)).         

***

# Use Case UC-A-6: Küsimuste sessioon (küsimustele vastamine)      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 6.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Isik, kes osaleb uuringu(te)s.      
 
### **Tegevuse eesmärk:**   
1. Vastata uuringus olevatele küsimustele.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutaja on rakendusse sisse loginud.    
2. Kasutaja osaleb vähemalt ühes uuringus.    
3. Kasutaja on saanud märguande küsimuste sessiooni algusest ning valinud OK.    

### **Järeltingimused:**    
1. Kasutaja on vastanud küsimustele ning vastused on salvestatud.    
    

## **Sündmused eduka stsenaariumi puhul**    

<== 1. Rakendus kuvab küsimuse ning vastavalt küsimuse tüübile kas (a) tekstikasti (vabatekstiga küsimuse puhul) ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#vabateksti-k%C3%BCsimus)) või (b) valikvastused (valikvastustega küsimuse puhul) ([Mockup #1](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#mitme-vastusega-k%C3%BCsimus) / [Mockup #2](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#raadionuppudega-k%C3%BCsimus))        
==> 2a. [Vabatekst] Osaleja sisestab tekstikasti vastuse küsimusele       
==> 2b. [Valikvastustega] Osaleja valib valikvastuste seast küsimusele ühe või vähemalt ühe vastuse sõltuvalt uuringu seadetest.      
==> 3. Kasutaja vajutab nupul "Save and continue"      
<== 4a. Kui uuringus on veel küsimusi, siis rakendus kuvab järgmise küsimuse (st. korduvad sammud 1-3 uue küsimusega)      
<== 4b. Kui tegu on uuringu viimase küsimusega, siis rakendus (a) salvestab vastused, (b) võrguühenduse olemasolul edastab need back-endi ning (c) teavitab kasutajat küsimuste sessiooni lõpust.      

## **Sündmused alternatiivstsenaariumite puhul**    

### **1a. Kasutaja sulgeb rakenduse kasutades seadme "Home" nuppu**       
==> 1. Kasutaja sulgeb rakenduse kasutades seadme "Home" nuppu.      
==> 2. Kasutaja soovib jätkata küsimustikule vastamisega.      
==> 3. Kasutaja avab rakenduse.      
<== 4. Rakendus jätkab küsimustiku esitamist samast kohast, kus see enne pooleli jäi.      
5. Tegevus jätkub eduka stsenaariumi punktist 2.       

***

# Use Case UC-A-7: Rakenduse pidev töötamine      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 8.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Androidi rakendus.      
2. Isik, kes osaleb uuringu(te)s.      
 
### **Tegevuse eesmärk:**   
1. Automaatselt käivitada rakendus peale seadme taaskäivitust.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutaja on rakendusse sisse loginud.    

### **Järeltingimused:**    
1. Rakendus käivitub automaatselt peale seadme sisselülitust.    
    

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Kasutaja osaleb hetkel vähemalt ühes uuringus.         
==> 2. Kasutaja taaskäivitab Android seadme.             
<== 3. Rakendus käivitub taustal automaatselt.         

## **Sündmused alternatiivstsenaariumite puhul**    

### **1a. Kasutaja ei osale hetkel üheskis uuringus.**       
==> 1. Kasutaja taaskäivitab Android seadme.      
<== 2. Rakendus ei käivitu automaatselt.      

***

# Use Case UC-A-8: "Piiksuvaba" perioodi seadistamine     


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 12.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Uuringus osaleja või isik, kes soovib mõnest uuringust osa võtta.      
 
### **Tegevuse eesmärk:**   
1. Seadistada periood, mille jooksul ei esitata uuringus osalemise korral küsimustike.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutaja on rakendusse sisse loginud.            

### **Järeltingimused:**    
1. Piiksuvaba periood on edukalt seatud.         
    

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Kasutaja valib rakenduse ülemiselt ribalt piiksuvaba perioodi seadistamise ikooni (kell, [Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#peamen%C3%BC%C3%BC)).         
<== 2. Rakendus avab piiksuvaba perioodi seadistuse akna. ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#piiksuvabade-perioodide-aken))           
==> 3. Kasutaja vajutab nupul "Add new".           
<== 4. Rakendus avab uue piiksuvaba perioodi lisamise vaate ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#uue-piiksuvaba-perioodi-lisamine-olemasoleva-muutmine)).            
==> 5. Kasutaja määrab perioodi algus- ja lõppkellaaja.            
==> 6. Kasutaja vajutab nupul "Set".           
<== 7. Rakendus salvestab uue perioodi.          

## **Sündmused alternatiivstsenaariumite puhul**    

### **3a. Kasutaja ei soovinud uut perioodi lisada**       

==> 1. Kasutaja vajutab nupul "Add new", aga tegelikult ei soovinud uut perioodi lisada.       
==> 2. Kasutaja vajutab nupul "Cancel".       
<== 3. Rakendus (a) ei salvesta uut perioodi ning (b) sulgeb uue perioodi lisamise vaate.         

### **5a. Lõppkellaaeg eelneb alguskellaajale**       

==> 1. Kasutaja sisestab perioodi lõppkellajaks aja, mis eelneb alguskellaajale.       
<== 2. Rakendus annab kasutajale teada, et tegu on vigase perioodiga.       
==> 3. Kasutaja sisestab lõppkellaaja, mis järgneb alguskellaajale.        
    4. Tegevus jätkub eduka stsenaariumi punktist 6.         

### **7a. Lisatud piiksuvaba perioodi pole kasutajal enam vaja.**       

==> 1. Kasutaja on lisanud piiksuvaba perioodi, mida tal enam vaja pole.       
==> 2. Kasutaja vajutab perioodi kõrval nupule "Disable".       
<== 3. Rakendus küsib kasutajalt kinnitust perioodi eemaldamise kohta ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#piiksuvaba-perioodi-kustutamine)).        
==> 4. Kasutaja (a) kinnitab perioodi eemaldamise või (b) katkestab eemaldamise.         
<== 5a. Kui kasutaja kinnitab eemaldamise, siis rakendus eemaldab piiksuvaba perioodi.         
<== 5b. Kui kasutaja katkestab eemaldamise, siis rakendus ei eemalda piiksuvaba perioodi.         

### **7a. Lisatud piiksuvaba perioodi on seadistatud valesti.**       

==> 1. Kasutaja on lisanud piiksuvaba perioodi tema jaoks ebasobivate kellaaegadega.       
==> 2. Kasutaja vajutab perioodi kõrval nupule "Edit".       
<== 3. Rakendus avab vaate perioodi muutmiseks (Identne loomise vaatega).        
==> 4. Kasutaja määrab uue algus- ja/või lõppkellaaja.        
==> 5. Kasutaja vajutab nupul "Set".             
<== 6. Rakendus salvestab uue algus- ja lõppkellaaja.            


***

# Use Case UC-A-9: Küsimustiku algust tähistava alarmi muutmine      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 13.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Uuringus osaleja või isik, kes soovib mõnest uuringust osa võtta.      
 
### **Tegevuse eesmärk:**   
1. Muuta küsimuste sessiooni algust tähistavat alarmi.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutaja on rakendusse sisse loginud.            

### **Järeltingimused:**    
1. Küsimuste sessiooni algust tähistav alarm on muudetud.         
    

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Kasutaja valib rakenduse peamenüüst valiku "Settings" ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#peamen%C3%BC%C3%BC)).         
<== 2. Rakendus avab rakenduse seadete vaate. ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#s%C3%A4tted))             
==> 3. Kasutaja valib nimekirjast "Alarm type".           
<== 4. Rakendus avab alarmi tüübi valiku akna ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#%C3%9Che-s%C3%A4tte-detailsem-vaade)).        
==> 5. Kasutaja valib alarmiks kas helisignaali või vibratsiooni.            
<== 6. Rakendus salvestab alarmi tüübi vastavalt kasutaja valikule.        
==> 7. Kasutaja valib nimekirjast "Alarm tone".        
<== 8. Rakendus avab valitavate helisignaalide nimekirja.          
==> 9. Kasutaja valib nimekirjast sobiva helisignaali.          
<== 10. Rakendus salvestab sessiooni algust tähistava helisignaali vastavalt kasutaja valikule.        

## **Sündmused alternatiivstsenaariumite puhul**      

Puuduvad     

***

# Use Case UC-A-10: Keele valik      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 14.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Uuringus osaleja või isik, kes soovib mõnest uuringust osa võtta.      
 
### **Tegevuse eesmärk:**   
1. Muuta rakenduse keelt.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutaja on rakendusse sisse loginud.            

### **Järeltingimused:**    
1. Rakenduse keel on vahetatud.         
    

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Kasutaja valib rakenduse peamenüüst valiku "Settings" ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#peamen%C3%BC%C3%BC)).         
<== 2. Rakendus avab rakenduse seadete vaate. ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#s%C3%A4tted))             
==> 3. Kasutaja valib nimekirjast valiku "Language".           
<== 4. Rakendus avab keele valiku nimekirja.         
==> 5. Kasutaja valib nimekirjast sobiva keele.            
<== 6. Rakendus (a) muudab keele vastavalt kasutaja valikule, (b) salvestab keele valiku ning (c) sulgeb keele valiku nimekirja.

## **Sündmused alternatiivstsenaariumite puhul**      

Puuduvad       
  
***

# Use Case UC-A-11: Sündmuse aja mõõtmine      


### **Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue 11.  

### **Tegevust sooritav(ad) isik(ud):**    
1. Uuringus osaleja.      
 
### **Tegevuse eesmärk:**   
1. Logida rakendusse sisse.      

### **Osalevad süsteemid:**     
1. Androidil baseeruv nutitelefon.         

### **Eeltingimused:**    
1. Kasutajal on süsteemis vähemalt üks konto.    
2. Kasutaja osaleb vähemalt ühes uuringus.        
3. Vähemalt ühes neis uuringutes on määratud sündmus(ed).

### **Järeltingimused:**    
1. Sündmuse algus ja lõppaeg on salvestatud    
    

## **Sündmused eduka stsenaariumi puhul**    

<== 1. Kasutaja vajutab sobiva uuringu juures "Event" nupul ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#aktiivsete-uuringute-vaade)).      
==> 2. Rakendus avab selle uuringuga seonduvate sündmuste nimekirja ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#s%C3%BCndmuse-valimine-kaks-varianti---hiljem-t%C3%A4psustub-kumb-k%C3%A4iku-l%C3%A4heb)).      
<== 3. Kasutaja valib sobiva sündmuse.         
<== 4. Kasutaja vajutab nupul "Start".       
==> 5. Rakendus (a) salvestab sündmuse algusaja ning (b) lisab teadete ribasse kirje aktiivse sündmuse kohta ([Mockup](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Androidi-mockupid#s%C3%BCndmuse-teade)).       
<== 6. Peale sündmusele vastava tegevuse lõppu vajutab kasutaja teadete ribal sündmuse juures asuval nupul "Stop".        
==> 7. Rakendus (a) lõpetab sündmuse, (b) salvestab sündmuse lõpetamise aja ning (c) eemaldab teadete ribalt sündmusele vastava teate.         


## **Sündmused alternatiivstsenaariumite puhul**    

### **6a. Sündmuse kontrollaeg saab täis.**       
<== 1. Süsteem annab kasutajale alarmiga märku, et kontrollaeg on täis.     
==> 2a. Kui kasutaja on unustanud rakenduses sündmuse lõpetada, siis ta vajutab nupule "Stop" teadete ribal ning tegevus jätkub eduka stsenaariumi punktist 7.      
==> 2b. Kui kasutajal jookseb sündmus, mille kontrollaeg on väiksem kui kasutaja reaalelulise vastava sündmuse kestus, siis kasutaja ignoreerib alarmi ning vajutab nupul "Stop" alles siis kui tegevus on tegelikult lõppenud. Peale seda jätkub tegevus eduka stsenaariumi punktist 7.

