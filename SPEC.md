# Apartment scorer: spec

> Simplified 2026-12-23 after the first build: six one-tap viewing marks (including gut feeling), everything else optional, score out of 10 in half points, city taken from the first address. The code wins where this differs.

Build ONE self-contained file, `index.html` (vanilla JS/CSS, no libraries, CDNs, fonts or trackers). Used on a phone while viewing flats to rent in Italy, by a non-technical person. English UI, plain friendly copy, sentence case. No login, no server: state in localStorage (try/catch; tell the user if saving fails).

## Flow
1. Setup (editable later): city (looked up; its point = city centre), optional "place you go most" (work/university address), optional monthly budget EUR.
2. Flat list ranked by total score /100, with score, rent, "x of y marked", dealbreaker flag. Empty state invites adding the first flat.
3. Add flat: address (required), nickname, rent, extra monthly costs, size m2, listing link, energy class (A4..G/unknown). "Look up address" shows up to 5 matches to choose from; the user must pick one. After picking, show an OpenStreetMap link to check the pin. Allow skipping the lookup; location rows then stay unmarked with manual marking available.
4. Flat page: automatic scores, manual scores, dealbreakers, notes. Edit, delete (with confirm), re-run location scoring.
5. Compare: table, flats as columns, criteria as rows, best in each row marked not by colour alone.
6. Importance: each criterion 0 ignore /1 nice /2 important /3 essential. Sensible defaults.
7. Share: (a) copy link with all data compressed or base64url-encoded in the URL #hash; opening one ASKS before adding or replacing, never silently overwrites; (b) real .xlsx download (small built-in stored-ZIP OOXML writer, numbers as numbers, inline strings, sheets: Ranking, Scores, Rubric); (c) JSON backup/restore. Validate all imports.

## Scoring
Every score is 1..5. Total = 100 * sum(weight*(score-1)/4) / sum(weight) over MARKED criteria only; unmarked never counts as zero. Show how many are marked; label total "early score" if under 60% marked.
Every automatic score shows its evidence ("Nearest supermarket: Esselunga, about 4 min walk") and can be overridden by hand, with a reset to automatic.

Automatic (walking minutes = straight-line metres * 1.3 / 80, labelled "about"):
- City centre: <=10 min 5, <=20 4, <=35 3, <=50 2, else 1
- Your place (only if set): same bands
- Public transport: metro/tram/train station or stop <=5 min 5, <=10 4; bus stop <=5 min 3, <=10 2; else 1. Setting "Metro only": nearest metro (subway stations and entrances) in the supermarket bands, everything else ignored
- Supermarket: <=5 5, <=10 4, <=15 3, <=20 2, else 1
- Pharmacy: same as supermarket
- Cafes and restaurants within 500 m: >=20 5, >=10 4, >=5 3, >=1 2, 0 1
- Park: same as supermarket
- Street noise risk: start 5; -2 motorway/trunk/primary within 60 m, else -1 secondary within 60 m; -1 rail (not subway) within 100 m; -1 if >=3 bars/pubs/nightclubs within 100 m; min 1. Call it a risk to check at the viewing.
- Cost against budget (rent + extras): <=80% 5, <=90% 4, <=100% 3, <=115% 2, else 1
- Energy class: A* 5, B/C 4, D 3, E/F 2, G 1; unknown = unmarked

Manual, each with a one-line description for EVERY level 1..5 visible when choosing (this is the rubric): cleanliness, condition, kitchen, bathroom, natural light, space and layout, quiet inside, heating and cooling, damp and mould, furniture and appliances, building and security, phone signal and internet, landlord or agent.
Dealbreaker checks (yes / no / not asked; "no" flags the flat but does not change its score): written contract that will be registered; can register residency here; deposit is three months' rent or less; flat matched the listing. Not legal advice.

## Lookups (tested, CORS ok)
- Geocode: https://photon.komoot.io/api/?q=...&limit=5 (GeoJSON, coords [lon,lat]; do not send a lang param). Prefer countrycode IT; bias flats with &lat=&lon= of the city. Only on button press, never per keystroke.
- POIs: POST form field `data` (Overpass QL) to https://overpass-api.de/api/interpreter ; it sometimes times out. 30 s abort, one retry, then "Location scores couldn't load. Try again". NEVER turn a failure into a low score. An error `remark` in the JSON also counts as failure. One combined query per flat, `out center tags` for POIs; for nearby roads/rail use small `around` queries tagged distinctly. Parks are polygons: use distance to nearest geometry, not centre. Cache results in the flat.
- Escape all third-party text (textContent); listing links http/https only, rel=noopener noreferrer.
- Footer: "© OpenStreetMap contributors" linked to https://www.openstreetmap.org/copyright, and a note that addresses are sent to Photon and Overpass for lookup, and everything else stays on this device unless shared.

## Design
Subject: Italian flat hunting. Reference: enamel house-number plates (numero civico): white plate, cobalt edge, cobalt numerals. The ranked score IS the house-number plate, the one bold element; everything else quiet. Palette: plate white #FFFFFF, cool plaster #E9EEF2, cobalt #143C8C, ink #17223B, persiana green #2F6B4F for good, brick #A63D2F for warnings. System font stacks only; heavy condensed-feel numerals in plates. No all-caps labels, no gradients, no emoji, no identical shadowed cards, no arrows in button text. Mobile first at 375 px, tap targets >=44 px, inputs >=16px font, visible focus, aria labels, reduced motion, light scheme, <meta name="robots" content="noindex">.

## Code
Put pure scoring functions in one block and expose `window.__scorer` for tests. Only create index.html. Do not commit.
