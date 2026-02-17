# Leaderboard Overview

## Goal

The leaderboard feature ranks players for a selected season year.
It calculates points from game placement, applies bonus points from extra statistics, splits players into qualified/unqualified groups, and renders ranking + charts.

## Main Entry Points

- Controller: `src/Controller/HomeController.php:19`
- Scoring service: `src/Service/Scoring.php:7`
- Main page template: `templates/home/index.html.twig:1`
- Main chart bootstrapping JS: `assets/app.js:26`

## High-Level Request Flow

```mermaid
flowchart TD
  A[GET /] --> B[HomeController::index]
  B --> C[YearSelectType form]
  B --> D[SessionRepository::findByYear]
  D --> E[Session list]
  B --> F[calculateScoreTable]
  B --> G[getLastPlayedAt]
  B --> H[calculateDeltas]
  B --> I[sortScoreTable]
  B --> J[qualified/unqualified split]
  B --> K[render templates/home/index.html.twig]
  K --> L[window.stackData + countdown]
  L --> M[assets/app.js renders charts]
```

## Core Behavior Summary

- Base points per placement are defined in `Scoring::pointsForPlacement` (`src/Service/Scoring.php:7`).
- Bonus points (+0.1 per category) are applied for extra-stat winners (players and bot logic).
- Ranking sort order uses average points first, then total points, then played games, then name (`src/Controller/HomeController.php:297`).
- Qualification threshold is year-dependent (`src/Controller/HomeController.php:82`):
- `2025 => min 4 games`
- `default => min 10 games`

## Related Screens

- Leaderboard home: `/` via `app_home` (`src/Controller/HomeController.php:18`)
- Session details: `/session/{id}` via `app_session_show` (`src/Controller/HomeController.php:117`)
- Player details: `/player/{id}` via `app_player_show` (`src/Controller/HomeController.php:157`)
