# Harada Grid — Decisions & Traits (review me)

A single-file web app for building and sharing a **Harada Method "Open Window 64"** goal chart.
Open `index.html` and you're running it — no build, no server, no accounts.

---

## What it does (feature list)

- **9×9 Open Window 64 grid**
  - Center cell = your **main goal** (dark).
  - 8 cells around it = your **8 themes** (red-outlined).
  - Each theme is **mirrored** into the center of one outer 3×3 block; the 8 cells around it = that theme's **actions**. 64 actions total.
  - Edit a theme once → both copies (center ring + block center) update live.
- **Click-to-focus editing (the headline interaction)**
  - Click any square → it **lifts above the grid** (raised z-index) and **expands into a centered card** via a **FLIP animation** (it literally grows out of the square it came from).
  - Rest of grid **dims + blurs**.
  - Card has two fields: **name** (short) + **description / notes** (long).
  - Click outside, press **Esc**, or hit **Done** → card **animates back down into its exact square**.
- **Auto-save** to `localStorage` — refresh and your chart is still there.
- **Share link** — packs the whole chart into the URL (`#c=...`), copies it to your clipboard. Anyone who opens it sees your chart **read-only** with a **"Make my own copy"** button.
- **Save image (PNG)** — renders the grid to a clean 1200px PNG for posting to followers.
- **New** — clears to a blank chart (with confirm).
- **Responsive** — grid scrolls on phones; the focus card becomes a full-width bottom sheet on small screens.

---

## Key decisions & why

| Decision | Why |
|---|---|
| **Single static `index.html`, vanilla JS, no framework, no build** | Scope is one screen. Hostable anywhere free, openable from a file, nothing to maintain. Fastest path to a thing you can test. |
| **No backend / no accounts** | Your explicit choice. The chart lives on-device; sharing travels *in the link*, so there's no server to run, pay for, or secure. |
| **Share state in the URL hash (Base64 of the JSON), not a database** | Zero infra. Your data never leaves your browser until you choose to share, and even then it's encoded in the link itself, not stored by anyone. |
| **No compression library** | Keeps the app 100% dependency-free and offline-capable. A fully-filled chart link is ~2.4k characters — fine for direct sharing. *Tradeoff:* a few platforms truncate long URLs; the **PNG export is the fallback** share path. If links prove too long in practice, dropping in LZ-string compression (~3KB) cuts them ~60% — noted as a future option. |
| **Hand-drawn PNG on `<canvas>`** (instead of an html-to-image library) | Self-contained, crisp, and I fully control how the shared image looks. No external dependency. |
| **FLIP technique for the expand/collapse** | Measures the square, then animates the card from that exact rect to center (and back). Smooth, GPU-friendly, no layout thrash. |
| **`localStorage` autosave, URL only touched on Share** | Address bar stays clean while you work; your progress survives refreshes/crashes. |
| **Themes stored once, rendered twice** | Matches the real Mandalart structure and guarantees the two copies can never drift. |

---

## Aesthetic traits

- **Clean minimal**, warm paper background, **one accent**: a restrained vermillion **seal red** (`#c0392b`) — a quiet nod to the method's Japanese origin without going full samurai theme.
- Type pairing: **Fraunces** (characterful display serif) for goal names/titles + **Hanken Grotesk** (refined sans) for UI — deliberately *not* Inter/Arial/system defaults.
- Each of the 8 blocks carries a barely-there hue tint (`hsl(theme*44 38% 97%)`) so the structure reads at a glance without shouting.
- Main goal is solid ink; themes are red-outlined; empty squares show a faint `+`.

---

## Data model (the whole thing)

```js
{
  title:   "…",                       // chart title / author line
  core:    { name, desc },            // main goal — grid center
  themes:  [ {name,desc} × 8 ],       // 8 supporting themes (mirrored)
  actions: [ [ {name,desc} × 8 ] × 8 ] // 8 actions per theme = 64
}
```
This single object is what gets saved, encoded into a share link, and drawn into the PNG.

---

## Known limits / things we deliberately skipped (YAGNI)

- No daily check-off, streaks, or journaling (full Harada extras) — **grid only**, by your choice.
- No login / cloud sync / public profile pages — sharing is link + image.
- No collaboration / real-time editing.
- Long share URLs on a fully-detailed chart (see compression note above).
- Fonts load from Google Fonts (needs internet for the *prettiest* render; the app still works offline with fallback fonts).

---

## How to run / test

See `SERVING.md`. Quickest: open `index.html` directly in a browser, or serve the folder and visit `localhost`.

**Test checklist for you:**
1. Click squares, fill the center (main goal), the 8 themes, some actions.
2. Confirm editing a **theme** updates both the center ring and its block's center.
3. Refresh → your work is still there.
4. **Share link** → open it in a private/incognito window → you should see your chart read-only → **Make my own copy** → it becomes editable.
5. **Save image** → check the PNG looks postable.
6. Open on your phone → grid scrolls, focus card is a bottom sheet.

After you've poked at it, tell me what to fix or refine.

---

## Pro tier (added 2026-10-18, approved by Diego)

- **$9 one-time via Gumroad.** Unlocks unlimited saved charts + 8 premium templates. Everything that was free stays free.
- **No backend.** The license key is checked once against Gumroad's public, CORS-enabled `POST https://api.gumroad.com/v2/licenses/verify` (`product_id` + `license_key`), then stored in `localStorage["haradaGrid.license.v1"]`. Not tamper-proof — acceptable at $9.
- **Chart library:** `localStorage["haradaGrid.library.v1"] = {activeId, charts:[{id,state}]}`, written only for Pro users. The open chart still lives in `"haradaGrid.v1"` in the original format, so existing saved charts and share links are untouched.
- Pro users: **New**, templates, and **Make my own copy** each add a chart instead of overwriting.
- Config lives at the top of the `Pro license` section: `GUMROAD_PRODUCT_ID`, `GUMROAD_URL`.
- **Backup export/import (free + Pro):** Charts dialog → Export writes `open-window-64-backup-YYYY-MM-DD.json` (`{app, version:1, exported, charts:[state…]}`); Import accepts that or a single raw chart object. Free import restores the first chart; Pro import adds all. A warning in the Charts dialog and footer tells users that clearing browser data, or 7 days without a visit in Safari, erases local charts.
- **Upgrade prompt placement (2026-10-31):** the primary nudge is now inside the focus card when a free user opens an empty action cell after ~half the chart is filled. It shows one finished template (the Ohtani-style chart's goal + eight themes) and opens the Pro dialog; the Charts-dialog "another chart" limit prompt stays as a secondary path. Pro copy now leads with "one $9 payment, no account, same key on every device." Based on the first r/SideProject comment.
- **Template preview before paying (2026-10-31):** whenever the Pro dialog is opened for a specific template (the blank-cell hint, or a locked Pro template in the picker), it shows a read-only 9×9 preview of that template beside the buy button. The preview is built from `stateFromTemplate` into static cells and never touches `state` or storage. After unlocking, the previewed template is added as a new chart.
- **Post-print / post-PNG nudge & spreadsheet pitch (2026-12-31):** Pro dialog, FAQ, and footer now highlight the downloadable 13-week Excel & Google Sheets tracker (`.xlsx`, attached on Gumroad). For free users, a dismissible inline banner (`#exportNudge`, hidden in `@media print`, shown at most once per session) appears after Print or Save image and opens the existing Pro dialog (`pro_opened`, no new analytics events).

---

## Analytics and site pages (added 2026-12-23)

- **GoatCounter, page views plus seven named events.** Chosen because it sets no cookies and stores no IP addresses, so no consent banner was added. Events carry only a fixed name; chart text never leaves the page. Share links keep the chart after `#`, which the counter does not read.
- **`chart_started` means typing the first text into an empty grid.** Loading a template sends `template_selected` instead, so the two don't double count. Printing with Ctrl+P is not counted as `print_clicked`.
- **`about.html`, `privacy.html`, `contact.html`** are linked from every footer. Contact goes through Gumroad; no email address is published.

---

## Spreadsheet version (added 2026-12-22)

- **Free file:** `harada-method-template.xlsx`, one blank chart plus a how-to tab, linked from `harada-method-template-excel-google-sheets.html`. No email wall.
- **Themes are typed once** in the center block; the outer blocks mirror them by formula, same rule as the app.
- The `.xlsx` files are generated, not edited by hand. **The generator and the paid file live outside this repo on purpose: Netlify serves every file here publicly.** Never copy them in.
- The app does not import or export `.xlsx`; the share-link and localStorage formats are untouched.

---

## Legal pages and accessibility fixes (added 2026-12-31)

- **New pages:** `terms.html` (operator Diego Guisande, California law, $9 one-time Pro, no affiliation with Harada/Ohtani) and `refund-policy.html` (14-day, no-questions refund on Pro, processed through Gumroad). Both linked from every footer and added to `sitemap.xml`.
- **Privacy expanded:** controller/operator identity, cookies/local-storage section (no cookies; GoatCounter cookieless), retention, EU/UK legal basis and opt-out, rights, international transfers, children, changes. Contact stays Gumroad-only per Diego's decision; no email or postal address is published.
- **Index disclaimer added:** the main page footer now carries the non-affiliation disclaimer already present on the other pages.
- **License form notice:** the Pro activation form now says the key is sent to Gumroad to verify and links the Privacy Policy.
- **Accessibility:** darkened `--ink-faint` to `#6c6760` (footer/placeholder contrast now 5.11:1, was 2.31:1) and added a "Skip to content" link on every page.
- **Not legal advice:** Terms, refund policy and privacy changes are drafts for a lawyer to review before relying on them.
