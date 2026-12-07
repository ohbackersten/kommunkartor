# Kommunkartan

Ett enkelt verktyg för att göra koropletkartor (färgade kartor) av egen statistik för Sveriges kommuner, för hela riket eller ett län.

- Klistra in data från Excel (kommunnamn eller kommunkod + värde) eller skriv direkt i tabellen.
- Välj färgskala, klassindelning och hur saknade värden ska visas.
- Ladda ner kartan som PNG eller SVG.

Allt körs i webbläsaren. Inga data skickas någonstans, och inmatade värden sparas bara lokalt i användarens webbläsare.

## Publicera på GitHub Pages

1. Lägg filerna i ett repo (index.html i roten).
2. Settings → Pages → Deploy from a branch → `main` / root.

Sidan fungerar också om man öppnar `index.html` direkt från disken.

## Filer

- `index.html`: hela verktyget
- `kommuner.js`: kommungränser (TopoJSON) från SCB:s Digitala gränser (CC0, version 2026-02-25), med varje kommuns LA-region 2024 som attribut
- `lib/`: D3 v7 och topojson-client (ISC-licens)
