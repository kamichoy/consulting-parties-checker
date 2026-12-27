# Indiana Consulting Parties Finder

A simple tool for looking up, by county, the contacts you need for historic preservation in Indiana:

- The Indiana Landmarks regional office (and staff) for that county (https://www.indianalandmarks.org/news/in-your-area/)
- Local preservation and historical organizations (https://www.indianalandmarks.org/resources/indiana-preservation-directory/ & https://indianahistory.org/across-indiana/hometown-resources/find-who-you-need-by-county/)
- Tribal contacts on file for that county (https://egis.hud.gov/tdat/)
- Each tribe's Tribal Historic Preservation Officer (THPO), shown as a cross-check against the TDAT contacts (https://members.nathpo.org/thpodirectory)

## Quick start (just want to use it)

It's live at **https://consultingpartieschecker.pages.dev** — just open that
link and pick a county from the dropdown. The three sections below will fill
in with whatever is on file for that county.

No install, no download needed. You can ignore everything below; it's only
needed if you want to run it locally or refresh the data.

### Running it locally instead

1. Download the whole project folder (it must include both
   **`public/index.html`** and **`public/data.js`** — `data.js` holds all the
   contact data and `index.html` won't work without it sitting right next to
   it).
2. Double-click **`public/index.html`**. It opens directly in your browser —
   no install, no server, no internet connection required (except to load the
   Tailwind CSS styling from a CDN).

## Updating the data (optional)

The contact data in `data.js` is pulled from live sources (Indiana Landmarks,
Indiana Historical Society, the HUD Tribal Directory Assistance Tool, and the
NATHPO THPO Directory) and can go stale. To rebuild it:

1. Install [Node.js](https://nodejs.org/) if you don't already have it.
2. In the project folder, install dependencies:
   ```
   npm install
   ```
3. Run the build script:
   ```
   node build-data.js
   ```
   This re-scrapes all 92 counties and overwrites `data.js`. It takes a few
   minutes and prints progress per county. If any request still fails after
   retries, `data.js` is left untouched; just run it again later. The same
   happens if a source suddenly returns far fewer listings than usual, which
   normally means the site was redesigned and the script needs an update.

   NATHPO lists tribes under different names than TDAT, so the mapping lives
   in `NATHPO_PAGES` at the top of `build-data.js`. If the build prints
   `WARNING: "<tribe>" is new in TDAT`, add that tribe's NATHPO page there
   (or `null` if it has no THPO).
4. Refresh `public/index.html` in your browser to see the updated data.

### Correcting a contact by hand

`public/data.js` is generated — don't hand-edit it, since the next rebuild
will overwrite your changes. Put verified fixes in `corrections.json`, which
every rebuild applies on top of the scraped data:

```json
{
  "county": "jackson",
  "org": "Jackson County History Center",
  "corrected": "2026-12-07",
  "set": { "email": "new@example.org" },
  "replaces": { "email": "old@example.org" }
}
```

- `county` is the lowercase key used in `data.js` (e.g. `st-joseph`), and `org`
  is the organization's name as shown on the page.
- `set` lists only the fields to change: `lines` (the whole list of
  name/address/phone lines), `email`, `website` or `sources`.
- `replaces` (optional) is what the source said at the time. If the source
  later says something else, the build prints `CHECK:` so you can look again.
- `corrected` is the date of the fix, for your own reference.

To apply corrections without re-scraping, run:

```
node build-data.js --corrections-only
```

If an entry doesn't match any organization, the build stops and names it.

If you've pushed the rebuilt `public/data.js` to GitHub, the live site at
https://consultingpartieschecker.pages.dev picks it up automatically (it's
deployed from the `public/` folder via Cloudflare Pages).

## Files

| File | Purpose |
|---|---|
| `public/index.html` | The tool itself — this is what's deployed and what you'd open in a browser |
| `public/data.js` | Generated contact data that `index.html` reads |
| `corrections.json` | Hand-verified fixes applied on top of the scraped data |
| `build-data.js` | Node script that regenerates `data.js` from live sources |
| `package.json` | Dependencies needed to run `build-data.js` (`axios`, `cheerio`) |
