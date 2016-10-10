# Projekti visioon

## Miks antud süsteemi luuakse?

Peamine eesmärk on võimaldada teadlastel teha uurimistööd. Lisaks sellele on võimalik, et antud süsteemi arendatakse edasi nutitelefoni- ja veebipõhiseks psühholoogilise- ja tervisenõustamise süsteemiks.

## Kes süsteemi kasutab?

**Veebirakendust** kasutavad teadlased

**Androidi rakendust** kasutavad uuringutes osalejad

## Mis tüüpi rakendusega on tegemist?

Tegemist on kahe rakendusega:

**Veebirakendus** võimaldab teadlastel koostada uuringuid, mis sisaldavad küsimustikku ning vajaduse korral ka sündmusi (eg jooksmine, magamine), mille aega on võimalik uuringus osalejal mõõta. Uuringu tulemused saab laadida alla CSV failina.

**Androidi rakendus** võimaldab uuringus osalejatel vastata uuringute küsimustele ning mõõta sündmuste aega

***

# Funktsionaalsed nõuded

### Terminoloogia:

"piiks" - Androidi rakendus kuvab uuringus osalejale teate, kus palutakse küsimustikule vastata, vastamine N minutit edasi lükata või hetkel mitte vastata

## Androidi rakendus
1. Kasutaja peab saama rakendusse sisse logida kasutades tuvastuseks e-maili aadressi ja parooli [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-Rakenduse-Use-Case'id#use-case-uc-a-1-androidi-rakendusse-sisselogimine) / [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/39)
2. Kasutaja peab saama uuringutega liituda (mitmega)  [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-2-uuringuga-liitumine) / [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/42)
  1. Kasutaja peab saama otsida uuringuid märksõna (nime mingi osa või terve nime) abil
  2. Kasutaja peab saama liituda sobiva(te) uuringu(te)ga
3. Kasutaja peab saama uuringutest lahkuda  [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-3-uuringust-lahkumine) / [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/35)
4. Kasutaja peab saama näha kõiki oma aktiivseid uuringuid  [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-4-aktiivsete-uuringute-vaatamine) / [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/29)
5. Kasutaja peab saama uue küsimuste sessiooni alguses märguande  [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-5-k%C3%BCsimuste-sessiooni-algus)
  1. Märku andmine peab toimuma alarmiga 
  2. Kasutaja peab saama valida "ok" ja "refuse" vahel. Lisaks võib olla ka valik "postpone"
    1. Valides "ok" nõustub kasutaja küsimustele vastama ning küsimuste küsimine peab pihta hakkama  [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-6-k%C3%BCsimuste-sessioon-k%C3%BCsimustele-vastamine) / [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/19)
    2. Valides "refuse" keeldub kasutaja küsimustele vastamast ning rakendus ei tohi küsimusi kasutajale esitada [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/25)
    3. Valides "postpone" lükkab kasutaja küsimustele vastamise N minutit edasi ning küsimuste küsimine peab algama N minuti pärast [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/20)
      1. Küsimuste edasilükkamise aeg peab sõltuma sellest, kuidas uuring on üles seatud
    4. Samuti peab kasutaja teadete ribasse ("Notification bar") ilmuma teade uue küsimustiku olemasolu kohta [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/15)
6. Kasutaja peab saama küsimustele vastata:  [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-6-k%C3%BCsimuste-sessioon-k%C3%BCsimustele-vastamine)
  1. Vabatekstiga [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/43)
  2. Valikvastustega [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/44)
7. Kasutajale peab olema võimalik esitada küsimusi kas suvalistel momentidel päeva jooksul või kindlaksmääratud aegadel
  1. See peab sõltuma sellest, kuidas uuring on üles seatud
8. Kui kasutaja võtab mingist uuringust osa, siis peab rakendus pidevalt töötama ning taaskäivituma peale seadme väljalülitamise järgset sisselülitamist [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/38)
9. Rakendus sulgub, kui kasutaja soovib viimase aktiivse uuringu lõpetada või kui viimane aktiivne uuring saab läbi
10. Ajutiselt peab rakendus andmed salvestama telefoni mällu [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/11)
  1. Andmed tuleb saata kas kord päevas või otsekohe peale andmete kogumist veebiserverile
    1. Andmed tuleks saata serverile turvaliselt (näiteks enkrüpteeritud kujul)
11. Kasutaja jaoks peab rakenduses olema "event" ikoon [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/41)
  1. Sellele ikoonile vajutades peab kasutaja saama valida "event" tüübi (näiteks jooksmine, jalutamine, ujumine jne) sõltuvalt sellest, kuidas uuring on üles seatud
    1. Peale "event"-i tüübi määramist peab kasutaja vajutama "Start"
      1. Nupule "Start" vajutamise aeg tuleb salvestada
    2. Teadete ribasse ("Notification bar") peab ilmuma kirje "active event" 
      1. Kirje juures peab olema ka nupp "Stop", millega saab "event"-i peatada
      2. "event"-i peatamisel tuleb "event"-i lõpuaeg salvestada
      3. Samuti peab uuringu ülesseadja saama seadistada kontroll alarmi, kui "event" on kestnud rohkem kui X aega (näiteks kasutaja on jooksnud juba 7 tundi, aga pole ikka veel seda "event"-i lõpetanud)
12. Kasutaja peab saama seadistada nn "piiksuvaba" perioodi, mille jooksul kasutajale ei saadeta teadete ribasse teateid ega käivitata ühtegi alarmi [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-8-piiksuvaba-perioodi-seadistamine / [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/36)
13. Kasutajal peab olema võimalik konfigureerida küsimustiku algust tähistavat alarmi [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-9-k%C3%BCsimustiku-algust-t%C3%A4histava-alarmi-muutmine) / [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/37)
  1. Kasutaja peab saama muuta alarmi helitugevust (ka hääletuks)
  2. Kasutajal peab olema võimalus valida endale sobiv alarm
    1. Lisaks helilistele alarmidele peab olema võimalik valida ka vibratsioon
14. Kasutajal peab olema võimalik valida teine keel (näiteks eesti, inglise, saksa) [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Android-rakenduse-use-case'id#use-case-uc-a-10-keele-valik) / [Issue] (https://github.com/everKalle/ExperienceSamplingApplication/issues/40)
15. Kasutaja nõustumisel peab rakendus kasutaja GPS-koordinaate salvestama


## Back-end (Veebirakendus)

1. Administraatoril peab olema võimalik rakendusse sisse logida kasutades tuvastuseks e-maili aadressi ja parooli [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(Veebirakenduse)-Use-Case'id#use-case-uc-b-1-veebirakendusse-rakendusse-sisselogimine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/12) 
2. Ülemkontol (Super-administraatoril) peab olema võimalik luua uusi kontosid [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-2-uue-adminstraatori-konto-loomine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/24) 
3. Administraatoril peab olema võimalik luua uut uuringut [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(Veebirakenduse)-Use-Case'id#use-case-uc-b-3-uue-uuringu-loomine)  / [Issue1](https://github.com/everKalle/ExperienceSamplingApplication/issues/14) / [Issue2](https://github.com/everKalle/ExperienceSamplingApplication/issues/18) 
  1. Administraatoril peab olema võimalik lisada uuringusse järgmist tüüpi küsimusi: [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-4-uuringusse-k%C3%BCsimuse-lisamine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/16) 
    1. Valikvastusega küsimused:
    2. Vabateksti küsimused
    3. Järgnevad tüübid pole prioriteet, aga on _nice-to-have_: [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/34) 
      1. Valikvastustega küsimus, kus vastusevariandid on pildid
      2. Küsimus mille vastuseks esitatakse pilt
      3. Küsimus mille vastuseks esitatakse helilindistus
  2. Administraatoril peab olema võimalik lisada uuringusse nö "custom event"-e - tegevused, mille aega mõõdetakse (näiteks magamine, jooksmine) [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-5-uuringusse-s%C3%BCndmuse-lisamine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/17) 
4. Administraatoril peab olema võimalik oma uuringuid muuta [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-6-uuringu-muutmine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/22) 
5. Administraatoril peab olema võimalik oma uuringuid kustutada [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-7-uuringu-kustutamine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/23) 
6. Administraatoril peab olema võimalik anda teis(te)le administraatori(de)le ligipääs oma uuringule [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-8-teisele-administraatorile-oma-uuringule-ligip%C3%A4%C3%A4su-andmine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/26) 
7. Administraatoril peab olema võimalik laadida uuringu tulemused alla CSV failina [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-9-uuringu-tulemuste-alla-laadimine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/27) 
8. Administraatoril peab olema võimalik lisada piiratud ligipääsuga uuringu(te)sse osalejaid e-maili aadressi abil [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-10-piiratud-ligip%C3%A4%C3%A4suga-uuringusse-osalejate-lisamine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/28) 
9. Rakendus peab lubama teha päringu mis tagastab aktiivsete avalike uuringute nimekirja [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-11-aktiivsete-avalike-uuringute-nimekirja-tagastamine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/30) 
10. Rakendus peab lubama teha päringu kindla uuringu kohta, tagastades uuringu küsimused ja "custom event"-id [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-12-kindla-uuringu-andmete-tagastamine) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/31) 
11. Rakendus peab suutma vastu võtta küsimustike vastuseid [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-13-k%C3%BCsimustike-vastuste-vastuv%C3%B5tt) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/32) 
12. Rakendus peab suutma vastu võtta sündmuste tulemusi [Use Case](https://github.com/everKalle/ExperienceSamplingApplication/wiki/Back-end'i-(veebirakenduse)-use-case'id#use-case-uc-b-14-s%C3%BCndmuste-tulemuste-vastuv%C3%B5tt) / [Issue](https://github.com/everKalle/ExperienceSamplingApplication/issues/33) 