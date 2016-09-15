# Use Case UC-B-1: Veebirakendusse rakendusse sisselogimine      


### **Seotud funktsionaalsed nõuded:**     
1. Back-endi funktsionaalne nõue 1   

### **Tegevust sooritav(ad) isik(ud):**    
1. Administraator      
 
### **Tegevuse eesmärk:**   
1. Logida rakendusse sisse.      

### **Participating Actors  
1. Androidil baseeruv nutitelefon. ??         

### **Eeltingimused:**    
1. Süsteemi andmebaasis on vähemalt üks kasutajakonto    
2. Administraator pole süsteemi sisse logitud
3. Administraator asub sisselogimise lehel        

### **Järeltingimused:**    
1. Administraator on edukalt tuvastatud ning süsteemi sisse logitud 
    

## **Sündmused eduka stsenaariumi puhul**    

<== 1. Süsteem küsib administraatori käest e-maili aadressi ja parooli     
==> 2. Administraator sisestab oma e-maili aadressi ja parooli     
<== 3. Süsteem (a) kontrollib et antud e-maili aadressi ja parooliga konto eksisteerib ja (b) logib kasutaja süsteemi sisse ning suunab avalehele  

## **Sündmused alternatiivstsenaariumite puhul**    

### **2a. Sisestatud e-maili aadress ja/või parool on valed**       
<== 1. Süsteem (a) tuvastab et antud e-maili aadressi ja parooliga kontot ei eksisteeri ning (b) annab sellest administraatorile teada.    
==> 2. Administraator sisestab õige õige e-maili aadressi ja parooli.     
    3. Jätkub eduka stsenaariumi punktist 3.     