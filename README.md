# MatchPoint — Case Study

> This is a case-study repo documenting my work on MatchPoint.
> **The original team repo is private — available upon request.**

## What it is
MatchPoint is a high-speed job discovery application. Candidates find relevant jobs quickly, and employers find matching candidates, through a matching engine that ranks opportunities by relevance.

## Tech stack
- **Backend:** Python
- **Database:** PostgreSQL
- **API:** REST (JSON)
- **Frontend:** Web UI (team-owned)

_(Update this section once the exact framework is confirmed from the source repo.)_

## Architecture (short)
A REST API serves jobs, user/candidate profiles, and match results. A matching service ranks jobs against candidate profiles using a scoring algorithm. PostgreSQL stores the canonical data model (jobs, users, matches). The frontend consumes the API for discovery and application flows.

```
[Client] ──► [REST API (Python)] ──► [Matching service] ──► [PostgreSQL]
```

## What I built
- **API endpoints** for `jobs`, `matches`, and `users` — CRUD plus query/filter endpoints used by the discovery and application flows.
- **Matching / search algorithm** — scoring logic that ranks jobs against candidate profiles and returns ranked match results.
- **UX / UI contributions** — collaborated on discovery and application screens.

## Screenshots / Demo
_Screenshots to be added._

## Note
The original team repository is private. Source access is available upon request.
