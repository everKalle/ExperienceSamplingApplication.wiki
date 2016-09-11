### Terminoloogia:

"piiks" - Androidi rakendus kuvab uuringus osalejale teate, kus palutakse küsimustikule vastata, vastamine N minutit edasi lükata või hetkel mitte vastata

## Androidi rakendus

//TODO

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
    2. Määrata kontrollaeg _//TODO: vajab selgitust_
4. Anda teis(te)le konto(de)le ligipääs oma uuringule
5. Laadida uuringu vastused alla CSV-failina