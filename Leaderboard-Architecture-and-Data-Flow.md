# Leaderboard Architecture and Data Flow

## Architecture Components

- Data source and year filtering: `src/Repository/SessionRepository.php:24`
- Domain entities: `Session`, `Seat`, `Player`, `ExtraMPJStatistics`, `ExtraMPJStatWinners`
- Orchestration logic: `src/Controller/HomeController.php`
- Scoring primitive: `src/Service/Scoring.php:7`
- Rendering: Twig templates in `templates/home/`
- Charts and countdown rendering: `assets/app.js`

## Seasonal Data Pipeline

```mermaid
sequenceDiagram
  participant U as User
  participant C as HomeController::index
  participant R as SessionRepository
  participant S as Scoring Service
  participant T as Twig
  participant J as assets/app.js

  U->>C: Open / or change year
  C->>R: findByYear(year)
  R-->>C: Session list ordered by playedAt ASC
  C->>C: getLastPlayedAt(sessions)
  C->>C: calculateScoreTable(previous sessions, S)
  C->>C: calculateDeltas(scoreTable, lastPlayedSessions, S)
  C->>C: sortScoreTable(...)
  C->>T: render index.html.twig with payload
  T-->>U: HTML + window.stackData
  U->>J: DOMContentLoaded
  J->>U: Stacked bar chart + countdown
```

## Data Produced for `index.html.twig`

Main payload fields (`src/Controller/HomeController.php:100`):

- `player_stats`
- `qualified_players`
- `unqualified_players`
- `bot`
- `star_table`
- `stacked_bar_chart_data`
- `played_days`, `games_played`
- `current_year`, `min_played_games`
- `targetDate`, `champion`

## Sorting and Ranking Contract

`sortScoreTable` enforces this order (`src/Controller/HomeController.php:299`):

1. `average_score` descending
2. `totalPoints` descending
3. `playedGames` descending
4. `name` ascending

If ranking looks wrong, this is the first place to inspect.
