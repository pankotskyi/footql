# FootQL Roadmap

FootQL is built in phases: a working end-to-end MVP first, then more history and more data.
See [vision.md](product/vision.md) for the product vision and
[decisions.md](architecture/decisions.md) for the reasoning behind key choices.

## Phases

| Phase | Scope | Done when | Status |
| --- | --- | --- | --- |
| 1. Design | Vision, conceptual model, data coverage, ingestion design | Design docs reviewed and merged | In progress |
| 2. Ingestion | API-Football → raw JSON in Snowflake for the top 5 leagues + Champions League, seasons 2025/26 and 2026/27; backfill and daily modes; local backups | Both seasons loaded; reruns load nothing new | Planned |
| 3. Silver | Cleaned, typed, deduplicated staging models with source freshness and data quality tests | All staging models built and tested | Planned |
| 4. Gold | Kimball star schema: matches, team matches, match events, player matches, calculated standings; date, competition, season, team, venue and player dimensions | Core questions answerable with SQL; standings match the official tables | Planned |
| 5. Semantic layer | Governed metrics (MetricFlow + Snowflake Semantic View) and a metric glossary | Every metric reconciles with hand-written SQL | Planned |
| 6. Ask FootQL | AI questions answered from the semantic layer; evaluation set with accuracy tracking | Accuracy target met on the evaluation set | Planned |
| 7. Production | Linting, CI on pull requests, daily scheduled refresh, serving tables for the website | Data refreshes daily with no manual steps | Planned |
| 8. Website (MVP) | Browse pages, player search and Ask FootQL page | Live at a public URL | Planned |
| 9. History | Seasons 2010/11 – 2024/25 | Full history loaded and tested | Planned |
| 10. More data | Player profiles, coaches, transfers (player–team and coach–team history), injuries, predictions vs results | New data modeled, tested and available on the website | Planned |

## Principles
- **One source of truth:** every metric is defined once and used by both the website and Ask FootQL.
- **Most detailed data first:** events and match-level stats are stored, aggregates are calculated.
- **Tested and documented:** every source has automated data quality checks.
- **Honest answers:** questions the data can't answer are declined, not guessed.

## Not planned for now
Expected goals (xG) and tracking data, transfer fees and market values, live scores, team logos and player photos.