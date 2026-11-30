# ATR Employee Live Tracker

Live map and log of field staff locations for Amrabad Tiger Reserve, read from the Google Sheet "employee_liverecord".

- **Map:** street map, Google satellite, or satellite with labels.
- **Boundaries:** Range, Section, Beat and Compartment layers (`layers/*.geojson`, converted and simplified from the ATR KML files). Each staff ping is matched to the range, section, beat and compartment it falls in.
- **Live data:** the page reads `Sheet1` of the sheet every minute. The sheet must be shared as "Anyone with the link can view" for this public site to read it.

## Hosting
GitHub Pages, from the `main` branch root. No build step: `index.html` plus the `layers` folder.

## Updating boundaries
Replace a file in `layers/` with GeoJSON (WGS84). Keep the property names: `RANGE`, `SECTION`, `BEAT`, `COMP_NEW`.

## Sign-in
The page opens with a password screen. Only a salted SHA-256 hash of the password is stored in `index.html`.
This keeps casual visitors out, but it is not real security: the site is static and the sheet is read directly by the browser.
To change the password, compute `sha256("atr-tracker-v1:" + newPassword)` and replace `PASS_HASH` in `index.html`.
