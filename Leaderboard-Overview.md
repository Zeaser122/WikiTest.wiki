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
  A[GET /]

  subgraph Controller
    B[HomeController::index]
    C[YearSelectType form]
    F[calculateScoreTable]
    G[getLastPlayedAt]
    H[calculateDeltas]
    I[sortScoreTable]
    J[qualified/unqualified split]
  end

  subgraph Database
    D[SessionRepository::findByYear]
    E[(Session list)]
  end

  subgraph Template
    K[render templates/home/index.html.twig]
  end

  subgraph JavaScript
    L[window.stackData + countdown]
    M[assets/app.js renders charts]
  end

  A --> B
  B --> C
  B --> D
  D --> E
  B --> F
  B --> G
  B --> H
  B --> I
  B --> J
  B --> K
  K --> L
  L --> M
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
