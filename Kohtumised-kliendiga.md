**09.09.16** - 25 minutit

Kohtumisel käsitlesime järgmiseid teemasid:
* Uuringus osalejate tuvastamine androidi rakenduses
* Uuringutega liitumine
* Uute administraatorite kontode loomine
* Administraatorite ligipääs uuringutele ning ligipääsu andmine teistele kontodele
* Uuringu vastused - parim variant CSV-failina alla laadida
* Ühe uuringus osaleja vastuste edastuse tihedus serverisse
* Valikvastustega küsimused - nii ühe valikuga kui ka mitme valikuga
* Vastamise edasilükkamine - peaks olema vaikimisi lubatud, vaikimisi aeg 10-15 minutit
* Repositooriumi avalikkus
* Edasine kontakt, kohtumiste sagedus


***

**16.09.16** - 40 minutit

Kohtumisel käsitlesime järgmiseid teemasid:
* Käisime üle funktsionaalsed nõuded, arutasime nende osasid aspekte
* Uuringut luues saab looja valida kas tegu on n-ö avatud või kinnise uuringuga. St kasutaja saab vastavalt kas otse läbi Androidi rakenduse uuringuga liituda, või kutsub uuringu looja ise inimesi
* Kuidas ja millal GPS koordinaate salvestada, samuti teisi näitajaid
* Näitasime esimesi veebirakenduse ja androidi rakenduse mockup'e.
* Minimaalseks Androidi versiooniks peaks jääma 4.0.3 (IceCreamSandwich).
* Samuti tulid jutuks ideed, mida rakenduses veel olla võiks


***

**23.09.16** - 25 minutit

Kohtumisel käsitlesime järgmiseid teemasid:
* Näitasime back-endi mockup-e
* Näitasime selleks ajaks valminud Androidi rakenduse mockup-e
* Vaikimisi keel Androidi rakenduses - peaks olema sama mis kasutaja valitud keel seadmes
* Uuringute otsimisel peaks saama filtreerida uuringuid keele järgi - seega vaja lisada uuringu loomisel ka keele valik
* Piiksuvaba periood (uuringus osaleja poolt valitud) peaks olema üldine seade (st ei ole vaja iga uuringu jaoks eraldi seadistada)
* Kui piiksude arv ei mahu kasutaja määratud piiksuvabasse perioodi, siis teha nii palju piikse kui võimalik, hiljem oleks _nice-to-have_ kui rakendus saadaks siis vastamata jäänud piiksude kohta, et ei olnud võimalik piiksu esitada
* Uuringu muutmisel peaks olema võimalik muuta ainult sätteid, küsimuste ja sündmuste puhul saab ainult teksti muuta (st ei saa muuta küsimuse tüüpi, lisada/kustutada küsimusi ja sündmusi)
* Teisele administraatorile saab uuringule ligipääsu anda **ainult** uuringu looja
* Oleks _nice-to-have_ kui saaks uuringutest koopia teha ja neid koopiaid muuta, näiteks selleks et teha sama uuring erinevas keeles



***

**30.09.16** - 15 minutit

Kohtumisel käsitlesime järgmiseid teemasid:
* Näitasime valminud back-endi ja Androidi rakenduse funktsionaalsusi
* Uuringus osalemise perioodi peaks saama määrata ka päevades (praegu määratud nädalates)
* Kui kasutaja keeldub mingil korral küsimustikule vastamisest, siis peaks selle korra kohta vastuste asemel märgitud, et kasutaja keeldus vastamisest
* Iga kord kui esitataksse küsimustik, peab rakendus esitama samad küsimused - st. ei võeta alamhulka vms.
* Kui kasutaja lükkab vastamise edasi, siis peaks kogu selle edasilükkamise perioodi jooksul olema võimalik kasutajal alustada küsimustikule vastamist. (st. kasutaja ei pea ootama edasilükkamise aja lõppu, millal antakse kasutajale uus märguanne).



***

**21.10.16** - 15 minutit

Kohtumisel käsitlesime järgmiseid teemasid:
* Näitasime valminud back-endi ja Androidi rakenduse funktsionaalsusi
* Sündmuse lõpetamist peaks saama teha ka rakenduse seest (st mitte ainult notification-i juurest).

***

**04.11.16** - 25 minutit

Kohtumisel käsitlesime järgmiseid teemasid:
* Näitasime valminud back-endi ja Androidi rakenduse funktsionaalsusi
* Sündmuse puhul ei peaks salvestama kestvust, vaid algus- ja lõppaega
* Uuringu muutmisel peaks olema võimalik kõike muuta kui uuring pole veel alanud. Vastasel juhul küsimusi/sündmusi lisada ei saa
* Korraga peaks saama käivitada ühe sündmuse uuringust. (Erinevatest uuringutest võivad aga sündmused korraga toimuda)
* Hilisem võimalik lisafunktsionaalsus (mitte aine raames): kasutaja saab endale seada eesmärgid kujul "Jooksen nädalas 3 korda" ning rakendus tuletab seda meelde kasutajale.

***

**11.11.16** - 20 minutit

Kohtumisel käsitlesime järgmiseid teemasid:
* CSV-faili eraldaja võib jääda samaks, aga võiks korra r-ga testida, kas seal loodud csv-faili importimine töötab.
* Uuringuga taasühinemine võib olla lubatud. Kui uuring on kasutaja jaoks piiratud ajaga, siis peaks uuringu lõpp olema alati sõltuv esialgsest ühinemisajast (st kui uuringu kestvus kasutaja jaoks on 5 päeva, ning kasutaja lahkub uuringust teisel päeval ja pärast seda taasühineb kaks päeva pärast uuringust lahkumist, siis ta osaleb uuringus veel ainult ühe päeva)

***

**25.11.16** - 15 minutit

Kohtumisel käsitlesime järgmiseid teemasid:
* Näitasime uusi back-endi ja Androidi rakenduse funktsionaalsusi
* Uuringute andmete/uute privaatsete uuringute saamise jaoks võiks olla "My Studies" all nupp "Update"/"Refresh" vms

***

**03.12.16** - 35 minutit

Kohtumisel käsitlesime järgmiseid teemasid:
* Näitasime uusi back-endi ja Androidi rakenduse funktsionaalsusi
* Kasutajad peaks saama uuringutega ühineda juba enne uuringu algust, lihtsalt küsimusi ei esitata enne alguskuupäeva
* Muuta osalejate lisamise ja adminitega uuringu jagamise osa kohad, uuringu info peaks nende kohal asuma
* Uuringus osalejate ja adminitega jagamise panelid peaks olema peidetavad
* Hea oleks kui saaks palju osalejaid korraga lisada (eg komadega eraldatud e-mailid saaks mingisse tekstikasti _paste_-da ja kõik need lisataks osalejateks)
* Androidi rakendus võiks e-maili aadressi meelde jätta (st et see oleks uuesti sisse logimisel eeltäidetud)