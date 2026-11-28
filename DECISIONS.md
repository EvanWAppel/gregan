# DECISIONS — the Ledger

The durable *why*. One entry per decision with a **real trade-off** — what was chosen, what was rejected, and why. Append-only; newest at the bottom. The agent drafts the entry; the human confirms it.

---

## D1 — Port the robbins/Elvis engine wholesale rather than redesign

- **Chose:** the existing Elvis → robbins → groening stack — ELT into a single DuckDB
  file, a two-tier dbt model (`staging` views + `marts` tables), Streamlit pages reading
  marts, Altair charts, PyDeck maps.
- **Rejected:** a fresh architecture or front-end framework for Glendora.
- **Why:** the engine is proven and keeps the portfolio's geographic series consistent.
  Net-new effort is spent on what actually differs for Glendora — the county→city
  filtering discipline and the `fetch_ckan()` helper — not on re-litigating the stack.

## D2 — Bake the DuckDB warehouse at Docker build time, never at runtime

- **Chose:** `build_warehouse.py && dbt build` run in the image build; the `*.duckdb`
  file is a git-ignored build artifact shipped inside the image; runtime only serves
  Streamlit on `$PORT`.
- **Rejected:** fetching sources / building the warehouse at container start, or a
  persistent volume.
- **Why:** fast, deterministic cold starts; no runtime network dependency on ~15 flaky
  public feeds; no secrets needed at runtime. **Trade-off:** data is as-of the last image
  build, and refreshing it requires a rebuild+redeploy — acceptable for a portfolio
  explorer of slow-moving public data.

## D3 — Narrow county/state/federal data to Glendora in the staging layer, and log the narrowing

- **Chose:** every regional source is filtered to Glendora (by city column, place FIPS
  `0630014`, or the bounding box) with the row count `log()`ed before and after; a fetch
  that returns zero rows *after* the filter raises.
- **Rejected:** shipping county-wide data, or filtering silently.
- **Why:** "scope a regional feed down to one small city" is the distinctive engineering
  story versus robbins/Elvis (which drew on one rich municipal portal). Logging the
  before/after count makes the narrowing auditable; raising on zero prevents an empty
  page from silently shipping.

## D4 — Ingest LA County data as static CSV + DuckDB filter, not via a Socrata API

- **Chose:** download the whole LA County CSV export (item `.../data`), transcode
  cp1252→UTF-8, ingest with `read_csv_auto`, then filter in DuckDB.
- **Rejected:** the Socrata SODA `$where` API (old restaurant id `6ni6-h5kp`).
- **Why:** `data.lacounty.gov` is an ArcGIS Hub now, not Socrata — there is no SODA
  endpoint and the old id is dead. The files are Windows-1252, which DuckDB can't decode
  directly, so a `transcode_bytes` step was added (TDD). Restaurant inspections narrow
  101,244 → 507 Glendora rows.

## D5 — Restaurant inspections ship without a facility map

- **Chose:** KPIs + a colored grade-distribution bar + a searchable facilities table.
- **Rejected:** geocoding the 262 facilities (e.g. Census batch geocoder) to plot them.
- **Why:** the LA County feed is non-spatial (no lat/lon). Geocoding adds an external
  dependency and a failure mode for marginal value, and robbins ships no inspections map
  either. A per-facility mart carries the KPIs and table instead.

## D6 — Crime is an annual trend only, with a committed Glendora extract as the deploy fallback

- **Chose:** the CA DOJ *Crimes & Clearances* annual CSV, filtered `NCICCode='Glendora'`,
  presented as a trend. When the statewide OpenJustice host connection-resets Railway's
  builders, fall back to a **committed Glendora-only extract** (`data/crime_glendora.csv`);
  the city filter still runs on the fallback so even a stale full file would narrow.
- **Rejected:** an incident-level crime map; and failing the build when the DOJ host is
  unreachable.
- **Why:** no machine-readable *incident-level* crime feed exists at any level, so a
  mappable page is impossible — an annual trend is the honest maximum. The build-time
  fallback keeps one flaky-but-important host from breaking the whole deploy; it triggers
  only on a network error and only if the extract exists (otherwise it re-raises), and the
  fallback is `log.warning()`ed so the substitution is never silent. **Trade-off:** on the
  fallback path this one topic is as-of the committed extract rather than freshly fetched.

## D7 — Air quality pairs in-city ozone with the nearest available PM2.5 station

- **Chose:** ozone from the in-city AQS site `0016`, PM2.5 from Pasadena `2005` (the
  nearest 2025 PM2.5 site), with the station provenance captioned on the page.
- **Rejected:** dropping PM2.5 entirely, or using the Azusa site `0002` (absent from the
  2025 daily files).
- **Why:** Glendora has in-city ozone monitoring but no in-city PM2.5. Showing the nearest
  real station, clearly labeled, is more useful and more honest than omitting a criteria
  pollutant or citing a station with no current data.

## D8 — The only secret is the free Census ACS key; it is passed at build time and dockerignored

- **Chose:** `CENSUS_API_KEY` as an env var locally and a Railway build variable; `.env`
  is dockerignored so no key is baked from a file.
- **Rejected:** wiring any billed/personal API key into a public app.
- **Why:** the ACS API now requires a key even for tiny requests, but it is a free
  rate-limit token, not a spend risk — it clears the global personal-key guardrail.
  Everything else in the warehouse is keyless public data.

## D9 — Drop topics with no machine-readable Glendora-scoped feed, and log every drop

- **Chose:** drop building permits, business licenses, short-term rentals, public art,
  fire/911 incident-level, and reservoir levels; `log("DROP: …")` each on every build.
- **Rejected:** scraping transactional/portal pages to manufacture a dataset.
- **Why:** those topics exist only behind human-facing portals, not machine-readable
  feeds. Logging the drops keeps the omissions visible and honest rather than pretending
  the data was never considered.

## D10 — Present the explorer as a field guide with visible engineering context

- **Chose:** a shared Streamlit theme, an illustrated overview, curated topic entry
  points, and a concise public-source-to-warehouse pipeline with repository links.
- **Rejected:** replacing the existing Streamlit application with a separate frontend.
- **Why:** recruiters can quickly understand both the product and its engineering,
  while the existing topic analysis, dbt models, and deployment architecture remain
  usable. **Trade-off:** a small presentation stylesheet depends on Streamlit's DOM
  attributes and should be visually checked when Streamlit is upgraded.
- **Confirmed:** the user approved the redesign and requested deployment on 2026-09-26.

## 2026-10-05 — Add the Ask Tiresias page (drafted by Claude, awaiting Evan's confirmation)

Gregan adopts the Tiresias library (github.com/EvanWAppel/tiresias v0.1.0, pinned
by the tag's commit archive) with its own `tiresias.yml`. Scope: **all 34 marts**
(none is a sample, QA table, or build metadata); polygon `rings_json` and
`mart_parks.dot_radius` are map-only (hidden from the agent and rejected by the
guard). Planner notes carry the caveats that would otherwise produce wrong
answers (station location, daily-mean precip, system-wide transit, whole-fire
acres, basin-wide groundwater, polygon counts). Grounding threshold **0.60**, about midway between the generic off-topic
score (0.505) and the lowest answerable question (0.682) (rejected: 0.63+, which
would also refuse the subtle cases but sits within ~0.05 of a real question, so a
paraphrase could be wrongly refused; the planner handles the subtle cases). All 181 missing column
docs written from code; 17 unsure claims listed in `TIRESIAS.md` for review
against the data. `requires-python` narrowed to 3.12 to match the library and the
Docker image. Metric registry starts empty.

## D11 — Ask Tiresias runs on a dedicated, spend-capped Anthropic workspace key

- **Chose:** a separate `gregan` workspace in the Anthropic Console with a $10/month spend
  cap and a $9 email alert; a key minted inside it is set as `ANTHROPIC_API_KEY` on Railway
  for the public Ask Tiresias page. `project.toml` records `isolated = "yes"`,
  `spend_cap = "yes"`.
- **Rejected:** Evan's personal/default key, or any key without a server-side ceiling.
- **Why:** the page is public and unauthenticated, so anyone can spend against the key.
  An isolated workspace with a hard monthly cap bounds the worst case at $10, which
  satisfies the global personal-key guardrail. This revises D8 (Census was the only
  secret); the Anthropic key is the one billed secret, and it is runtime-only.
- **Confirmed:** Evan, blocker triage 2026-10-23 (Console screenshot; key confirmed not
  his personal/default key).

## D12 — Pin tiresias v0.1.1 for the CTE-scope allowlist fix

- **Chose:** bump the tiresias pin from v0.1.0 (`bbb34d6`) to v0.1.1 (`0ae9123`) in
  `pyproject.toml`, `uv.lock` and `requirements.txt`, with `tests/test_tiresias_pin.py`
  asserting all three carry the same commit archive.
- **Rejected:** staying on v0.1.0, or tracking a branch instead of a tagged commit.
- **Why:** v0.1.1 fixes a HIGH-severity bypass where a CTE name could shadow the table
  allowlist, and opens the warehouse in a locked-down DuckDB connection. The page is
  public, so the guard has to hold. A pinned tag commit keeps deploys reproducible, and
  the test stops the Docker pin drifting from the uv pin.
- **Confirmed:** Evan, blocker triage 2026-10-23.

## D13 — Pin tiresias v0.1.2; keep rejection text hidden on the public page

- **Chose:** bump the tiresias pin from v0.1.1 (`0ae9123`) to v0.1.2 (`6d5de45`) in
  `pyproject.toml` (via `uv add`), `uv.lock` and `requirements.txt`;
  `tests/test_tiresias_pin.py` now asserts the v0.1.2 archive in all three.
  `tiresias.yml` leaves `chat.show_rejections` unset, so the trace panel takes the
  library default (`false`) and shows `execute: rejected (details hidden)`.
- **Rejected:** setting `chat.show_rejections: true` (full error text, shown to
  anonymous visitors), or staying on v0.1.1.
- **Why:** v0.1.2's guard bans settings, environment and introspection functions
  (`current_setting`, `getenv`, `duckdb_*`, `pragma_*` and others), and hiding the
  rejection text keeps schema detail out of a public page.
- **Confirmed:** pending (drafted by Claude 2026-10-24, awaiting Evan's confirmation).

## D14 — River gage moves from legacy NWIS to the USGS Water Data OGC API

- **Chose:** fetch San Gabriel River daily discharge (site `11085000`, param `00060`)
  from `api.waterdata.usgs.gov/ogcapi/v0/collections/daily/items` with
  `statistic_id=00003` (daily mean, what legacy `dv` served), following `next` links.
  `raw.river` keeps the same columns; `stg_river` is unchanged.
- **Rejected:** staying on `nwis.waterservices.usgs.gov/nwis/dv` and re-running CI until
  it answers.
- **Why:** on 2026-11-28 the legacy endpoint stopped responding: TLS connects, then no
  response arrives, even for a 4-week range. That broke every warehouse build (PR 21's
  `page-smoke` CI job, and any Docker deploy). The new API returned the full 1970→2026
  series (20,785 rows) in about 1.5s, and USGS is steering users to it. Gage height
  (`00065`) still has no daily series at this site, as before.
- **Confirmed:** pending (drafted by Claude 2026-11-28, awaiting Evan's confirmation).
