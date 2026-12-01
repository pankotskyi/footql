# Architecture decisions

A log of the key design decisions for FootQL: what we chose, why, and what we gave up.
New decisions are added at the bottom. A decision is never edited after it's accepted; if it
changes, add a new entry that supersedes it and update the old entry's status.

**Status values:** Accepted · Superseded by D-xxx · Proposed

## Index

| ID | Decision | Status |
| --- | --- | --- |
| D-001 | ELT with medallion layers (bronze / silver / gold) | Accepted |
| D-002 | Model at the most detailed grain; API aggregates are tests only | Accepted |
| D-003 | Every metric is defined once in the semantic layer | Accepted |
| D-004 | Two repos: public data platform, private website | Accepted |
| D-005 | GitHub Actions for production schedule, Airflow for local development | Accepted |
| D-006 | Python tooling: uv, Python 3.13 | Accepted |
| D-007 | Shared Snowflake account for now, with local raw backups | Accepted |
| D-008 | Modeling conventions: season naming, country folded into dims | Accepted |
| D-009 | Bronze: one raw table per request type | Accepted |
| D-010 | Daily incremental load at 02:00 UTC, selected by status | Accepted |
| D-011 | Keys: API IDs as natural keys, surrogate keys only where needed | Accepted |
| D-012 | Standings: one model across competition formats (stage + group) | Accepted |
| D-013 | Player and coach team history as factless fact tables (spells) | Accepted |
| D-014 | SCD Type 2 on dim_team for home venue | Accepted |

---

## D-001 ELT with medallion layers
**Date:** 2026-11-30 · **Status:** Accepted

**Decision:** Load raw API responses first, transform inside Snowflake with dbt.
- Bronze: raw JSON in VARIANT, one row per record, plus `endpoint`, `request_params`, `_loaded_at`.
- Silver: dbt `stg_*` models: flatten, type, deduplicate.
- Gold: Kimball star schema, summary marts and the semantic layer.

**Why:** Raw data is kept unchanged, so any model can be rebuilt without calling the API again.
Transformations are versioned SQL, tested and reviewed in pull requests.

**Trade-off:** Stores more data than strictly needed; JSON parsing happens in the warehouse.

## D-002 Model at the most detailed grain; API aggregates are tests only
**Date:** 2026-11-30 · **Status:** Accepted

**Decision:** Core facts are stored at the lowest available grain: `fct_matches`,
`fct_team_matches` (one row per team per match), `fct_match_events`, `fct_player_matches`.
Aggregates such as standings and top scorers are calculated from these facts. The API's own
aggregates (standings, top scorers) are loaded only to test our calculations.

**Why:** Unplanned questions stay answerable, and every number on the website can be traced
back to individual matches and events.

**Trade-off:** More modeling work; our calculated tables must reconcile with official ones.

## D-003 Every metric is defined once in the semantic layer
**Date:** 2026-11-30 · **Status:** Accepted

**Decision:** Every metric is defined once in the semantic layer. Website pages and Ask FootQL
both read metrics from it, so they always agree.

**Why:** Prevents the same metric being calculated differently in different places.
Governed definitions also make AI answers checkable.

**Trade-off:** Adding a metric takes a semantic layer change, not just a query.
Which engine holds the single definition is still open (see Q-1).

## D-004 Two repos: public data platform, private website
**Date:** 2026-11-30 · **Status:** Accepted

**Decision:**
- `footql` (public, all rights reserved): ingestion, dbt project, semantic layer, evaluation set, docs.
- `footql-web` (private): Streamlit website. It reads only serving marts and the semantic layer.

**Why:** The data platform is the portfolio piece; the website may be monetized later.
A serving layer keeps the website independent of internal models.

**Trade-off:** Two repos to maintain; changes to serving marts need a contract
(see `serving-contract.md`).

## D-005 GitHub Actions for production schedule, Airflow for local development
**Date:** 2026-11-30 · **Status:** Accepted

**Decision:** The daily production run (load + dbt build) runs on a GitHub Actions cron.
Airflow (Astro CLI, Airflow 3, Docker) runs locally for development and demos.
DAGs stay thin; all logic lives in `include/ingestion/` so both runners use the same code.

**Why:** GitHub Actions needs no always-on server and costs nothing at this scale.
Airflow is still used to learn orchestration and demo the pipeline.

**Trade-off:** Two runners to keep in sync; GitHub Actions cron can start late under load.

## D-006 Python tooling: uv, Python 3.13
**Date:** 2026-11-30 · **Status:** Accepted

**Decision:** uv manages Python and dependencies (`pyproject.toml`, `uv.lock`,
`.python-version` are committed; `.venv` is not). The project uses Python 3.13.
Secrets are passed per command with `uv run --env-file .env`.

**Why:** One fast tool for environments and locking; reproducible installs in CI.
3.13 because dbt's dependencies did not yet support 3.14.

**Trade-off:** Revisit the Python version when dbt supports 3.14.

## D-007 Shared Snowflake account for now, with local raw backups
**Date:** 2026-11-30 · **Status:** Accepted

**Decision:** Development runs in a shared learning Snowflake account until an own account is
set up (needed for Semantic Views and Cortex). Every raw API response is also saved locally
as `.json.gz`. Key-pair authentication with a passphrase; no secrets stored in Snowflake.

**Why:** Other users of the shared account can read or drop objects, so local backups make
bronze rebuildable without new API calls.

**Trade-off:** Raw data could be visible to other users of the shared account.
Migration to the own account is planned (see Q-2).

## D-008 Modeling conventions: season naming, country folded into dims
**Date:** 2026-11-30 · **Status:** Accepted

**Decision:**
- Seasons are named by start year (2026 = 2026/27), matching the API.
- Country is an attribute of `dim_competition` and `dim_team`, not a separate dimension.

**Why:** Season naming matches the source and avoids translation errors.
Country has few attributes, so a separate dimension would be snowflaking without benefit.

**Trade-off:** The website must display seasons as "2026/27", not "2026".

## D-009 Bronze: one raw table per request type
**Date:** 2026-12-01 · **Status:** Accepted

**Decision:** One append-only raw table per API request type, for example `raw_fixtures`
(fixture lists) and `raw_fixture_details` (`/fixtures?ids=`). Rows are never updated or deleted;
silver keeps the latest version of each record (`row_number()` by ID, latest `_loaded_at`).

**Why:** One JSON shape per table keeps staging models simple, gives freshness checks per
endpoint, and isolates failures to one endpoint.

**Trade-off:** More tables to manage; bronze grows with every reload.

## D-010 Daily incremental load at 02:00 UTC, selected by status
**Date:** 2026-12-01 · **Status:** Accepted

**Decision:** Each daily run:
1. Refreshes fixture lists for current seasons (catches postponements and new dates).
2. Loads details for finished fixtures (`FT`, `AET`, `PEN`) not yet loaded.
   Awarded results (`AWD`, `WO`) are handled separately, as they have no events.
3. Re-fetches details for fixtures finished in the last 3 days.
4. Loads standings (for tests only).

**Why:** Selecting by status instead of by date means a failed run is caught up by the next one.
The 3-day lookback catches late corrections to events and stats (e.g. a goal credited to
another player). 02:00 UTC is after the latest European matches finish.

**Trade-off:** Corrections after 3 days are missed; a manual re-pull by fixture ID covers them.

## D-011 Keys: API IDs as natural keys, surrogate keys only where needed
**Date:** 2026-12-01 · **Status:** Accepted

**Decision:** Dimensions and facts use API IDs, named `<entity>_id`. Surrogate keys,
named `<entity>_key`, are used only for:
- `dim_date`: integer `YYYYMMDD`.
- Entities without an API ID, such as competition-season.
- SCD Type 2 dimensions (one key per version, see D-014).

Facts that can't find a dimension member point to an unknown member (key `-1`).

**Why:** One data source, so API IDs are stable and simpler to join and debug.
The naming rule lets surrogate keys be added later without renaming existing columns.

**Trade-off:** Tied to API-Football's IDs; adding a second source would need key mapping.

## D-012 Standings: one model across competition formats
**Date:** 2026-12-01 · **Status:** Accepted

**Decision:** `fct_standings` is calculated from matches at grain
competition-season × group × team × round.
- Domestic leagues: one group.
- Champions League group stage (to 2023/24): eight groups.
- Champions League league phase (from 2024/25): one group of 36.
- Knockout rounds are not part of any table.

API round text is mapped to stage in a seed. Tie-breakers per competition and point
adjustments (deductions) are kept in seeds.

**Why:** All formats are "teams grouped into tables", so one model covers them without
separate logic per format.

**Trade-off:** Played, points and goal difference are tested exactly against the API;
the rank test is a warning until head-to-head tie-breakers are implemented.

## D-013 Player and coach team history as factless fact tables
**Date:** 2026-12-01 · **Status:** Accepted

**Decision:** `dim_player` and `dim_coach` stay Type 1, one row per person keyed on API ID.
Team history lives in `fct_player_team_spells` and `fct_coach_team_spells`
(one row per spell: `valid_from`, `valid_to`, `is_current`), derived from `fct_transfers`.
A spell is where the person played; loan spells count for the loan club and are flagged
with `spell_type = 'loan'`.

**Why:** A player–team link over time is a relationship between dimensions, so it is a
(factless) fact, not a dimension. Facts join on plain IDs, with no date-range joins in
everyday queries. Spells use SCD2-style effective dating, but they are facts, not
slowly changing dimensions.

**Trade-off:** Spells depend on transfer data quality.
Test: every `fct_player_matches` row falls inside a spell for that player and team.

## D-014 SCD Type 2 on dim_team for home venue
**Date:** 2026-12-01 · **Status:** Accepted

**Decision:** `dim_team` keeps history of home venue: one row per team per venue period
(`team_key`, `team_id`, `venue_id`, `valid_from`, `valid_to`, `is_current`).
Source: per-season team data if the API returns the venue per season (to be confirmed in
profiling); otherwise a dbt snapshot from the first load onwards.
Facts keep `team_id`; `fct_team_matches` adds `team_key` for the version valid on match date.

**Why:** A real attribute change on a dimension, e.g. Everton's stadium move for 2025/26.

**Trade-off:** If built from snapshots, history only starts at the first load.

---

## Open questions

| ID | Question | Notes |
| --- | --- | --- |
| Q-1 | Which engine holds the single metric definition: MetricFlow or Snowflake Semantic Views, and how does the other stay in sync? | Needed to honour D-003. |
| Q-2 | When to move from the shared Snowflake account to an own account? | Planned before Semantic Views / Cortex work. |
| Q-3 | Where to host the website? | Private repo, possible monetization later. |