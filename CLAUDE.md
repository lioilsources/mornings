# mornings

## Účel
Statická galerie ranních fotek (Pražský hrad, Hotel Interkontinental) v čistém HTML, vystavená přes GitHub Pages. Bez kódu, bez buildu, bez testů.

## Mapa
- `index.html` — přesměrování na `weekly.html`
- `weekly.html`, `weekly-1..3.html` — týdenní přehledy; `year.html`, `year-1..3.html` — celý rok (varianty L/P = pohledy na dvě místa)
- `output-weeks/` — JPG snímky (~650 souborů), na které stránky odkazují relativně

## Invarianty
- Stránky jsou vygenerované a ručně se needitují; odkazy mezi nimi jsou relativní (`output-weeks/../weekly-N.html`).
- Žádné skripty ani generátor v repu není, nástroj, který stránky vyrobil, je mimo repo.

## Kam dál
Nic dalšího; repo je archivní.
