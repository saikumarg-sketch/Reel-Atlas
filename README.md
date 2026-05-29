# Reel Atlas

Film incentive intelligence — a working reference of national and regional
film-production incentives (rates, eligibility, payout timing, required documentation)
with per-jurisdiction location-scout reference frames.

## Files
- `index.html` — main app (budget pre-screener in INR / ₹ Crore)
- `film_incentives_prototype.html` — same app, budget pre-screener in USD
- `logo-mark.png` — globe emblem, transparent background (used in the header)
- `logo.png` — full transparent "Reel Atlas" lockup (for splash / light surfaces)

## Branding
The header shows the `logo-mark.png` emblem next to the "Reel Atlas" wordmark.
Keep `logo-mark.png` in the same folder as the HTML. If it is missing, the header
falls back to the wordmark alone. Both PNGs were generated from the supplied
trademark with the white background made transparent so they sit cleanly on the
dark UI.

## Pre-Screener
The eligibility pre-screener ranks matching jurisdictions by headline rate. Each
result is now clickable — selecting one closes the screener and opens that
jurisdiction's full detail panel (rate, docs checklist, location scout).

## Location photos
Reference frames live in the `LOCATION_PHOTOS` map inside each HTML file, keyed by
jurisdiction id. Defaults use free Wikimedia Commons imagery; replace any entry with
your own scouted/licensed stills. Images that fail to load degrade to a labelled tile.
