# Projekti visioon

## Miks antud süsteemi luuakse?

Peamine eesmärk on võimaldada teadlastel teha uurimistööd. Lisaks sellele on võimalik, et antud süsteemi arendatakse edasi nutitelefoni- ja veebipõhiseks psühholoogilise- ja tervisenõustamise süsteemiks.

## Kes süsteemi kasutab?

**Veebirakendust** kasutavad teadlased

**Androidi rakendust** kasutavad uuringutes osalejad

## Mis tüüpi rakendusega on tegemist?

Tegemist on kahe rakendusega:

**Veebirakendus** võimaldab teadlastel koostada uuringuid ning hiljem nende vastused CSV failina alla laadida

**Androidi rakendus** võimaldab uuringus osalejatel vastata uuringute küsimustele

***

# Funktsionaalsed nõuded

### Terminoloogia:

"piiks" - Androidi rakendus kuvab uuringus osalejale teate, kus palutakse küsimustikule vastata, vastamine N minutit edasi lükata või hetkel mitte vastata

## Androidi rakendus
1. Kasutajal peab olema rakendusse sisse logida kasutades tuvastuseks e-maili aadressi ja parooli [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-Rakenduse-Use-Case'id#use-case-uc-a-1-androidi-rakendusse-sisselogimine)
2. Kasutaja peab saama uuringutega liituda (mitmega):
  1. Kasutaja peab saama filtreerida uuringuid:
    1. Märksõna abil
    2. Kuupäevade abil
      1. Kasutajal peab olema võimalik valida filtreerimiseks nii uuringu alguse kuupäev, lõpukuupäev kui ka ajavahemik (nt 01.01.2017 - 05.01.2017)
  2. Kasutaja peab saama iituda sobiva(te) uuringu(te)ga
3. Kasutaja peab saama uue küsimuste sessiooni alguses märguande
  1. Märku andmine peab toimuma alarmiga
  2. Kasutaja peab saama valida "ok" ja "refuse" vahel. Lisaks võib olla ka valik "postpone"
    1. Valides "ok" nõustub kasutaja küsimustele vastama ning küsimuste küsimine peab pihta hakkama
    2. Valides "refuse" keeldub kasutaja küsimustele vastamast ning rakendus ei tohi küsimusi kasutajale esitada
    3. Valides "postpone" lükkab kasutaja küsimustele vastamise N minutit edasi ning küsimuste küsimine peab algama N minuti pärast
      1. Küsimuste edasilükkamise aeg peab sõltuma sellest, kuidas uuring on üles seatud
4. Kasutaja peab saama seadistada nn "piiksuvaba" perioodi, mille jooksul kasutajat ei tüüdata
5. Rakendust peab olema võimalik seadistada küsimusi esitama kas suvalistel momentidel päeva jooksul või kindlaksmääratud aegadel
  1. See peab sõltuma sellest, kuidas uuring on üles seatud
6. Kui kasutaja võtab mingist uuringust osa, siis peab rakendus pidevalt töötama ning taaskäivituma peale seadme väljalülitamise järgset sisselülitamist
7. Rakendus sulgub, kui kasutaja soovib uuringu lõpetada või kui uuring saab läbi
8. Ajutiselt peab rakendus andmed salvestama telefoni mällu
  1. Andmed tuleb saata kas kord päevas või otsekohe peale andmete kogumist veebiserverile
    1. Andmed tuleks saata serverile turvaliselt (näiteks enkrüpteeritud kujul)
9. Rakenduses peab olema "event" ikoon
  1. Sellele ikoonile vajutades peab kasutaja saama valida "event" tüübi (näiteks jooksmine, jalutamine, ujumine jne) sõltuvalt sellest, kuidas uuring on üles seatud
    1. Peale "event"-i tüübi määramist peab kasutaja vajutama "Start"
      1. Nupule "Start" vajutamise aeg tuleb salvestada
    2. Teadete ribasse ("Notification bar") peab ilmuma kirje "active event"
      1. Kirje juures peab olema ka nupp "Stop", millega saab "event"-i peatada
      2. "event"-i peatamisel tuleb "event"-i lõpuaeg salvestada
      3. Samuti peab saama seadistada kontroll alarmi, kui "event" on kestnud rohkem kui X aega (näiteks kasutaja on jooksnud juba 7 tundi, aga pole ikka veel seda "event"-i lõpetanud)
10. Kasutajal peab olema võimalik konfigureerida küsimustiku algust tähistavat alarmi
  1. Kasutaja peab saama muuta alarmi helitugevust (ka hääletuks)
  2. Kasutajal peab olema võimalus valida endale sobiv alarm
    1. Lisaks helilistele alarmidele peab olema võimalik valida ka vibratsioon
11. Rakendus peaks salvestama GPS-koordinaate, kui kasutaja nõustub
12. Rakenduse peaks saama lisada erinevaid keele versioone (näiteks eesti, inglise, saksa)


## Back-end (Veebirakendus)

1. Administraatoril peab olema rakendusse sisse logida kasutades tuvastuseks e-maili aadressi ja parooli [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(Veebirakenduse)-Use-Case'id#use-case-uc-b-1-veebirakendusse-rakendusse-sisselogimine)
2. Ülemkontol (Super-administraatoril) peab olema võimalik luua uusi kontosid
3. Administraatoril peab olema võimalik luua uut uuringut, kusjuures uuringu loomisel peab olema võimalik:
  1. Määrata uuringu algus ja lõppkuupäev
  2. Määrata uuringu kestvus uuringus osaleja jaoks
  3. Määrata "piiksude" arv päevas
  4. Määrata minimaalne aeg kahe "piiksu" vahel
  5. Määrata ajavahemik millal "piiksud" võivad toimuda (eg. 08:00 - 21:00)
  6. Määrata vastamise edasilükkamise aeg minutites
  7. Keelata vastamise edasilükkamine
  8. Lisada uuringusse küsimusi:
    1. Määrata küsimuse sisu.
    2. Järgnevad küsimuste tüübid peavad olema võimalikud:
      1. Valikvastusega küsimused:
        1. Peab olema võimalik määrata, et võimalik on valida mitu vastust
      2. Vabateksti küsimused
      3. Järgnevad tüübid pole prioriteet, aga on nö nice-to-have:
        1. Valikvastustega küsimus, kus vastusevariandid on pildid
        2. Küsimus mille vastuseks esitatakse pilt
        3. Küsimus mille vastuseks esitatakse helilindistus
  9. Lisada uuringusse nö "custom event"-e - tegevused, mille aega mõõdetakse (näiteks magamine, jooksmine):
    1. Määrata "custom event"-i nimi
    2. Määrata kontrollaeg (kui sündmuse alustamisest on möödunud kontrollaeg, antakse kasutajale märku. Vajalik juhul kui uuringus osaleja unustab tegevuse lõpetada.)
4. Administraatoril peab olema võimalik anda teis(te)le administraatori(de)le ligipääs oma uuringule
5. Administraatoril peab olema võimalik laadida uuringu tulemused alla CSV failina
6. Rakendus peab lubama teha päringu mis tagastab aktiivsete uuringute nimekirja
7. Rakendus peab lubama teha päringu kindla uuringu kohta, tagastades uuringu küsimused ja "custom event"-id