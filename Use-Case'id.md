// Work in progress

## Use Case UC-A-1: Androidi rakendusse sisselogimine      


**Seotud funktsionaalsed nõuded:**     
1. Androidi rakenduse funktsionaalne nõue nr 1.     //parem viitamine teha   

**Tegevust sooritav(ad) isik(ud):**    
1. Uuringus osaleja või isik, kes soovib mõnest uuringust osa võtta.      
 
**Tegevuse eesmärk:**   
Logida rakendusse sisse.      

**Participating Actors - tõlge??:**     
1. Androidil baseeruv nutitelefon. ??         

**Eeltingimused:**    
1. Kasutajal on süsteemis vähemalt üks konto.    
2. Rakendus on avatud ning kasutajal on ees vaade e-maili- ja parooliväljaga.        

**Järeltingimused:**    
1. Kasutaja on enda e-maili ja parooliga edukalt sisse loginud.    
2. Kasutaja on suunatud rakenduse avalehele.     
    
# **Sündmused eduka stsenaariumi puhul:**    
**<== 1.** Rakendus küsib kasutaja käest e-maili aadressi ja parooli.    
**==> 2.** Kasutaja sisestab e-maili aadressi ja parooli.     
**==> 3.** Süsteem (a) kontrollib et antud e-maili aadressi ja parooliga konto eksisteerib ja (b) logib kasutaja süsteemi sisse ning suunab rakenduse avalehele.  

**Sündmused alternatiivstsenaariumi puhul:**    

**Alternatiivstsenaarium: Sisestatud e-maili aadress ja/või parool on valed: **     
**<== 1.** Süsteem (a) tuvastab et antud e-maili aadressi ja parooliga kontot ei eksisteeri ning (b) annab sellest kasutajale teada.    
**==> 2.** Kasutaja sisestab õige õige e-maili aadressi ja parooli.     
    3. Jätkub eduka stsenaariumi punktist 3.     