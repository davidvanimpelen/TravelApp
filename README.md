# Reismaatje

A mobile-first Dutch-language progressive web app. No account, API key, external JavaScript, or paid service required.

## GitHub Pages installation
1. Create a new GitHub repository (e.g. `reismaatje`). The app shell may be public, but do **not** upload your personal JSON file, travel proposal, or backup.
2. Upload the contents of this folder into the repository root, not the ZIP itself. Commit the files.
3. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. Open the published HTTPS address on your phone. iPhone: Safari → Share → Add to Home Screen. Android: Chrome → ⋮ → Install app / Add to Home screen.
5. Open the app via its home-screen icon; privately transfer the itinerary JSON to the phone and select it using **Reisbestand kiezen**. Do the import in the installed app on each phone separately.
6. Before travelling, make sure the app has loaded online and then test closing and reopening it in airplane mode. Download offline Google Maps separately. Back up the data through Meer → Back-up maken and keep the JSON safe. Browser/OS storage can be cleared or evicted.

## Data and accuracy
The travel JSON is stored on the device using localStorage. There is no server-side user data or syncing. Local notes, address overrides and the checklist are included in exported backups; do not share backups publicly. Maps and external provider links may require internet. Dates follow the phone's local date; enable automatic time zone on the phone.

The app is a convenience aid, not a substitute for final tickets/vouchers. Some exact rental-office/meeting-point addresses are not available in the original proposal. Add the exact voucher address before travel. Provider addresses researched online are marked as such. Timings and sightseeing tips are not live. No push alerts are included.

## Version 2 — update an existing installation
Upload all files from the V2 ZIP to the same repository root and commit. Existing V1 notes, checklist and addresses are kept because the storage key has not changed. Close and reopen the app online after Pages finishes deploying. If it still looks like V1, reopen the website and refresh (without clearing site data). In the app, use Meer → Reisbestand importeren to import `australie-reis-v2.json` privately. Existing personal notes, addresses and booking codes are preserved on normal itinerary import. Make a backup first. The V2 JSON format remains compatible with V1, but V1 does not display its new fields.

## V2 features and limitations
Weather uses Open-Meteo's free non-commercial API, requires internet for new forecasts and sends approximate regional coordinates (not booking details). The selected travel date is forecast only when within the 16-day forecast window; before then you may preview today's weather at the destination. Cached forecasts include their retrieval timestamp and may be stale. Forecasts are not official emergency or weather warnings. Map data: Natural Earth (public domain); a bundled, low-resolution geographic overview with approximate regional markers and straight route segments. Drag or use +/− to explore, select stops to jump to the itinerary. Not a turn-by-turn navigation map; Google Maps is a separate service.

The agency's proposal reference is shown under Meer. The Avis code from page 46 has an unknown purpose and is not labelled as a confirmed reservation. Confirm against final documents. Enter final booking codes in the relevant hotel/flight/car/activity card; the same code appears throughout that booking and is included in backups. No individual e-tickets or PDF vouchers are embedded. Do not publish itinerary or backups to GitHub. All entered codes are stored locally, not encrypted. Phone lock and private backups recommended.
