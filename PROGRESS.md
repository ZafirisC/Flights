# PROGRESS

## Phases

| # | Phase | Model | Done when | Status |
|---|---|---|---|---|
| 0 | Accounts (GitHub, Cloudflare), empty repo, GitHub Pages on — **by Zaf** | — | Repo exists, Pages URL loads | ☐ |
| 1 | Skeleton: file structure, `index.html`, empty modules, manifest | Opus | Empty app loads on the Pages URL on PC and iPhone | ☑ |
| 2 | API check page (`tools/api-check.html`): CORS + response for every source in SPEC §2 | Sonnet | Results table below filled in from desktop Chrome and iPhone Safari | ☑ |
| 3 | Cloudflare Worker — **only if Phase 2 shows a blocked source** | Opus | Each needed route answers from the browser | ☑ |
| 4 | `scripts/build_airports.py` → `data/airports.json` | Sonnet | File is a few MB at most; ICAO/IATA/name/city/elevation/runways | ☑ |
| 5a | Map: viewport fetching, altitude colours, pause when hidden | Sonnet | Aircraft appear wherever the map is moved; no console errors | ☑ |
| 5b | Clustering, emergency highlight, dark map, share link | Sonnet | All four work on iPhone | ☑ |
| 6 | Search: flights and airports | Sonnet | `SKG`, `LGTS`, `Thessaloniki` and a live callsign are found | ☑ |
| 7 | Aircraft panel + destination weather | Sonnet | All fields shown or "Not available" | ☑ |
| 8 | Airport panel: METAR/TAF decode, derived departures/arrivals | Opus | 5 real METARs decoded correctly; sensible lists for LGTS | ☑ |
| 9 | Responsive polish + PWA (icon, Add to Home Screen) | Sonnet | Works from iPhone home screen and on desktop | ☑ |
| 10 | Test round and fixes | Haiku/Sonnet | No open bugs below | ◐ code review + fixes done, awaiting user test round |

## v1.1 phases (see SPEC §8, PLAN_v1.1.md)

One phase per session; `/clear` between phases. Test on PC and iPhone, commit, update this file at the end of each.

### v1.1 Phase 1 — Quick fixes (Sonnet; Haiku for the refresh button) — code done, awaiting PC + iPhone test
- [x] Persistent aircraft selection ("Signal lost" instead of closing)
- [x] Refresh button (tap = refetch + reset map, long-press = reload) + "Updated Xs ago"
- [x] Decoded METAR in aircraft panel, raw collapsible
- [x] Flight number (IATA/ICAO) display + search

### v1.1 Phase 2 — Map and airports (Sonnet; Haiku for airport data script and Live ATC) — code done, awaiting Worker redeploy + PC/iPhone test
- [x] Airports on the map, selectable
- [x] Airport local time (time zone in airports.json)
- [x] Full flight track + dashed line to destination
  - Trip line restyled (option C + altitude): soft band for the planned origin → destination great circle,
    flown track in altitude colours on top, dotted great circle from the aircraft to the destination.
    Band needs both airports from adsbdb. Awaiting PC + iPhone check.
- [x] Weather and day/night layers
- [x] Live ATC links

### v1.1 Phase 3 — Scheduled vs actual times (Opus for source comparison/Worker design, Sonnet to implement) — code done, awaiting key + Worker redeploy + test
- [x] Pick free-tier source
- [x] Worker route with key + 15 min cache
- [x] Panel: scheduled/actual, delay colour, graceful failure

## API check results (Phase 2)

| Source | Desktop Chrome | iPhone Safari | Notes |
|---|---|---|---|
| adsb.lol | ❌ CORS blocked | ❌ CORS blocked (host reachable) |  |
| airplanes.live | ❌ CORS blocked | ❌ CORS blocked (host reachable) |  |
| OpenSky | ❌ Timeout (10 s) | ❌ CORS blocked (host reachable) |  |
| adsbdb callsign | ✅ 200, ~385 ms | ✅ 200, ~450 ms | `{response: object}`; tested with fallback AEE123 |
| adsbdb aircraft | ✅ CORS ok (404 for fallback hex) | ✅ CORS ok (404 for fallback hex) | 404 = unknown hex 4690de, not a failure; `{response: string}` on 404 |
| Planespotters | ✅ 200, ~360 ms | ✅ 200, ~460 ms | `{photos: []}` for fallback hex |
| aviationweather METAR | ❌ CORS blocked | ❌ CORS blocked (host reachable) |  |
| aviationweather TAF | ❌ CORS blocked | ❌ CORS blocked (host reachable) |  |
| Open-Meteo | ✅ 200, ~350 ms | ✅ 200, ~350 ms | `{latitude, longitude, hourly_units, hourly, …}` |

## Decisions log
- UI in English.
- Departures/arrivals derived from live data (no schedules) for v1.
- App runs fully on the device; Cloudflare Worker only for sources that block browser access.
- v1 = core features + Group A (see SPEC §3).
- Phase 1: Leaflet 1.9.4 from unpkg with SRI (verified loading on Pages, PC + iPhone). Leaflet.markercluster added in Phase 5b.
- Phase 1 file layout: `index.html`, `css/style.css`, `manifest.json`, `.nojekyll`, `js/` = `main.js` (entry),
  `api.js` (all fetches, base URL per source), `map.js`, `search.js`, `aircraft-panel.js`, `airport-panel.js`,
  `storage.js` (localStorage in try/catch), `status.js` (status messages).
- Manifest has no icons yet (Phase 9). No service worker yet (Phase 9).
- Phase 2: `tools/api-check.html` + `tools/api-check.js`; requests go through new `probe()` in `js/api.js`.
  On failure a `no-cors` retry separates "CORS blocked" from "unreachable". Lookups (adsbdb, Planespotters)
  use a real callsign/hex from the first live result, else fallback AEE123 / 4690de. Area: Thessaloniki, 100 nm.
  Only CORS-exposed headers are readable, so rate limits may show "none visible"; check provider docs.
- Phase 2 (iPhone, 2026-10-26): no rate-limit headers visible on any source. "CORS blocked (host reachable)" can also
  be an error response without CORS headers (e.g. 429); either way the browser cannot read it.

- Phase 2 result: **Worker needed** for live positions (adsb.lol, airplanes.live, OpenSky) and METAR/TAF
  (aviationweather). Direct from browser: adsbdb, Planespotters, Open-Meteo. Primary live source: adsb.lol
  via Worker, airplanes.live as fallback; OpenSky dropped (CORS blocked on iPhone, timeout on desktop).
- Phase 2 desktop run was detected as "Other browser" (not Chrome). CORS is the same in all browsers, so accepted.

- Phase 3: Worker in `worker/` (deploy steps in `worker/README.md`). Routes `/adsblol`, `/airplaneslive`, `/awc`
  only, with path/query allowlist (not an open proxy). CORS only for zafirisc.github.io and localhost:8000.
  Edge cache 5 s for positions, 5 min for METAR/TAF. `js/api.js` switches these sources with `WORKER_URL`;
  `tools/api-check.html?worker=<url>` tests a Worker before that.

- Phase 3 check (desktop + iPhone Safari, 2026-10-26, same results on both; via Worker `https://flights-proxy.zkriaris.workers.dev`): adsb.lol ✅
  (29 aircraft), METAR ✅, TAF ✅. airplanes.live → HTTP 403 from upstream (it refuses requests from the Worker).
  `WORKER_URL` set in `js/api.js`. v1 uses adsb.lol only; no live-position fallback for now.

- Phase 4: `scripts/build_airports.py` (stdlib only) downloads OurAirports CSVs from the GitHub mirror
  (`raw.githubusercontent.com/davidmegginson/ourairports-data`), or takes `--airports/--runways` local files.
  Keeps large + medium airports, plus small ones with scheduled service and an ICAO/IATA code; open runways only.
  Result 2026-10-26: 6096 airports, 1.41 MB (~0.3 MB gzipped). Fields: icao, iata, name, city, country, lat, lon,
  elev (ft), type, rwy[id, len, wid, surf, hdg]. `icao` falls back to gps_code/ident when it is 4 letters.
  Regenerate: `python3 scripts/build_airports.py`.

- Phase 5a: `js/traffic.js` (viewport circle = centre → farthest corner, capped at 250 nm; poll 12 s; refetch
  400 ms after move; stops while hidden, refetches on return; stale responses dropped), `js/aircraft-layer.js`
  (markers updated in place by hex), `js/altitude.js` (hsl scale orange → purple, 0–40 000 ft; ground grey; legend),
  `fetchAircraft()` in `js/api.js` normalises adsb.lol. Status messages moved under the search bar.
  Tested in the sandbox with mocked data, then verified live on Pages (PC + iPhone).

- Phase 5b: Leaflet.markercluster 1.5.3 (unpkg, SRI). Clustering below zoom 8; emergencies (7500/7600/7700) in
  a separate unclustered layer with red pulsing icon and red chips under the search bar (tap → popup).
  Dark map = CSS filter on OSM tiles (no extra tile source); `js/theme.js` toggle Auto/Dark/Light, saved in
  localStorage. Share: `?flight=<callsign>` looks up `/v2/callsign/` (new Worker route), centres the map and opens
  the aircraft. Tap an aircraft → small Leaflet popup with Share link (Web Share, else clipboard); the popup is a
  stand-in until the aircraft panel (Phase 7). `clearStatus()` lets modules clear only their own messages.
  Worker redeployed with the callsign route; verified on iPhone (emergency view only tested with mocked data).

- Phase 6: `js/search.js` + `js/airlines.js` (IATA→ICAO table, e.g. A3→AEE, for "A3 123" → AEE123).
  Suggestions: live aircraft already loaded (callsign prefix, flight number, registration with/without dash),
  then airports (exact ICAO/IATA, prefix, name/city word, accent-insensitive; large first). "Find live flight"
  row asks adsb.lol `/v2/callsign/` then `/v2/reg/` (new Worker route) for aircraft outside the view.
  Airport pick: zoom 11 + small popup until the airport panel (Phase 8). `airports.json` loads on first focus.
  adsb.lol fields `r`/`t` now normalised as `reg`/`type`. `flashStatus()` moved to `js/status.js`.
  Verified on iPhone Safari and desktop Firefox (desktop first needed a hard refresh: old cached JS).

- Phase 7: `js/aircraft-panel.js` replaces the marker popup. Tap aircraft → panel (bottom sheet on phone, right
  panel on desktop); selected aircraft gets a blue ring and is never clustered. Sections: Flight (adsbdb route),
  Aircraft (adsbdb + Planespotters photo with credit; falls back to adsb.lol reg/type), Live (ticks "last message"
  every second), Destination weather (METAR via Worker + Open-Meteo now/+2/+4/+6 h, airport local time).
  Trail = positions received while the panel is open. Close: ×, Esc, or tap on the map. `js/api.js` caches routes,
  aircraft and photos per session, METAR 5 min, forecast 15 min; adsbdb 404 → "Not available".
  Bottom sheet is not draggable yet (Phase 9). Verified on Pages (PC + iPhone).

- Phase 8: `js/airport-panel.js` (opened from search; header with elevation + runways; tabs Departures /
  Arrivals / Weather; tap a flight → aircraft panel). `js/airport-traffic.js` implements SPEC §5: one adsb.lol
  fetch of 250 nm around the airport, route lookups only for candidates (on ground ≤ 3 nm, climbing ≤ 50 nm,
  or airborne with track within 60° of the airport / ≤ 30 nm), max 60 lookups per refresh, 4 at a time,
  cached per session. Refresh every 60 s while open and visible. `js/metar.js` decodes METAR (wind incl.
  gust/variable/MPS, visibility m/SM incl. fractions, CAVOK, weather, clouds, temp/dew, Q/A QNH) and gives the
  FAA flight category; TAF shown raw, one change group per line. `js/panel.js` lets the aircraft and airport
  panels share `#panel`. `js/geo.js`: distance/bearing. Check page: `tools/metar-check.html` compares our
  decode with aviationweather.gov's parsed fields. Verified on Pages (real METARs + LGTS lists).

- Phase 9: icons in `icons/` (SVG source + PNG 192/512, maskable 512, apple-touch 180; PNGs rendered from the
  SVG). Manifest with icons; theme-color per light/dark. `sw.js`: same-origin files network-first with
  revalidation (fixes stale JS after deploys), offline fallback from cache; unpkg libraries cache-first; APIs,
  tiles and the Worker untouched. Phone bottom sheet: handle to drag between 45% and 88% height, tap toggles,
  drag down closes. `revealOnMap()` pans so the selected aircraft/airport is not behind the panel.
  Verified on Pages: iPhone home screen app and desktop.

- Phase 10 (review + automated browser tests with mocked sources, phone and desktop sizes):
  fixed — last map view was never remembered (SPEC §3), now saved in localStorage; service worker stored one
  cache entry per `?flight=` link, now one per page; status-bar colour now follows the theme toggle;
  Open-Meteo attribution added (CC BY 4.0); Escape in the search box no longer closes the open panel.
  Checked OK — source failures (502, network error) keep the last aircraft and show a retrying message, then
  clear on recovery; adsbdb/Planespotters failures show "Not available"; airport list failure shows a message.

- v1.1 Phase 1: selected aircraft is kept by the layer even when a fetch no longer contains it (flagged `missing`;
  removed on deselect). `traffic.js` then looks it up directly by callsign/registration (`fetchTrackedAircraft`) so the
  panel keeps updating after the user pans away. No data for 45 s → red "Signal lost" banner in the panel (last known
  position stays); it clears if the aircraft returns. Panel still closes with ×, Esc or a tap on the map (unchanged).
  Refresh button + "Updated Xs ago" in `js/refresh.js` (red after 36 s = 3 missed polls): tap = `layer.reset()` +
  `invalidateSize()` + refetch, 700 ms long-press = `location.reload()`. Aircraft panel METAR uses the existing, already
  verified `decodeMetar()` plus new `metarSummary()` (same source as v1: aviationweather.gov JSON `rawOb` via the Worker),
  raw METAR in a `<details>`. Flight numbers: `flightNumbers()` in `js/airlines.js` (reverse of the existing IATA→ICAO
  table, kept as a JS module rather than JSON because all fetches must go through `api.js`); panel title shows
  "OA98 / OAL98"; search matches IATA or ICAO, any case, spaces ignored. Tested with Playwright and mocked sources
  (selection survives data loss, banner, search, METAR text); not yet on a real iPhone.

- v1.1 Phase 2: `scripts/build_airports.py` now adds `tz` (IANA) to every airport using the offline `timezonefinder`
  package (`pip install timezonefinder`); `data/airports.json` regenerated (6096 airports, 1.54 MB). `js/airport-layer.js`:
  canvas dots for large airports (all zooms) and medium ones (zoom ≥ 8) that have an IATA code; tap opens the airport panel.
  `js/localtime.js` → "Local 14:32 (UTC+2)" in the airport panel, refreshed every 30 s. `js/layers.js`: "Layers" menu
  (bottom right), off by default: RainViewer radar (newest frame, refreshed every 10 min, native zoom 7) and a day/night
  overlay computed locally (`sunPosition`, `nightPolygon`; no library). `js/atc.js`: LiveATC.net links only
  (`https://www.liveatc.net/search/?icao=LGTS`) in the airport panel and as ATC buttons for origin and destination in the
  aircraft panel. `js/track.js` replaces the old trail: history since take-off (solid) + dashed great circle to the destination.
- **Track source — NOT verified from the build sandbox** (it can only reach GitHub/PyPI): history is read from adsb.lol's
  tar1090 traces, `data/traces/{xx}/trace_full_{hex}.json`, then `trace_recent_`, through a new Worker route `/adsbtrace`
  (**the Worker must be redeployed with the new `worker/worker.js`**). The current flight is cut at the last take-off or
  45-min gap. If the route 404s or the format differs, the track simply starts from when the panel was opened (as in v1).
  Check with `tools/api-check.html?worker=<url>` (new rows "adsb.lol trace" and "RainViewer"); a 404 for the trace on a
  random aircraft can also just mean no trace yet. OpenSky `/tracks` not used (CORS blocked / timeout in Phase 2, needs an
  account). RainViewer availability and limits are also unverified here.

- Live source switched to **adsb.fi** (2026-10-27): adsb.lol now answers 429 because of a per-IP quota
  (`x-ratelimit-limit: 4, 4;w=1, 60;w=60, 500;w=86400`, i.e. 500 requests/day), which the shared Cloudflare Worker IP
  exhausts; one phone polling every 12 s alone would use it up in under 2 hours. adsb.fi open data: no key, 1 req/s,
  no daily cap, same readsb/ADSBx v2 format; terms: personal non-commercial, cite adsb.fi with a link (footer).
  New Worker route `/adsbfi` (`/v3/lat/../lon/../dist/..`, `/v2/callsign/`, `/v2/registration/`, `/v2/hex/`).
  `js/api.js` `liveQuery()`: adsb.fi first, adsb.lol as fallback; a source that answers 429 is skipped for 5 min.
  The selected aircraft outside the view is now looked up by hex. `tools/api-check.html` has rows for adsb.fi via the
  Worker and direct (if direct passes CORS, it could later skip the Worker and use the phone's own IP).
  Risk: the Worker's IP is shared with other Cloudflare users, so adsb.fi's 1 req/s limit could still be hit by others.

- **Live positions — OPEN, parked by Zaf (2026-10-27):** check page from the Worker: adsb.fi 403 and airplanes.live 403
  (both block Cloudflare's shared Worker IPs), adsb.lol 429 (500/day per IP quota used up on the shared IP); all three are
  CORS-blocked directly. So the live map currently shows no aircraft. Options when resumed: (A) OpenSky with a free account,
  OAuth client secret in the Worker (4000 credits/day ≈ 13 h of use at 1 credit/poll; also has tracks); (B) a proxy on a
  non-Cloudflare host. Also found: the Cache API is a no-op on `*.workers.dev`, so the Worker's edge caches never worked.
- v1.1 Phase 3 source comparison (2026-10-27, free + no card only): **AeroDataBox Basic** (RapidAPI) chosen — free,
  ~400–600 units/month (sources differ), flight status = Tier 2 = 2 units → roughly 200–300 lookups/month, 1 req/s,
  scheduled + revised (estimated/actual gate) + runway times; non-commercial, attribution required (shown in the panel).
  Rejected: aviationstack free (100 req/month, HTTP only, 1/min), AirLabs free (1000/month but reduced fields and the key
  may expire), FlightAware AeroAPI personal ($5 credit but card on file).
- v1.1 Phase 3 build: Worker route `/flighttimes/{callsign}` → AeroDataBox `/flights/callsign/{cs}` (callsign, so the ADS-B
  callsign matches directly), key in secret `AERODATABOX_KEY`, answer trimmed to number/status/departure/arrival times,
  cached 15 min per callsign (also empty answers) in Workers KV `TIMES_CACHE` if bound, else in instance memory; after
  401/403/429 upstream is not called for 1 h. No key → 503. `js/flight-times.js` picks the leg in the air (else the one
  closest to now); "Actual" = revisedTime once departed/arrived (gate time, falls back to runway), else "Estimated"
  (revised or predicted). Delay colours: green ≤ 15 min or early, orange 16–45, red > 45. Called only when an aircraft
  panel opens (client also caches 15 min); any failure leaves the section empty. Tested with mocked Worker/AeroDataBox.
  Not testable live until the live-position problem above is solved (no aircraft to open).

## v1.2 — Flight progress bar (Sonnet) — code done, awaiting PC + iPhone test with a real flight
- Panel only (user decision 2026-10-30): trips/PNR do not exist in the app, so per-leg bars are a later phase. UI in English.
- `js/progress.js` pure `computeFlightProgress()` + `legTimes()`; `js/progress-bar.js` component built once and updated
  in place (CSS transition); panel wiring in `js/aircraft-panel.js` (route, times leg, each position, track history).
- Method order: distance (needs a track that starts within 6 nm of the origin) → time → direct line origin→here.
  Airports: AeroDataBox leg ICAO via `data/airports.json` first, else the adsbdb route. Airborne is capped at 99%.
- Tests: `node --test tests/progress.test.mjs` (16, incl. a mutation check of the "never backwards" rule).
- Visual check: real app in headless Chromium with mocked network (PC 1280×800, iPhone 13, light + dark; airborne,
  not departed, landed, diverted, cancelled). Map tiles were blocked in the sandbox, so the map itself was not checked.
- Open: not tried with real data (live positions are still unsolved, see above); diversion airport unavailable.

- **More live-position sources (2026-10-31):** chain is now adsb.fi → adsb.lol → airplanes.live → **OpenSky** (new).
  airplanes.live is in the chain again (callsign/reg/hex routes added to the Worker) in case it stops blocking the Worker.
  OpenSky: new Worker route `/opensky/states/all` (bbox or `icao24`), OAuth2 client-credentials token from Worker secrets
  `OPENSKY_CLIENT_ID` / `OPENSKY_CLIENT_SECRET` (anonymous without them); viewport circle → bounding box rounded to 0.1°;
  units converted (m → ft, m/s → kt, m/s → ft/min); no reg/type (adsbdb fills these in the panel). OpenSky cannot search by
  callsign/registration, so search and share links still need one of the readsb sources. Each failing source is now skipped
  for a while (403: 10 min, 429: 5 min, other errors: 1 min) and the status message names each source's error.
  Tests: `tests/live-sources.test.mjs`. **Not verified live** (sandbox cannot reach any source): needs Worker redeploy +
  OpenSky secrets, then `tools/api-check.html?worker=<url>` row "OpenSky (via Worker)". Risk: OpenSky may block
  Cloudflare IPs too; if so, option (B) — a proxy on a non-Cloudflare host — is what is left.
  **OpenSky switched off (user, 2026-10-31: service not running).** `OPENSKY_ENABLED = false` in `js/api.js`; code,
  Worker route and tests kept, so turning it back on is that one flag + the footer credit.
  **OpenSky back on (user, 2026-10-31: service running, account made).** Live chain: adsb.fi → adsb.lol → airplanes.live
  → OpenSky. Worker secrets set and Worker redeployed.
  Check page (2026-10-31): "OpenSky (via Worker)" = timeout (10 s). Added `/opensky-check` to the Worker (reports
  secrets / login / data separately, 15 s limits) and shorter Worker timeouts (login 4 s, data 5 s).
  `/opensky-check` result: secrets set, **login timeout and data timeout (15 s each)**. Neither OpenSky host (auth, API)
  answers the Worker, so OpenSky very likely drops Cloudflare traffic, like adsb.fi and airplanes.live.
  Next: user opens the OpenSky URL from home to confirm OpenSky itself is up; then decide on a non-Cloudflare proxy.

## Airport "Transport" tab (Sonnet) — code done, NOT verified live
- New tab in the airport panel. `js/transport.js` (pure, tested in `tests/transport.test.mjs`): Overpass query + `parseStops()`
  (train / metro / tram / bus / ferry / taxi within 2.5 km of the airport point, deduped, nearest first) and `departureView()`
  ("in 7 min", clock in airport time zone). Stops: OpenStreetMap Overpass, no key, called directly from the browser via
  `fetchTransportStops()` in `api.js` (CORS assumed open, as Overpass sends `Access-Control-Allow-Origin: *`; unverified).
- Next departures: Worker route `/transit/{lat}/{lon}` → Transitland v2 (nearest 6 stops → departures next 2 h), key in secret
  `TRANSITLAND_KEY`, cached 2 min. Shows "live" (estimated) vs "scheduled". No key / quota → tab shows stops only plus a note.
  Refreshes every 30 s while the tab is open (api.js caches 60 s). **Worker must be redeployed + key added** (see worker/README.md).
- Checked against the real Transitland API (2026-11-08, Athens airport): stops and departures answers match what the Worker parses
  (`scheduled_utc` / `estimated_utc`, `trip.trip_headsign`, `route.route_type`, `stop_name`). Names come in the local language (Greek).
  Still unverified: Overpass from the browser, and the Worker deploy itself. Many airports will show scheduled times only.
## Airport cameras — research only (2026-11-04), no code
Web search only; the session could not open api.windy.com or aviationwx.org (not in the allowed network domains), so
the points marked "unverified" still need a check with those hosts allowed.
- **Windy Webcams API** (api.windy.com/webcams): global (~65 000 cams), "nearby" search by lat/lon/radius, no ICAO filter,
  so airports are matched by coordinates. Needs an API key, so it would have to sit in the Worker. Free tier: image URLs
  expire after ~10–15 min, link/embed allowed, attribution and a link to windy.com required. Unverified: key cost, CORS.
- **AviationWX.org**: free aviation weathercam network with a public API keyed by airport code (example `kspb`); mostly
  small US airfields; coverage of Greece unverified.
- **FAA WeatherCams** (weathercams.faa.gov): US/Canada only, no documented API, so not usable for LGTS.
- Search found no webcam for Thessaloniki (LGTS). Large-airport webcams are mostly on spotter sites with no API.
- **Built (2026-11-07), Windy:** "Cameras" tab in the airport panel. Radius select (5/10/25/50/100 km, remembered), list sorted
  by distance, tick up to 4 cameras to watch together in a grid of Windy's own embed players (live where the camera has
  one, else Windy's day time-lapse), credit + windy.com links shown. `js/webcams.js` (tab), `fetchWebcams()` in `js/api.js`,
  Worker route `/webcams` (key in secret `WINDY_API_KEY`, 10 min cache; **Worker must be redeployed and the secret added,
  see `worker/README.md`**). Worker deployed from the sandbox via the Cloudflare API on 2026-11-07 (existing secrets kept); `WINDY_API_KEY` still has to be added by the user in the dashboard. Replaced the earlier Google-search button and the hand-kept `webcam-list.js`.
  Checked 2026-11-07 with the real key from the sandbox: 13 cameras within 30 km of LGTS, nearest 5.6 km (Neo Rysio), none at
  the airport, only 1 offers `live`; the rest are time-lapse. Tested the tab with mocked Worker data (list, 4-player limit,
  radius change keeps selection). **Not yet tried:** real Windy players inside the app (Windy may refuse framing from
  github.io), and the deployed Worker route.
- Earlier suggested next step: a link-only "Webcams" button (like `js/atc.js`) to a Windy map centred on the airport,
  with embedding as a later step.

## Code review (2026-11-08)
- Worker: routes that spend a key's quota or credits (`/flighttimes`, `/transit`, `/webcams`, `/opensky`) now answer 403
  unless the Origin is in `ALLOWED_ORIGINS` (before, CORS only hid the answer from other sites; curl could drain the
  AeroDataBox quota with random callsigns). Spoofable by a determined client, but stops casual use. `/opensky-check`
  removed (public, cost credits on every call). Worker redeployed from the sandbox (script only, secrets kept) on
  2026-11-08 and checked live: other/no Origin → 403, app Origin → `/webcams` 200 (2 cams near LGTS), `/opensky-check` 404,
  METAR 200. The version live before was older than the repo (no `/webcams` route), so the Cameras tab now has its route.
  `/flighttimes` answers 503: no `AERODATABOX_KEY` secret is set on the Worker (only OpenSky, Transitland, Windy).
- `liveQuery()`: a 404 on an area query now counts as a source failure (next source tried) instead of an empty map;
  for callsign/registration/hex lookups 404 still means "not found". New test in `tests/live-sources.test.mjs`.
- Aircraft layer: clustered aircraft that did not move are no longer taken out of the cluster and re-added on every
  poll; divIcons are only built when an aircraft's look changes.
- Smaller: no polling scheduled while the page is hidden; forecast wind shows no "N" when the direction is missing;
  the api.js cache drops expired entries every 5 min; the airport ICAO index for the progress bar is built once;
  the airport layer redraws once per zoom (not twice); the service worker skips re-saving files with an unchanged ETag.
- Checked with Playwright (mocked live data, Leaflet from npm because unpkg is blocked in the sandbox): markers, moves,
  emergency chip, selection across refreshes, no page errors.

## Speed and smoothness (2026-11-08)
- Aircraft glide between polls (`js/glide.js`): dead reckoning from each fix's ground speed + track (age = time since
  received + `seen`, capped at 60 s), ~30 fps, only for visible icons at zoom ≥ 7, paused while zooming. The marker LatLng
  stays the real fix (moving it would make markercluster re-cluster every frame); only the inner `.ac-glide` wrapper is
  shifted in pixels. Selection ring and emergency pulse moved onto that wrapper. Known: the solid track line ends at the
  last real fix, so a fast plane sits up to ~1–2 nm ahead of it at high zoom until the next poll.
- No `drop-shadow` filter on normal aircraft icons (expensive while panning with hundreds of icons; emergencies keep it).
- `index.html`: `modulepreload` for all 33 modules + `preconnect` to the Worker and OSM tiles, so modules load in
  parallel instead of one import level at a time. `tests/preload.test.mjs` fails if the list drifts from the imports.
- Live sources: 6 s timeout each (was 10 s), so the worst case with every source hanging is 24 s, not 40 s.
- Markers only for aircraft in the visible area + 10 % (the fetched circle is ~1.5–2× the screen); the selected aircraft
  and emergencies are always kept.
- Not done: separate small airport file for the map dots — 4569 of 6096 airports qualify and the panel needs their
  fields, so it would be 167 KB vs 295 KB gzipped and the full file still loads on the first panel/search (more total).
- Checked with Playwright (mocked data): planes move along their track, parked ones stay, off-screen aircraft not drawn,
  off-screen emergency still drawn + chip, ring/pulse follow, no page errors. Not yet felt on a real iPhone.

## Small airports on the map (2026-11-08, user request)
- `js/airport-layer.js` now shows every airport in `data/airports.json` that has an ICAO or IATA code: large at all zooms,
  medium from zoom 8 (now also the 708 without an IATA code), small from zoom 9 (816, smaller dot). Small = the build
  script's selection (scheduled service + a code); other small airfields are not in the data (user chose not to add them).
  Checked with Playwright: Kastoria (LGKA, small) hidden at zoom 8, shown at zoom 9, tap opens its panel.

## Ticket look (2026-11-13, user request) — code done, awaiting PC + iPhone test
- Tried three alternative styles (Glass, Cockpit, Ticket); the user picked Ticket. It is now the only look, folded into
  `css/style.css` (variables at the top, "Ticket look" section at the end). Glass, Cockpit, the old Classic look,
  `js/skin.js` and the Style button are removed.
- Bright (light) by default, also when the device is in dark mode. `js/theme.js` is now a two-state button
  ("☾ Dark" / "☀ Light"), saved in `localStorage` (`flights.theme`); an old saved "auto" opens as light.
  Dark mode keeps the inverted map tiles. SPEC §10 updated; manifest and status-bar colours match the look.
- Checked in headless Chromium with mocked network (PC 1280×800 and iPhone 13, light and dark, aircraft panel).
  Not checked: airport panel tabs/lists and webcams, real map tiles, real iPhone.

## Route codes open the airport (2026-11-13, user request)
- In the aircraft panel's progress bar, the departure/destination codes (e.g. ATH — AMS) are now buttons: a tap opens
  that airport's panel (replacing the aircraft panel). Only codes found in `data/airports.json` are tappable (accent
  colour, dotted underline); unknown ones stay plain text. Wired via an `onAirport` option
  (`main.js` → `aircraft-panel.js` → `progress-bar.js`).
- Checked in headless Chromium: AMS button enabled, tap passes the Schiphol record. Not checked on a real iPhone.

## Seat tips (2026-11-23, user request) — code done, awaiting PC + iPhone test with a real flight
- New "Seat tips" section in the aircraft panel (after Aircraft). No new network calls; uses route, flight times and type
  already loaded for the panel.
- Sun side (`js/sun.js` sun position, `js/seat-tips.js`): samples the great circle origin → destination over the flight
  time and weighs how much the sun shines in from each side. Says LEFT / RIGHT / both / mostly ahead / dark, plus
  sunrise/sunset during the flight. Times from AeroDataBox when available, else estimated from distance (440 kt) and
  the live position (marked "estimated"). Framed as advice for the same flight number on another day.
- Type tips (`js/seat-layouts.js`): hand-written typical layout, window letters and tips for common types (A320 family,
  737, 757, A220, E-Jet, CRJ, ATR, Dash 8, A330/A340/A350, 767/777/787/747, A380). No row numbers (airlines differ).
  Unknown type → "Not available"; sun side then says left/right without seat letters.
- Tests: `tests/seat-tips.test.mjs` (sun position, sides for ATH⇄LHR, night, sunset event, time estimate, layouts, text).
- Checked: all tests pass; app loads in headless Chromium without errors. Not checked with a live aircraft or on iPhone.
- User confirmed working on the live site (after a forced reload; the first load ran the cached JS).
- Take-off / landing view side (`js/runway-view.js`, 2026-11-23): likely runway from the METAR wind (most headwind,
  ≥ 5 kt), else the runway best aligned with the route ("a guess, light wind"); parallel runways named together
  ("03R or 03L"). Then the turn after take-off (runway → course to destination) and before landing (arrival course →
  runway): the inside of the turn looks down on the area around the airport; turns under 30° = "no clear side".
  Uses runways from `data/airports.json` (`airportIndex` now exported from `progress-bar.js`), the origin METAR (one
  extra request per panel, cached 5 min) and the destination METAR already loaded for the weather section.
  Real approaches follow ATC vectors/STARs, so the panel calls it a hint. Not done: city/sea side (no coastline data).
- Checked: tests pass (44); mocked SKG→ATH in headless Chromium shows both lines. Not checked live or on iPhone.
- Not done: preference buttons.

## Weather tab: plain-English METAR/TAF + meteogram (2026-11-23, user request) — code done, awaiting live test
- Chosen from mockups: text option T1 (plain sentences) + graph option G2 (meteogram). Airport panel only; the aircraft
  panel's destination METAR line is unchanged.
- `js/metar.js`: element loop split out as `decodeElements()` (shared with TAF groups; only elements present are set;
  NSW handled; P6SM counts as 10 km); METAR trend (NOSIG / TEMPO / BECMG) now decoded into `trend`; `ceilingOf()`,
  `categoryOf()`. `js/taf.js`: `parseTaf()` (FM, BECMG, TEMPO, PROBxx, PROBxx TEMPO; NIL/CNL → null; day/hour resolved
  to the nearest month) and `tafTimeline()` (expected = base, FM from its start, BECMG from the end of its window;
  possible = TEMPO/PROB laid over the expected state; past groups dropped; expired TAF → null).
  `js/wx-text.js`: sentences, 8-point wind words, airport-local "Today/Tomorrow" times. `js/meteogram.js`: SVG with wind
  arrows, visibility (log scale 200 m–10 km), cloud base (square-root scale 0–5,000 ft), flight-category strip.
- **No TAF** (many airports), unreadable or expired TAF: the graph comes from Open-Meteo hourly (`fetchModelForecast()` in
  `api.js`: wind/gusts, visibility, total + low cloud cover), labelled as a model forecast with no categories. Airports
  without an ICAO code now get this too instead of "Not available".
- Tests: `tests/taf.test.mjs` (parser, timeline, sentences, local times, SVG has no NaN). Checked in headless Chromium at
  phone width with mocked METAR/TAF/Open-Meteo (TAF airport and no-TAF airport). Not checked: real data (the build sandbox
  cannot reach aviationweather.gov or Open-Meteo), real iPhone.

## Airport header: flag + country/state outline (2026-11-24, user request) — code done, awaiting live test
- Chosen from mockups: option B (watermark outline) + flag "soft blend", split 3 (flag on the left fading into the map).
- `scripts/build_shapes.mjs` (Node, npm packages installed with --no-save, `node_modules/` git-ignored) writes
  `data/shapes.json` (~200 kB: Natural Earth 1:50m outlines per ISO country, each simplified in its own 100 px box,
  plus the projection so the app can place the dot) and copies flag-icons 4:3 SVGs (MIT) to `icons/flags/`.
- US airports: lower-48 outline with their state filled in; AK, HI and territories drawn on their own.
  `build_airports.py` now adds `region` (US state from OurAirports iso_region) to US airports only; airports.json
  regenerated from current OurAirports (6,096 airports). Subtitle shows "CO, US".
- `js/region-shape.js` (projection, SVG, flag `<img>`), `fetchShapes()` in `api.js` (loaded once, on first airport
  panel). Missing country/flag: nothing shown. Tests: `tests/region-shape.test.mjs` (incl. Russia across 180°).
- Checked: tests pass (59); LGAV / KDEN / SBGR in headless Chromium, desktop and iPhone 13 size, no errors.
  Not checked on a real iPhone. The name runs over the map (full width) so long names wrap less.

## Transport tab filters (2026-11-24, user request) — code done, awaiting live test
- Filter chips (All / Train / Metro / Tram / Bus / Ferry / Taxi) on the airport Transport tab; only modes present are shown.
  Applies to departures and stops; resets per airport. `filterByMode()` / `modesPresent()` in `js/transport.js` (tested).
- Google Maps not used: no public live-departures API and it needs a billing card. Stays OSM + Transitland.
- Checked: tests pass (60); headless Chromium at iPhone width with mocked Overpass + Worker (ATH): chips All/Train/Metro/Bus, Bus leaves 2 departures + 1 stop, no errors. Not checked on a real iPhone.

## Aircraft icons per type, lit by the sun (2026-11-24, user request) — code done, awaiting PC + iPhone test
- Mockups chosen from two rounds (6 styles → "Twinjet" style per aircraft family).
- `js/aircraft-types.js`: ICAO type code → family (N narrow twin, W wide twin, Q four-engine, T turboprop, R rear-engine jet,
  L light single, H helicopter, U unknown). Fallback: ADS-B emitter category (A1/A2/A3/A4/A5/A7), else U.
  `category` is now read from the readsb feeds (`js/api.js`); OpenSky has none.
- `js/aircraft-icon.js`: SVG per marker. Body rotated to track and shaded by the sun at the aircraft (`js/sun.js`);
  flat shadow in map orientation, away from the sun, length grows with altitude and low sun (max 12 px), none at night
  (navigation lights instead). Tail fin casts its own streak. No CSS filters (only emergencies keep their glow).
- Marker size per family (19 px light single … 34 px four-engine). The SVG overflows the marker box by 14 px; only the
  box is clickable. Shadow/propeller colours come from CSS variables, light and dark.
- Icons are rebuilt when track, colour, type or the sun (rounded to 5° azimuth / 2° elevation) changes.
- Tests: `tests/aircraft-icon.test.mjs`. Checked in Chromium with mocked live data (light + dark, click to select).
- To check live: performance when panning with many aircraft on iPhone; type coverage (unknowns fall back to the twinjet).

## Panel header: green and gold (2026-11-25, user request) — code done, awaiting PC + iPhone test
- User picked option C from mockups: racing green banner (`#0d2b1f` → `#1e4d3a`) with gold title, subtitle, close
  button and country/state outline (`#e6c36a` / `#c9a646`); airport dot gold on green. CSS only (`css/style.css`).
- Follow-up (same day): whole theme moved off orange. Accent `--accent`/`--progress` = green `#1e5c43` in light,
  gold `#e6c36a` in dark; new `--on-accent` for text on accent fills (selected chips). Refresh button = green/gold,
  shadows green-tinted, METAR badge gold tint, manifest `theme_color` `#0d2b1f`.
- Kept on purpose: cream backgrounds, altitude colours, delay orange/red, diverted amber, red alerts, blue app icon.

## Command Center (planned 2026-12-07, user request) — plan only, nothing built
A private control room for the project: current version, changes, test status, Worker and sources, commercial
readiness, buttons that act, and Claude. Mockups and plan: Claude design canvas "Flights Command Center — plan and
mockups" (claude.ai artifact RaLTQrBEXg1BxhA9aSDVvK). The commercial plan itself is made in a separate chat; it writes
`docs/commercial.json`, which the Command Center only displays.

Decisions:
- Only the owner uses it. Locked with **Cloudflare Access** (one-email policy) on a free
  `flights-ops.<subdomain>.workers.dev` address (one-click "Enable Cloudflare Access" on the Worker). No own domain yet.
- New **`flights-ops` Worker** serves the Command Center pages and its `/api/*` from that one address, and verifies the
  Access sign-in token on every request. The public app (GitHub Pages) and `flights-proxy` stay unchanged; the ops
  Worker only reads the proxy's health, secret names and traffic.
- Status is read live from GitHub (PROGRESS.md, CHANGELOG.md, `sw.js`, commits), so no new generated data files.
- Buttons act: redeploy proxy, server-side API check, set/rotate a proxy secret, release prep (as a Claude phase).
  Every acting route: Access check, confirm dialog, audit log. No merge or delete buttons.
- Test ticks (PC / iPhone) synced through KV, so both devices show the same.
- **Claude, private to the owner, on the owner's Claude subscription (no API key):**
  - "Start a phase": GitHub workflow runs Anthropic's official Claude Code action (`CLAUDE_CODE_OAUTH_TOKEN` from
    `claude setup-token`) on a new branch; ends in a pull request; merging stays manual on GitHub.
  - "Ask chat": chat about the app inside the Command Center. Each message runs a read-only Claude Code workflow
    (no write tools, no push, no secrets) on the repo + live status; answer returns in about a minute; history in KV.
  - Why via GitHub Actions: Anthropic only allows subscription use in Claude Code and its own apps, not in custom
    pages calling Claude directly. To check in phase 0: whether these runs use the plan's normal limits or a
    separate programmatic allowance.
- New folders `command/` (pages, small ES modules, no build step) and `ops-worker/`. Proposed CLAUDE.md additions
  (add in phase A): Command Center code only in those folders; its network calls go through `command/js/ops-api.js`;
  keys only as Worker or GitHub secrets; every acting route checks Access, confirms and logs.
- Running cost: $0 extra (Cloudflare free plan for Workers/KV/Access with one user, GitHub Actions free on a public
  repo, Claude on the existing plan).

Keys (each limited to its job):

| Key | Lives in | Allows |
|---|---|---|
| `CF_API_TOKEN` | ops Worker secret | Read traffic numbers; read and set `flights-proxy` secrets |
| `GITHUB_TOKEN` (fine-grained) | ops Worker secret | This repo only: start workflows, read files, runs, pull requests |
| `CLAUDE_CODE_OAUTH_TOKEN` | GitHub secret | Claude Code on the owner's plan: phases and Ask chat |
| `CLOUDFLARE_API_TOKEN` | GitHub secret | Deploy `flights-proxy` only |
| KV `OPS_KV` | ops Worker binding | Test ticks, chat history, audit log |

### Command Center phases (one session each, `/clear` between)

| # | Phase | Model | Done when | Status |
|---|---|---|---|---|
| 0 | Setup **by Zaf** (~30 min, step-by-step guide to be written): create `flights-ops` Worker, enable Access on its workers.dev address with a one-email policy, create the tokens above, `claude setup-token` → GitHub secret, install the Claude GitHub app | — | Address asks for sign-in; all keys saved | ☐ |
| A | Status parser `command/js/status-parse.js` (pure): PROGRESS/CHANGELOG/`sw.js` → features, test status, version. One fixed status line per PROGRESS section. Add CLAUDE.md rules | Sonnet | `tests/status-parse.test.mjs` passes on the real PROGRESS.md | ☐ |
| B | Ops Worker read-only (`ops-worker/worker.js`): serves `command/`, `/api/status`, `/api/proxy`, `/api/github`; verifies Access JWT | Opus design, Sonnet build | Data loads when signed in; requests without Access get 403 | ☐ |
| C | Screens: Overview, Changes & tests (ticks via `/api/ticks`), Worker & sources, Commercial readiness (reads `docs/commercial.json`) | Sonnet | Tick on PC shows on iPhone; all screens fit iPhone width | ☐ |
| D | Action buttons: `deploy-proxy.yml`, server-side API check, set/rotate proxy secret; confirm + audit log | Opus review, Sonnet build | Each works once from iPhone and appears in the audit log | ☐ |
| E | Claude: `claude-phase.yml` (inputs phase/model/notes) + runs list; Ask chat via read-only `claude-ask.yml`, history in KV | Sonnet | A small test phase opens a PR; Ask chat answers "what blocks the next release?" | ☐ |

Not in this plan: merge/delete buttons, other users or roles, the commercial plan itself.

## Known issues
- Unknown aircraft/callsigns make adsbdb answer 404; the browser logs these as network errors in the console. Harmless.
- After a deploy, the first visit may still run cached JS (until the Phase 9 service worker is installed). After that, files are revalidated on every load.
- airplanes.live answers 403 to the Worker, so there is no fallback if adsb.lol is down. Route kept in the Worker in case it changes.
