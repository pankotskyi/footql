# FootQL

**Football analytics you can ask questions of.** Browse leagues, teams and players, or ask
questions like *"How often do teams win their games after conceding the first goal?"* or
*"Who scored the most own goals in the 2026 season in Italian Serie A?"* — answered from governed metrics.

> This repository contains the **data platform and semantic layer** behind FootQL.
> The web app lives in a separate private repository.

## What's inside
- **Ingestion:** API-Football → raw JSON in Snowflake (Airflow locally, GitHub Actions daily)
- **Transformation:** dbt models (staging → marts), tested and documented
- **Semantic layer:** governed metric definitions shared by the website and the AI assistant
- **AI evaluation:** a test set of football questions with expected answers

## Architecture
API-Football → Python ingestion → Snowflake (raw) → dbt (staging → marts) → semantic layer → website / AI assistant

## Run locally
1. Install [uv](https://docs.astral.sh/uv/), then `uv sync`
2. `cp .env.example .env` and fill in your own values
3. `uv run pre-commit install`
4. dbt: `cd transform && uv run --env-file ../.env dbt debug`
5. Airflow: `astro dev start` → http://localhost:8080

## Data and licence
Football data provided by API-Football. Non-commercial portfolio use; no logos or raw data are published.
Code: all rights reserved (see LICENSE).
