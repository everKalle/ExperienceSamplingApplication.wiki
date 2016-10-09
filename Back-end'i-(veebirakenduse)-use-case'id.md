# Use Case UC-B-1: Veebirakendusse rakendusse sisselogimine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 1.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator.      
 
### **Tegevuse eesmärk:**   
1. Logida rakendusse sisse.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Süsteemi andmebaasis on vähemalt üks kasutajakonto.    
2. Administraator pole süsteemi sisse logitud.
3. Administraator asub sisselogimise lehel. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Login leht]        

### **Järeltingimused:**    
1. Administraator on edukalt tuvastatud ning süsteemi sisse logitud. 
    

## **Sündmused eduka stsenaariumi puhul**    

<== 1. Süsteem küsib administraatori käest e-maili aadressi ja parooli.     
==> 2. Administraator sisestab oma e-maili aadressi ja parooli.     
<== 3. Süsteem (a) kontrollib et antud e-maili aadressi ja parooliga konto eksisteerib ja (b) logib kasutaja süsteemi sisse ning suunab avalehele.  

## **Sündmused alternatiivstsenaariumite puhul**    

### **2a. Sisestatud e-maili aadress ja/või parool on valed**       
<== 1. Süsteem (a) tuvastab et antud e-maili aadressi ja parooliga kontot ei eksisteeri ning (b) annab sellest administraatorile teada.    
==> 2. Administraator sisestab õige õige e-maili aadressi ja parooli.     
    3. Jätkub eduka stsenaariumi punktist 3.     

***

# Use Case UC-B-2: Uue adminstraatori konto loomine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 2   

### **Tegevust sooritav(ad) isik(ud):**    
1. Ülem-administraator     
2. Uus administraator 
 
### **Tegevuse eesmärk:**   
1. Luua uus administraatori konto      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Süsteemi on sisse logitud ülemkontoga      

### **Järeltingimused:**    
1. Uus administraatori konto on loodud     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Ülem-administraator valib navigatsiooniribalt “Lisa uus konto”.     
<== 2. Süsteem avab uue konto loomise lehe. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Konto lisamine]       
==> 3. Ülem-administraator sisestab uue administraatori nime.     
==> 4. Ülem-administraator sisestab uue administraatori e-maili aadressi.     
==> 5. Ülem-administraator vajutab nupul “Loo uus konto”.   
<== 6. Süsteem (a) kontrollib, kas sellise e-maili aadressiga konto juba eksisteerib ja kui ei eksisteeri siis (b) salvestab konto andmebaasi ning (c) saadab vastavale e-maili aadressile kirja lingiga, kus kasutaja saab seada oma parooli    
==> 7. Uus administraator klikib e-mailis oleval lingil    
<== 8. Süsteem avab parooli seadmise lehe    
==> 9. Uus administraator sisestab endale sobiva parooli ja selle korduse    
==> 10. Uus administraator vajutab nupul "Sea parool"    
<== 11. Süsteem (a) kontrollib, kas parool ja selle kordus klapivad ning (b) salvestab parooli hash-i andmebaasi    

## **Sündmused alternatiivstsenaariumite puhul**    

### **3a. Ülem-administraator proovib navigeerida teisele lehele enne uue konto loomist**       
==> 1. Ülem-administraator täidab vähemalt ühe väljadest sammudel 3 ja 4.    
==> 2. Ülem-administraator üritab konto loomise lehelt teisele lehele navigeerida.    
<== 3. Süsteem (a) annab ülem-administraatorile teada, et tal on salvestamata muudatusi ning (b) küsib ülem-administraatorilt äranavigeerimise kohta kinnitust.     
==> 4. Ülem-administraator valib sobiva variandi.     
<== 5a. Kui ülem-administraator valib konto loomise lehele jäämise jätkub uuringu loomine punktikst, kus see jäi pooleli.     
<== 5b. Kui ülem-administraator valib konto loomise lehelt äranavigeerimise, siis süsteem (a) katkestab konto loomise ja (b) ei salvesta uuringu andmeid andmebaasi.     

### **5a. Sisestatud e-maili aadressiga konto eksisteerib**       
==> 1. Ülem-administraator sisestab e-maili aadressi väljale aadressi, millega juba eksisteerib konto.    
<== 2. Süsteem annab ülem-administraatorile teada, et sellise aadressiga konto juba eksisteerib.    
==> 3. Ülem-administraator (a) katkestab konto loomise või (b) sisestab teise e-maili aadressi.      
    4. Kui ülem-administraator sisestas uue e-maili aadressi, siis jätkub tegevus eduka stsenaariumi punktist 6, vastasel juhul toimub alternatiivstsenaarium 3a. 

### **10a. Parool ja selle kordus ei klapi**       
==> 1. Uus Administraator sisestab parooli ja selle korduse erinevalt.    
<== 2. Süsteem annab uuele administraatorile teada, et parool ja selle kordus ei klapi.    
==> 3. Uus administraator sisestab sama parooli ja korduse.      
    4. Jätkub eduka stsenaariumi punktist 11

***

# Use Case UC-B-3: Uue uuringu loomine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 3.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator.      
 
### **Tegevuse eesmärk:**   
1. Luua uus uuring.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Administraator on süsteemi sisse logitud.        

### **Järeltingimused:**    
1. Uus uuring on edukalt loodud. 
    

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Administraator valib navigatsiooniribalt “Uus uuring”.     
<== 2. Süsteem avab uuringu loomise lehe. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu loomine #1 - Uuringu seaded]       
==> 3. Administraator sisestab uuringu nime.     
==> 4. Administraator määrab, kas uuring on avatud või suletud.    
==> 5. Administraator määrab (a) uuringu algus-ja lõppkuupäeva.  
==> 6. Administraator määrab “piiksude” arvu päevas.  
==> 7. Administraator määrab minimaalse aja kahe “piiksu” vahel.  
==> 8. Administraator määrab ajavahemiku, millal “piiksud” võivad toimuda.  
==> 9. Administraator määrab (a) vastamise edasilükkamise aja minutites või (b) keelab vastamise edasilükkamise.  
==> 10. Administraator määrab uuringu keele.  
==> 11. Administraator lisab uuringusse vähemalt ühe küsimuse ([UC-B-4](#use-case-uc-b-4-uuringusse-k%C3%BCsimuse-lisamine)).  
==> 12. [VALIKULINE] Administraator lisab uuringusse ühe või rohkem “custom event”-i ([UC-B-5](#use-case-uc-b-5-uuringusse-s%C3%BCndmuse-lisamine)).     
==> 13. Administraator vajutab nupul “Salvesta uuring”.  
==> 14. Süsteem (a) kontrollib kas kohustuslikud väljad on täidetud ja (b) kas uuringus on vähemalt üks küsimus ning (c) salvestab uuringu andmed andmebaasi.   

## **Sündmused alternatiivstsenaariumite puhul**    

### **3a. Administraator proovib navigeerida teisele lehele enne uuringu salvestamist**       
==> 1. Administraator täidab vähemalt ühe välja ja/või lisab uuringusse küsimuse/”custom event”-i.    
==> 2. Administraator üritab uuringu loomise lehelt teisele lehele navigeerida.    
<== 3. Süsteem (a) annab administraatorile teada, et tal on salvestamata muudatusi ning (b) küsib administraatorilt äranavigeerimise kohta kinnitust.     
==> 4. Administraator valib sobiva variandi.     
<== 5a. Kui administraator valib uuringu loomise lehele jäämise jätkub uuringu loomine punktikst, kus see jäi pooleli.     
<== 5b. Kui administraator valib uuringu loomise lehelt äranavigeerimise, siis süsteem (a) katkestab uuringu loomise ja (b) ei salvesta uuringu andmeid andmebaasi.     

### **5a. Uuringu lõppkuupäev on varasem kui uuringu alguskuupäev**       
==> 1. Administraator sisestab uuringu lõppkuupäevaks väärtuse mis eelneb, või on võrdne alguskuupäevaga.    
<== 2. Süsteem annab administraatorile teada et uuringu lõppkuupäev on ebasobiv.    
==> 3. Administraator muudab algus- ja/või lõppkuupäeva nii, et alguskuupäev eelneb lõppkuupäevale.      
    4. Jätkub eduka stsenaariumi punktist 5. 

### **5b. Uuringu algus- ja/või lõppkuupäev on varasem kui kuupäev uuringu loomise hetkel**       
==> 1. Administraator sisestab uuringu algus ja/või lõppkuupäevaks väärtuse mis eelneb kuupäevale uuringu loomise hetkel.    
<== 2. Süsteem annab administraatorile teada et uuringu algus- ja/või lõppkuupäev on ebasobiv.    
==> 3. Administraator muudab algus/lõppkuupäeva nii, et need on (a) alguskuupäev on võrdne või suurem praegusest kuupäevast ja (b) lõppkuupäev on hilisem kui alguskuupäev.      
    4. Jätkub eduka stsenaariumi punktist 5. 

### **6a. Määratud "piiksude" arv ei mahu lubatud ajavahemiku sisse ära (arvestades minimaalset aega "piiksude" vahel)**       
==> 1. Administraator määrab "piiksude" arvu, nendevahelise minimaalse aja ning nende toimumiste lubatud ajavahemiku nii, et määratud "piiksude" arv ei mahu lubatud ajavahemikku.   
<== 2. Süsteem annab administraatorile teada, et antud väärtustel ei mahu kõik "piiksud" lubatud ajavahemikku.    
==> 3. Administraator muudab "piiksude" arvu, minimaalset aega nende vahel ja/või lubatud ajavahemikku nii, et kõik "piiksud" mahuvad antud ajavahemiku sisse.      
    4. Jätkub eduka stsenaariumi punktist 6. 

### **9a. Uuringu edasilükkamine on lubatud, aga edasilükkamise aeg pole määratud.**       
==> 1. Administraator lubab vastamise edasilükkamise, aga ei määra edasilükkamise aega.   
<== 2. Süsteem annab administraatorile teada, vastamise edasilükkamine on lubatud, aga edasilükkamise aeg on määramata.    
==> 3. Administraator määrab vastamise edasilükkamise aja või keelab vastamise edasilükkamise.      
    4. Jätkub eduka stsenaariumi punktist 9. 

### **13a. Mõni kohustuslikest väljadest on täitmata**       
==> 1. Administraator jätab sammudel 3-10 mõne välja täitmata.    
<== 2. Süsteem annab administraatorile teada millised väljad on tühjad.    
==> 3. Administraator täidab nõutud väljad.      
    4. Jätkub eduka stsenaariumi punktist 13.  

### **13b. Uuringusse pole lisatud ühtegi küsimust**       
==> 1. Administraator ei lisa sammul 11 ühtegi küsimust.    
<== 2. Süsteem annab administraatorile teada, et uuringus puuduvad küsimused.    
==> 3. Administraator lisab uuringusse vähemalt ühe küsimuse.      
    4. Jätkub eduka stsenaariumi punktist 13. 

***

# Use Case UC-B-4: Uuringusse küsimuse lisamine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 3.i.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator.      
 
### **Tegevuse eesmärk:**   
1. Lisada uuringusse küsimus.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Administraator on süsteemi sisse logitud.       
2. Administraator on alustanud uuringu loomist (st. paikneb uuringu loomise lehel).     

### **Järeltingimused:**    
1. Küsimus on uuringusse edukalt lisatud.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Administraator vajutab nupul "Lisa uus küsimus". [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu loomine #2 - Küsimused]      
<== 2. Süsteem loob uue küsimuse vormi.      
==> 3. Administraator valib küsimusetüübiks (a) vabatekst või (b) valikvastustega.     
==> 4. Administraator sisestab küsimuse sisu.     
==> 5. [Valikvastustega küsimus] Administraator täidab kohustuslikud kaks vastusevarianti.  
==> 6. [VALIKULINE] [Valikvastustega küsimus] Administraator lisab veel ühe või rohkem vastusevariante vajutades nupul "Lisa uus vastusevariant".    
==> 7. [Valikvastustega küsimus] Administraator määrab kas vastuseks on võimalik valida üks või mitu valikuvarianti.    
==> 8. Administraator lisab (a) uue küsimuse ([UC-B-4](#use-case-uc-b-4-uuringusse-k%C3%BCsimuse-lisamine)) või (b) jätkab uuringu loomist ([UC-B-3](#use-case-uc-b-3-uue-uuringu-loomine)).    

## **Sündmused alternatiivstsenaariumite puhul**    

### **1a. Lisatud küsimust ei ole administraatoril vaja**       
==> 1. Administraator lisab küsimuse, aga seda pole uuringu seisukohast vaja.    
==> 2. Administraator vajutab nupul "Eemalda viimane küsimus".    
<== 3. Süsteem palub kinnitada küsimuse kustutamise    
==> 4. Administraator (a) kinnitab kustutamise või (b) katkestab kustutamise.     
<== 5a. Kui administraator kinnitas kustutamise, siis süsteem eemaldab viimase küsimuse uuringust.     
<== 5b. Kui administraator tühistas kustutamise, siis küsimus süsteem ei eemalda küsimust uuringust
    6. Jätkub eduka stsenaariumi punktist 2.    

### **5a. Valikvastustega küsimuse mõni vastusevariant on tühi**       
==> 1. Administraator jätab valikvastustega küsimuse puhul mõne vastusevariandi tühjaks.    
<== 2. Süsteem annab administraatorile teada, et mõni vastusevariantidest on tühi.    
==> 3. Administraator (a) sisestab vastusevariantide sisu või (b) eemaldab tühjad varianid.     
    4. Jätkub eduka stsenaariumi punktist 6.    

### **6a. Lisatud vastusevarianti ei ole vaja**       
==> 1. Administraator lisab valikvastustega küsimuse juurde variandi mida pole vaja.    
==> 2. Administraator vajutab küsimuse juures nupul "Eemalda viimane vastusevariant".    
<== 3. Süsteem eemaldab viimase variandi küsimuse juurest.    
    4. Jätkub eduka stsenaariumi punktist 7.    

### **8a. Küsimuse sisu pole määratud**       
==> 1. Administraator ei sisesta küsimuse sisu.    
<== 2. Süsteem annab administraatorile teada, et küsimuse sisu puudub.    
==> 3. Administraator sisestab küsimuse sisu.     
    4. Jätkub eduka stsenaariumi punktist 8.    

***

# Use Case UC-B-5: Uuringusse sündmuse lisamine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 3.iI.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator.      
 
### **Tegevuse eesmärk:**   
1. Lisada uuringusse sündmus.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Administraator on süsteemi sisse logitud.       
2. Administraator on alustanud uuringu loomist (st. paikneb uuringu loomise lehel).     

### **Järeltingimused:**    
1. Sündmus on uuringusse edukalt lisatud.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Administraator vajutab nupul "Lisa uus sündmus". [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu loomine #3 - Sündmused]      
<== 2. Süsteem loob uue küsimuse vormi.          
==> 3. Administraator sündmuse nime.      
==> 4. Administraator määrab sündmuse kontrollaja.      
==> 5. Administraator lisab (a) uue sündmuse ([UC-B-5](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-5-uuringusse-s%C3%BCndmuse-lisamine)) või (b) jätkab uuringu loomist ([UC-B-3](#use-case-uc-b-3-uue-uuringu-loomine)).    

## **Sündmused alternatiivstsenaariumite puhul**    

### **1a. Lisatud sündmust ei ole administraatoril vaja**       
==> 1. Administraator lisab küsimuse, aga seda pole uuringu seisukohast vaja.    
==> 2. Administraator vajutab küsimuse juures nupul "Kustuta sündmus".    
<== 3. Süsteem palub kinnitada sündmuse kustutamise    
==> 4. Administraator (a) kinnitab kustutamise või (b) katkestab kustutamise.     
<== 5a. Kui administraator kinnitas kustutamise, siis süsteem eemaldab sündmuse uuringust.     
<== 5b. Kui administraator tühistas kustutamise, siis küsimus süsteem ei eemalda sündmust uuringust
    6. Jätkub eduka stsenaariumi punktist 2.    

### **5a. Mõni kohustuslikest väljadest on täitmata**       
==> 1. Administraator jätab sammudel 3 või 4 mõne välja täitmata.    
<== 2. Süsteem annab administraatorile teada millised väljad on tühjad.    
==> 3. Administraator täidab nõutud väljad.      
    4. Jätkub eduka stsenaariumi punktist 5.  


***

# Use Case UC-B-6: Uuringu muutmine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 4.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator.      
 
### **Tegevuse eesmärk:**   
1. Muuta eelnevalt loodud uuringut.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Administraator on süsteemi sisse logitud.       
2. Administraator on loonud vähemalt ühe uuringu.     

### **Järeltingimused:**    
1. Uuring on edukalt muudetud.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Administraator vajutab uuringute lisist uuringule, mida ta soovib muuta. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringute list]      
<== 2. Süsteem avab antud uuringu detailse vaate. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu haldus]          
==> 3. Administraator vajutab nupul muuda.      
<== 4. Süsteem avab uuringu muutmise vormi, mis on eeltäidetud uuringu andmetega. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu muutmine]     
==> 5. Administraator muudab väärtusi, mis olid määratud uuringu loomisel (#use-case-uc-b-3-uue-uuringu-loomine)) sammudel 3-10.      
==> 6. [VALIKULINE] Administraator muudab küsimuste sisu.      
==> 7. [VALIKULINE] Administraator muudab valikvastuste sisu.      
==> 8. [VALIKULINE] Administraator muudab sündmuste nimed.      
==> 9. [VALIKULINE] Administraator muudab südmuste kontrollaega.      
==> 10. Administraator vajutab nupul "Salvesta muudatused".      
<== 11. Süsteem (a) kontrollib kas kohustuslikud väljad on täidetud ja (b) uuendab uuringu andmeid andmebaasis.      

## **Sündmused alternatiivstsenaariumite puhul**    

### **5a. Administraator proovib navigeerida teisele lehele enne muudatuste salvestamist**       
==> 1. Administraator muudab vähemalt ühe välja väärtust.    
==> 2. Administraator üritab uuringu muutmise lehelt teisele lehele navigeerida.    
<== 3. Süsteem (a) annab administraatorile teada, et tal on salvestamata muudatusi ning (b) küsib administraatorilt äranavigeerimise kohta kinnitust.     
==> 4. Administraator valib sobiva variandi.     
<== 5a. Kui administraator valib uuringu muutmise lehele jäämise jätkub uuringu muutmine punktikst, kus see jäi pooleli.     
<== 5b. Kui administraator valib uuringu muutmise lehelt äranavigeerimise, siis süsteem (a) katkestab uuringu muutmise ja (b) ei salvesta muudetud andmeid andmebaasi.   

### **6a. Uus küsimuse/valikvastuse/sündmuse sisu on tühi**       
==> 1. Administraator määrab uueks küsimuseks/valikvastuseks/sündmuseks tühisõne.    
<== 2. Süsteem annab administraatorile teada, milline väli on muudetud tühjaks.    
==> 3. Administraator sisestab vastavasse välja õige sisu.     
    4. Jätkub eduka stsenaariumi punktist 10.     

### Lisaks kehtivad järgmised alternatiivstsenaariumid uuringu loomise juurest:
[Uuringu lõppkuupäev on varasem kui uuringu alguskuupäev](#5a-uuringu-l%C3%B5ppkuup%C3%A4ev-on-varasem-kui-uuringu-alguskuup%C3%A4ev)       
[Uuringu algus- ja/või lõppkuupäev on varasem kui kuupäev uuringu loomise hetkel](#5b-uuringu-algus--jav%C3%B5i-l%C3%B5ppkuup%C3%A4ev-on-varasem-kui-kuup%C3%A4ev-uuringu-loomise-hetkel)       
[Määratud "piiksude" arv ei mahu lubatud ajavahemiku sisse ära (arvestades minimaalset aega "piiksude" vahel)](#6a-m%C3%A4%C3%A4ratud-piiksude-arv-ei-mahu-lubatud-ajavahemiku-sisse-%C3%A4ra-arvestades-minimaalset-aega-piiksude-vahel)       
[Uuringu edasilükkamine on lubatud, aga edasilükkamise aeg pole määratud.](#9a-uuringu-edasil%C3%BCkkamine-on-lubatud-aga-edasil%C3%BCkkamise-aeg-pole-m%C3%A4%C3%A4ratud)       


***

# Use Case UC-B-7: Uuringu kustutamine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 5.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator.      
 
### **Tegevuse eesmärk:**   
1. Kustutada eelnevalt loodud uuring.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Administraator on süsteemi sisse logitud.       
2. Administraator on loonud vähemalt ühe uuringu.     

### **Järeltingimused:**    
1. Uuring on edukalt kustutatud.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Administraator vajutab uuringute lisist uuringule, mida ta soovib muuta. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringute list]      
<== 2. Süsteem avab antud uuringu detailse vaate. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu haldus]          
==> 3. Administraator vajutab nupul kustuta.      
<== 3. Süsteem palub kinnitada küsimuse kustutamise.  [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu kustutamine]    
==> 4. Administraator (a) kinnitab kustutamise või (b) katkestab kustutamise.     
<== 5a. Kui administraator kinnitas kustutamise, siis süsteem (a) kustutab uuringu ning sellega seotud küsimuste ja sündmuste andmed andmebaasist ning (b) suunab administraatori uuringute listi juurde.     
<== 5b. Kui administraator tühistas kustutamise, siis küsimus süsteem ei eemalda uuringu ning sellega seotud küsimuste ja sündmuste andmeid andmebaasist.

## **Sündmused alternatiivstsenaariumite puhul**    

Puuduvad



***

# Use Case UC-B-8: Teisele administraatorile oma uuringule ligipääsu andmine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 6.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator.      
 
### **Tegevuse eesmärk:**   
1. Anda teisele administraatorile oma uuringule ligipääs.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Administraator on süsteemi sisse logitud.       
2. Administraator on loonud vähemalt ühe uuringu.     
3. Süsteemis on peale antud administraatori konto veel vähemalt üks konto.

### **Järeltingimused:**    
1. Teisel administraatoril on ligipääs esimese uuringule.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Administraator vajutab uuringute lisist uuringule, mille tulemusi ta soovib alla laadida. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringute list või Jagatud uuringud]      
<== 2. Süsteem avab antud uuringu detailse vaate. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu haldus või Uuringu haldus - Kasutajaga jagatud uuring]        
==> 3. Administraator sisestab alamosas "Uuringule ligipääs" otsikuvälja teise administraatori nime.        
<== 4. Sisestamise ajal kuvab süsteem otsingvälja all rippmenüüna otsinguga kattuvad nimed.      
==> 5. Administraator (a) kirjutab käsitsi nime lõpuni või (b) vajutab tulemuste rippmenüüs sobivale nimele.      
==> 6. Administraator vajutab nupul "Lisa"        
<== 7. Süsteem (a) leiab nime järgi andmebaasist konto identifikaatori ning (b) lisab selle põhjal uuringute ligipääsutabelisse kirje, mis annab antud kontole ligipääsu uuringule.     

## **Sündmused alternatiivstsenaariumite puhul**    

### **3a. Valitud kontol on juba ligipääs uuringule**       
<== 1. Rippmenüüsse ei teki antud kasutaja kohta vastet.       
<== 2. Nupul "Lisa" vajutamisel teavitab süsteem administraatorit, et vastaval kontol on ligipääs uuringule.      
==> 3. Administraator (a) sisestab uue nime või (b) katkestab tegevuse.      
<== 4a. Kui administraator sisestab uue nime, jätkub tegevus eduka stsenaariumi punktist 4.     
<== 4b. Kui administraator katkestab tegevuse, siis süsteem ei lisa ligipääsutabelisse ühtegi uut kirjet.      

### **3b. Otsingule ei vasta ühtegi kontot**       
<== 1. Rippmenüüsse ei teki ühtegi vastet.       
<== 2. Nupul "Lisa" vajutamisel teavitab süsteem administraatorit, et vastava nimega kontot ei leitud.      
==> 3. Administraator (a) sisestab sobiva nime või (b) katkestab tegevuse.      
<== 4a. Kui administraator sisestab uue nime, jätkub tegevus eduka stsenaariumi punktist 4.     
<== 4b. Kui administraator katkestab tegevuse, siis süsteem ei lisa ligipääsutabelisse ühtegi uut kirjet.      

### **7a. Administraator andis ligipääsu valele kontole**       
==> 1. Administraator annab ligipääsu kontole, millele ei taheta antud uuingule ligipääsu anda.       
==> 2. Administraator vajutab ligipääsunimekirjas vastava konto nime kõrval asuval nupul "Eemalda".      
==> 3. Administraator (a) kinnitab eemaldamise või (b) katkestab eemaldamise.     
<== 4a. Kui administraator kinnitas eemaldamise, siis süsteem kustutab andmebaasis ligipääsutabelist vastava konto ja uuringuga seonduva kirje.     
<== 4b. Kui administraator tühistas kustutamise, siis küsimus süsteem ei kustuta ligipääsutabelist vastavat kirjet.


***

# Use Case UC-B-9: Uuringu tulemuste alla laadimine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 7.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator.      
 
### **Tegevuse eesmärk:**   
1. Laadida alla uuringu tulemused.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Administraator on süsteemi sisse logitud.       
2. Administraator on loonud vähemalt ühe uuringu.     
3. Uuring on alanud. (St tegevuse teostamise kuupäev on hilisem kui uuringu alguskuupäev)

### **Järeltingimused:**    
1. Uuring tulemused on edukalt CSV-faili kujul alla laaditud.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Administraator vajutab uuringute lisist uuringule, mille tulemusi ta soovib alla laadida. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringute list või Jagatud uuringud]      
<== 2. Süsteem avab antud uuringu detailse vaate. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu haldus või Uuringu haldus - Kasutajaga jagatud uuring]        
==> 3. Administraator vajutab nupul "Lae tulemused alla CSV-failina".      
<== 3. Süsteem (a) teeb päringu andmebaasile antud uuringu tulemuste kohta, (b) loob andmete põhjal CSV-faili ning (c) annab administraatorile ligipääsu antud failile.    
==> 4. Administraator salvestab faili.

## **Sündmused alternatiivstsenaariumite puhul**    

### **3a. Uuringul pole ühtegi vastust**       
<== 1. Süsteem teavitab administraatorit, et antud uuringule pole laekunud vastuseid.    
    2. Tegevus katkestatakse.    


***

# Use Case UC-B-10: Piiratud ligipääsuga uuringusse osalejate lisamine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 8.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator.      
 
### **Tegevuse eesmärk:**   
1. Lisada e-maili aadressi põhjal piiratud ligipääsuga uuringusse osaleja.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Administraator on süsteemi sisse logitud.       
2. Administraator on loonud vähemalt ühe uuringu.     
3. Uuring on piiratud ligipääsuga.

### **Järeltingimused:**    
1. Osaleja on uuringusse lisatud.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Administraator vajutab uuringute lisist uuringule, mille tulemusi ta soovib alla laadida. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringute list või Jagatud uuringud]      
<== 2. Süsteem avab antud uuringu detailse vaate. [[Mockup](https://app.moqups.com/ever.kalle@gmail.com/SvCL1pgwdw/view) -> Pages -> Uuringu haldus või Uuringu haldus - Kasutajaga jagatud uuring]        
==> 3. Administraator sisestab alamosas "Uuringus osalejad" otsikuvälja lisatava osaleja e-maili aadressi.        
<== 4. Sisestamise ajal kuvab süsteem otsingvälja all rippmenüüna otsinguga kattuvad e-maili aadressid.      
==> 5. Administraator (a) kirjutab käsitsi aadressi lõpuni või (b) vajutab tulemuste rippmenüüs sobivale aadressile.      
==> 6. Administraator vajutab nupul "Lisa"        
<== 7. Süsteem (a) leiab e-maili aadressi järgi andmebaasist konto identifikaatori ning (b) lisab selle põhjal uuringtes osalejate tabelisse kirje.     

## **Sündmused alternatiivstsenaariumite puhul**    

### **3a. Valitud konto on juba uuringus osaleja**       
<== 1. Rippmenüüsse ei teki antud kasutaja kohta vastet.       
<== 2. Nupul "Lisa" vajutamisel teavitab süsteem administraatorit, et vastava e-maili aadressiga isik juba osaleb uuringus.      
==> 3. Administraator (a) sisestab uue e-maili aadressi või (b) katkestab tegevuse.      
<== 4a. Kui administraator sisestab uue e-maili aadressi , jätkub tegevus eduka stsenaariumi punktist 4.     
<== 4b. Kui administraator katkestab tegevuse, siis süsteem ei lisa uuringtes osalejate tabelisse ühtegi uut kirjet.      

### **3b. Otsingule ei vasta ühtegi kontot**       
<== 1. Rippmenüüsse ei teki ühtegi vastet.       
<== 2. Nupul "Lisa" vajutamisel teavitab süsteem administraatorit, et vastava e-maili aadressiga kontot ei leitud.      
==> 3. Administraator (a) sisestab sobiva e-maili aadressi või (b) katkestab tegevuse.      
<== 4a. Kui administraator sisestab uue e-maili aadressi, jätkub tegevus eduka stsenaariumi punktist 4.     
<== 4b. Kui administraator katkestab tegevuse, siis süsteem ei lisa uuringtes osalejate tabelisse ühtegi uut kirjet.      

### **7a. Administraator lisas uuringusse vale osaleja**       
==> 1. Administraator lisab uuringusse osaleja, kes tegelikult ei peaks uuringus osalema.       
==> 2. Administraator vajutab osalejate nimekirjas vastava konto e-maili aadressi kõrval asuval nupul "Eemalda".      
==> 3. Administraator (a) kinnitab eemaldamise või (b) katkestab eemaldamise.     
<== 4a. Kui administraator kinnitas eemaldamise, siis süsteem kustutab andmebaasis uuringutes osalejate tabelist vastava konto ja uuringuga seonduva kirje.     
<== 4b. Kui administraator tühistas kustutamise, siis küsimus süsteem ei kustuta uuringutes osalejate tabelist vastavat kirjet.




***

# Use Case UC-B-11: Aktiivsete avalike uuringute nimekirja tagastamine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 9.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Androidi rakendus.      
 
### **Tegevuse eesmärk:**   
1. Saada aktiivsete avalike uuringute nimekiri.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. -

### **Järeltingimused:**    
1. Aktiivsete avalike uuringute nimekiri on tagastastatud JSON kujul.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Androidi rakendus teeb back-endi päringu aktiivsete avalike uuringute kohta.      
<== 2. Süsteem (a) teeb päringu andembaasi aktiivsete avalike uuringute kohta, (b) töötleb andmed JSON kujule ning (c) tagastab JSON kujul andmed.          

## **Sündmused alternatiivstsenaariumite puhul**    

### **2a. Andmebaasis pole ühtegi avalikku aktiivset uuringut**  
<== 1. Süsteem tagastab tühja JSON faili



***

# Use Case UC-B-12: Kindla uuringu andmete tagastamine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 10.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Androidi rakendus.      
 
### **Tegevuse eesmärk:**   
1. Saada kindla uuringu andmed, küsimused ja sündmused.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Androidi rakendus on teinud eelnevalt päringu aktiivsete uuringute kohta ([UC-B-11](#use-case-uc-b-11-aktiivsete-avalike-uuringute-nimekirja-tagastamine))

### **Järeltingimused:**    
1. Uuringu andmed, küsimused ja sündmused on tagastatud JSON kujul.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Androidi rakendus teeb back-endi päringu kindla uuringu kohta.      
<== 2. Süsteem (a) teeb päringu andembaasi uuringu andmete, küsimuste ja sündmuste kohta, (b) töötleb andmed JSON kujule ning (c) tagastab JSON kujul andmed.          

## **Sündmused alternatiivstsenaariumite puhul**    

### **2a. Vastavat uuringut ei eksisteeri**  
<== 1. Süsteem tagastab tühja JSON faili





***

# Use Case UC-B-13: Küsimustike vastuste vastuvõtt      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 11.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Androidi rakendus.      
 
### **Tegevuse eesmärk:**   
1. Võtta vastu ja salvestada küsimustiku vastused.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Androidi rakenduses on küsimustike vastuseid, mida pole back-endi saadetud

### **Järeltingimused:**    
1. Küsimustiku vastused on salvestatud andmebaasi.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Androidi rakendus teeb back-endi POST päringu, mis sisaldab küsimustiku vastuseid ning uuringu identifikaatorit.      
<== 2. Süsteem (a) võtab andmed vastu, (b) salvestab vastused andmebaasi ning (c) saadab tagasi kinnituse, et andmed on salvestatud.          
==> 3. Kui androidi rakendus on saanud back-endist positiivse vastuse, siis kustutatab seadme mälust saadetud andmed.

## **Sündmused alternatiivstsenaariumite puhul**    

### **2a. Andmed saabuvad vigasel kujul**  
<== 1. Süsteem (a) tuvastab, et andmed pole täielikud ning (c) saadab vastuseks, et andmete vastuvõtt ebaõnnestus.
==> 2. Peale negatiivse vastuse saamist Androidi rakendus ei kustuta vastuseid seadme mälust, ning proovib andmed uuesti edastada.



***

# Use Case UC-B-14: Sündmuste tulemuste vastuvõtt      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 10.   

### **Tegevust sooritav(ad) isik(ud):**    
1. Androidi rakendus.      
 
### **Tegevuse eesmärk:**   
1. Võtta vastu ja salvestada sündmuse tulemused.      

### **Osalevad süsteemid**  
-        

### **Eeltingimused:**    
1. Androidi rakenduses on sündmuste tulemusi, mida pole back-endi saadetud

### **Järeltingimused:**    
1. Sündmuse tulemused on salvestatud andmebaasi.     

## **Sündmused eduka stsenaariumi puhul**    

==> 1. Androidi rakendus teeb back-endi POST päringu, mis sisaldab sündmuse tulemusi ning uuringu identifikaatorit.      
<== 2. Süsteem (a) võtab andmed vastu, (b) salvestab vastused andmebaasi ning (c) saadab tagasi kinnituse, et andmed on salvestatud.        
==> 3. Kui androidi rakendus on saanud back-endist positiivse vastuse, siis kustutatab seadme mälust saadetud andmed.  

## **Sündmused alternatiivstsenaariumite puhul**    

### **2a. Andmed saabuvad vigasel kujul**  
<== 1. Süsteem (a) tuvastab, et andmed pole täielikud ning (c) saadab vastuseks, et andmete vastuvõtt ebaõnnestus.
==> 2. Peale negatiivse vastuse saamist Androidi rakendus ei kustuta vastuseid seadme mälust, ning proovib andmed uuesti edastada.