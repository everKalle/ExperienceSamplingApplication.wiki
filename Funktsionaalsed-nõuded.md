Terminoloogia:
"piiks" - Androidi rakendus kuvab uuringus osalejale teate, kus palutakse küsimustikule vastata, vastamine N minutit edasi lükata või hetkel mitte vastata

## Androidi rakendus

//TODO

## Back-end (Veebirakendus)

1. Login
2. Ülemkontol peab olema võimalik luua uusi kontosid
3. Uue uuringu loomine:
	3.1. Määrata uuringu algus ja lõppkuupäev
	3.2. Määrata uuringu kestvus uuringus osaleja jaoks
	3.3. Määrata "piiksude" arv päevas
	3.4. Määrata minimaalne aeg kahe "piiksu" vahel
	3.5. Määrata ajavahemik millal "piiksud" võivad toimuda (eg. 08:00 - 21:00)
	3.6. Määrata vastamise edasilükkamise aeg minutites
	3.7. Keelata vastamise edasilükkamine
	3.8. Lisada uuringusse küsimusi:
		3.8.1. Määrata küsimus.
		3.8.2. Järgnevad küsimuste tüübid peavad olema võimalikud:
			3.8.2.1. Valikvastusega küsimused:
				3.8.2.1.1. Peab olema võimalik määrata, et võimalik on valida mitu vastust
			3.8.2.2. Vabateksti küsimused
			3.8.2.3. Järgnevad tüübid pole prioriteet, aga on nö nice-to-have:
				3.8.2.3.1. Valikvastustega küsimus, kus vastusevariandid on pildid
				3.8.2.3.2. Küsimus mille vastuseks esitatakse pilt
				3.8.2.3.3. Küsimus mille vastuseks esitatakse helilindistus
	3.9. Lisada uuringusse nö "custom event"-e - tegevused, mille aega mõõdetakse (näiteks magamine, jooksmine):
		3.9.1. Määrata "custom event"-i nimi
		3.9.2. Määrata kontrollaeg _//TODO: vajab selgitust_
4. Anda teis(te)le konto(de)le ligipääs oma uuringule
5. Laadida uuringu vastused alla CSV-failina