# apartment-scorer

Phone-friendly scoring sheet for someone flat hunting in Italy. One self-contained file, `index.html`: no server, login or build step.

- **Filled in automatically:** walk to centre and regular place, transport, supermarket, pharmacy, cafes, parks, street noise risk (OpenStreetMap), cost against budget, energy class.
- **Marked by hand:** six one-tap marks at the viewing, plus notes. Seven more criteria and the contract checks sit under "More detail".
- **Data:** stays in the visitor's browser. Share link (data in the URL hash), Excel file with live totals, JSON backup.
- **Outside services:** Photon (addresses), Overpass `overpass-api.de` with `lz4.overpass-api.de` as fallback. Both are free and sometimes busy; a failure leaves rows unmarked, never low.
- **Rules and scoring bands:** `SPEC.md`. Where they differ, the code wins.
- **Live:** https://milo2407.github.io/apartment-scorer/ (GitHub Pages, `main` branch; a push updates it).
