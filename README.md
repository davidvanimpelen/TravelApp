# Reismaatje

A mobile-first Dutch-language progressive web app. No account, API key, external JavaScript, or paid service required.

## GitHub Pages installation
1. Create a new GitHub repository (e.g. `reismaatje`). The app shell may be public, but do **not** upload your personal JSON file, travel proposal, or backup.
2. Upload the contents of this folder into the repository root, not the ZIP itself. Commit the files.
3. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. Open the published HTTPS address on your phone. iPhone: Safari → Share → Add to Home Screen. Android: Chrome → ⋮ → Install app / Add to Home screen.
5. Open the app via its home-screen icon; privately transfer the original unmodified TravelEssence PDF to the phone and select it using **PDF kiezen**. Do the import in the installed app on each phone separately.
6. Before travelling, make sure the app has loaded online and then test closing and reopening it in airplane mode. Download offline Google Maps separately. Back up the data through Meer → Back-up maken and keep the original PDF safe. Browser/OS storage can be cleared or evicted.

## Data and accuracy
The decoded travel itinerary is stored on the device using localStorage. There is no server-side user data or syncing. Local notes, address overrides and the checklist are included in exported backups; do not share backups publicly. Maps and external provider links may require internet. Dates follow the phone's local date; enable automatic time zone on the phone.

The app is a convenience aid, not a substitute for final tickets/vouchers. Some exact rental-office/meeting-point addresses are not available in the original proposal. Add the exact voucher address before travel. Provider addresses researched online are marked as such. Timings and sightseeing tips are not live. No push alerts are included.

## Version 3 — PDF import and existing installations
Upload all eleven files from the V3 ZIP into the existing repository root. Commit, allow GitHub Pages to deploy, then reopen/refresh the app online. Do not clear browser data. Under Meer → PDF of back-up importeren, select the original unmodified TravelEssence PDF. Renaming or copying the PDF is fine, but re-saving, editing or printing it to PDF changes its bytes and will not work. The two original PDF attachments provided for this project are identical. This is not a generic PDF parser: a different or updated travel proposal requires a newly prepared encrypted itinerary package. V1/V2 JSON files and JSON backups are still accepted for compatibility. Existing notes, checklist, addresses and booking codes are preserved on normal import. Backup first if you already have data.

The app reads the PDF on-device, computes SHA-256 and uses that digest to decrypt a bundled AES-256-GCM encrypted itinerary. No PDF bytes, digest or decrypted data are sent to a server. The public package contains encrypted trip data, not the original PDF, plaintext itinerary or decryption key. Anyone who has the exact PDF and the public package can decrypt it. Imported details and backups are not encrypted at rest. The PDF itself is not retained by the app. No external PDF library or AI service is used.

## V2 features and limitations
Weather uses Open-Meteo's free non-commercial API, requires internet for new forecasts and sends approximate regional coordinates (not booking details). The selected travel date is forecast only when within the 16-day forecast window; before then you may preview today's weather at the destination. Cached forecasts include their retrieval timestamp and may be stale. Forecasts are not official emergency or weather warnings. Map data: Natural Earth (public domain); a bundled, low-resolution geographic overview with approximate regional markers and straight route segments. Drag or use +/− to explore, select stops to jump to the itinerary. Not a turn-by-turn navigation map; Google Maps is a separate service.

The agency's proposal reference is shown under Meer. The Avis code from page 46 has an unknown purpose and is not labelled as a confirmed reservation. Confirm against final documents. Enter final booking codes in the relevant hotel/flight/car/activity card; the same code appears throughout that booking and is included in backups. No individual e-tickets or PDF vouchers are embedded. Do not publish itinerary or backups to GitHub. All entered codes are stored locally, not encrypted. Phone lock and private backups recommended.

## Version 4 — accommodatie-links
Upload all 11 files to the existing repository. The **Bekijk accommodatie** link opens the property website (or Booking.com for Crater Lakes) in a new tab; an internet connection is needed. Links appear on stay and checkout cards and in Locaties. Existing V3 trips are migrated on-device using an encrypted link patch, retaining notes, addresses, booking references and checklist; if links are absent on an older or modified trip, reimport the original PDF via Meer. No personal itinerary or accommodation list is published in plaintext. External websites are informational; room inclusions and terms in the actual voucher take precedence.
