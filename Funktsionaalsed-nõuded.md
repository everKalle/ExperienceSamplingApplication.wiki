### Terminoloogia:

"piiks" - Androidi rakendus kuvab uuringus osalejale teate, kus palutakse küsimustikule vastata, vastamine N minutit edasi lükata või hetkel mitte vastata

## Androidi rakendus
1. Login
2. Kasutaja peab saama uuringutega liituda:
  1. Uuringute vaatesse navigeerimine
  2. Kasutaja peab saama filtreerida uuringuid:
    1. Märksõna abil
      1. Süsteem peab tuvastama kõik uuringud, mille nimes esineb sisestaud märksõna
    2. Kategooriate abil
    3. Kuupäevade abil
      1. Peab olema võimalik valida filtreerimiseks nii uuringu alguse kuupäev, lõpukuupäev kui ka ajavahemik (nt 01.01.2017 - 05.01.2017)
  2. Liituda sobiva(te) uuringu(te)ga
3. Rakendus peab kasutajale märku andma uue küsimuste sessiooni ehk uue sündmuse algusest
  1. Märku andmine peab toimuma alarmiga
    1. Alarmi peab kasutaja saama konfigureerida
      1. Kasutaja peab saama muuta alarmi helitugevust (ka hääletuks)
      2. Kasutajal peab olema võimalus valida endale sobiv alarm
        1. Lisaks helilistele alarmidele peab olema võimalik valida ka vibratsioon
  2. Kasutaja peab saama valida "ok" ja "refuse" vahel. Lisaks võib olla ka valik "postpone"
    1. Valides "ok" nõustub kasutaja küsimustele vastama ning küsimuste küsimine peab pihta hakkama
    2. Valides "refuse" keeldub kasutaja küsimustele vastamast ning rakendus ei tohi küsimusi kasutajale esitada
    3. Valides "postpone" lükkab kasutaja küsimustele vastamise N minutit edasi ning küsimuste küsimine peab algama N minuti pärast
      1. Küsimuste edasilükkamise aeg peab sõltuma sellest, kuidas uuring on üles seatud
4. Kasutaja peab saama seadistada nn "piiksuvaba" perioodi, mille jooksul kasutajat ei tüüdata
4. Rakendust peab olema võimalik seadistada küsimusi esitama kas suvalistel momentidel päeva jooksul või kindlaksmääratud aegadel
  1. See peab sõltuma sellest, kuidas uuring on üles seatud
5. Kui kasutaja võtab mingist uuringust osa, siis peab rakendus pidevalt töötama ning taaskäivituma peale seadme väljalülitamise järgset sisselülitamist
6. Rakendus sulgub, kui kasutaja soovib uuringu lõpetada või kui uuring saab läbi
7. Ajutiselt peab rakendus andmed salvestama telefoni mällu
  1. Andmed tuleb saata kas kord päevas või otsekohe peale andmete kogumist veebiserverile

## Back-end (Veebirakendus)

1. Login
2. Ülemkontol peab olema võimalik luua uusi kontosid
3. Uue uuringu loomine:
  1. Määrata uuringu algus ja lõppkuupäev
  2. Määrata uuringu kestvus uuringus osaleja jaoks
  3. Määrata "piiksude" arv päevas
  4. Määrata minimaalne aeg kahe "piiksu" vahel
  5. Määrata ajavahemik millal "piiksud" võivad toimuda (eg. 08:00 - 21:00)
  6. Määrata vastamise edasilükkamise aeg minutites
  7. Keelata vastamise edasilükkamine
  8. Lisada uuringusse küsimusi:
    1. Määrata küsimus.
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
4. Anda teis(te)le konto(de)le ligipääs oma uuringule
5. Laadida uuringu vastused alla CSV-failina
6. Lubab teha päringu mis tagastab aktiivsete uuringute nimekirja
7. Lubab teha päringu kindla uuringu kohta, tagastades uuringu küsimused ja "custom event"-id