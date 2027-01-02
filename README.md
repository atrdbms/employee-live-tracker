# ATR Employee Live Tracker

Live map and log of field staff locations for Amrabad Tiger Reserve, read from the Google Sheet "employee_liverecord".

- **Map:** street map, Google satellite, or satellite with labels.
- **Boundaries:** Range, Section, Beat and Compartment layers (`layers/*.geojson`, converted and simplified from the ATR KML files). Each staff ping is matched to the range, section, beat and compartment it falls in.
- **Live data:** the page first shows today and yesterday, then loads the rest of `Sheet1` (one month is kept). After that it asks every minute only for rows added at the bottom (`offset`), and reads everything again when old rows were deleted. Rows edited by hand in the sheet show after the page is reloaded. The sheet must be shared as "Anyone with the link can view" for this public site to read it.
- **Employee details:** designation, place of working and photo come from the ATR Employee Database (read only), matched on ID No or on name + designation. Cadre is the database's Designation and employment type is its Category. Someone not in the database shows the place chosen in the app (`Staff` tab). No mobile or EPF numbers are requested.
- **Retired officers:** a phone with "Stopped" under `Tracking` in the `Staff` tab (written by LiveRecord.gs) is left out of the map, lists and reports.
- **Patrol coverage:** patrolled area ÷ area of the person's own beat, section or range, as a percentage, for the chosen dates (last 30 days if none). It is an estimate: the reports are hourly, so a strip (100, 250 or 500 m on each side) is counted along the straight line between reports up to 2 hours and 5 km apart, and a circle around single reports.

## Hosting
GitHub Pages, from the `main` branch root. No build step: `index.html` plus the `layers` folder.

## Updating boundaries
Replace a file in `layers/` with GeoJSON (WGS84). Keep the property names: `RANGE`, `SECTION`, `BEAT`, `COMP_NEW`.

## Sign-in
The page opens with a password screen. Only a salted SHA-256 hash of the password is stored in `index.html`.
This keeps casual visitors out, but it is not real security: the site is static and the sheet is read directly by the browser.
To change the password, compute `sha256("atr-tracker-v1:" + newPassword)` and replace `PASS_HASH` in `index.html`.
