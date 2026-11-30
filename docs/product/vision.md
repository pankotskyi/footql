# FootQL — Product Vision

**FootQL is a football statistics platform where you can browse leagues, teams, coaches and players stats or simply ask a question and get an answer you can trust.**

## Problem
<Football stats can be scattered across websites, defined inconsistently, hard to retrieve and you can only answer the questions someone else already built a page for. Searching the stats you need requires too much effort and can be time-consuming and provide incorrect results.>

## Who it's for
| User | What they want |
| --- | --- |
| Football fan | Quick, reliable stats about their team and favourite players |
| Fantasy player | Player form, minutes, goals and assists to pick their team |
| Football scout | Player performance, injury history |
| Analyst / journalist | Deeper comparisons and trends, with consistent definitions |

## Features
### 1. Browse
- League → team → season pages: table, results, form, home/away splits
- Charts and tables curated by FootQL

### 2. Player and coach search
- Find any player; see season and career stats, per-90 numbers, discipline
- Find any coach; see their career stats and breakdown per season

### 3. Ask FootQL
- Ask questions in plain English; answers come from the same metrics as the pages and always stay consistent
- If a question can't be answered with the available data, FootQL says so instead of guessing and providing inaccureate or incosistent data

## Question categories
| Category | Example questions |
| --- | --- |
| Team performance | <Points per game this season?> <Number of injueries this season?> |
| Player performance | <Who has the most goals per match?> <Who assists most as a substitute?> |
| Events & discipline | <Most own goals in the 2026 season?> <Which teams get the most red cards?> |
| Time & context | <Goals scored after international breaks?> <Which teams score most after the 80th minute?> |
| Comparisons & trends | <Form over the last 5 matches?> <This season vs last season?> |

## Data coverage
| | MVP | Later |
| --- | --- | --- |
| Competitions | Premier League, La Liga, Serie A, Bundesliga 1, Ligue 1 + Champions League | <more leagues, cups> |
| Seasons | 2025/26 – Current season(2026/27) | 2010/11 - Current season(2026/27) |
| Data | Matches, events (goals, cards, subs), line-ups, team & player match stats, standings | Player profiles, coaches, transfers, injuries, predictions |

Data source: API-Football.

## Out of scope (for now)
- Expected goals (xG) and tracking data
- Transfer fees and market values
- Live scores
- Team logos and player photos (licensing)

## Principles
1. **One source of truth:** every metric is defined once and used by both the pages and Ask FootQL.
2. **Honest answers:** no invented numbers; unanswerable questions are declined.
3. **Respect the data licence:** attribution, no raw data redistribution, no logos.

## Success criteria
<!-- Measurable. Revisit when the MVP is live. -->
- [ ] Daily data refresh runs automatically without manual steps
- [ ] Page stats and Ask FootQL answers always match for the same question
- [ ] Ask FootQL answers the evaluation questions correctly
- [ ] Every data source passes all the required data quality checks

## Roadmap
| Phase | Scope |
| --- | --- |
| MVP | Ingestion + core models (matches, events, team & player match stats, standings), first pages, Ask FootQL v1 |
| Phase 2 | Player profiles, coaches, transfers (player–team history) |
| Phase 3 | Injuries, sidelined players, predictions vs results |

## Open questions
- <Should international matches be modelled in the same table as club games and do they need to be included at all?>
- <How heavily should the platform rely on betting data and provide the related functionality?>