# Leaderboard Scoring Rules

## Base Scoring

Defined in `src/Service/Scoring.php:7`:

- Placement 1 => 10 points
- Placement 2 => 5 points
- Placement 3 => 3 points
- Default/others => 1 point

## Total Score Calculation

Main implementation: `calculateScoreTable` in `src/Controller/HomeController.php:348`.

For each session:

1. Add placement points to each participating player seat.
2. Add placement points to bot (`id = -1`) for CPU seats.
3. Add +0.1 per category winner for players using `ExtraMPJStatWinners`.
4. Add +0.1 per category to bot if any CPU seat ties for max value in that category.
5. Compute `average_score = totalPoints / playedGames`.

## Delta Calculation (Last Played Day)

Implemented in `calculateDeltas` (`src/Controller/HomeController.php:534`).

- Leaderboard is first computed without the latest played day.
- Then last-day contributions are re-applied as deltas:
- `delta_total`
- `delta_playedGames`
- `delta_avg`
- Updated totals (`playedGames`, `totalPoints`, `average_score`)

## Last Played Day Selection

`getLastPlayedAt` (`src/Controller/HomeController.php:317`) selects sessions from the latest calendar date, then stops when it reaches game number 1.

## Ranking and Qualification

- Sort rule: `sortScoreTable` (`src/Controller/HomeController.php:297`)
- Qualification threshold in `index` (`src/Controller/HomeController.php:82`)

## Scoring Decision Tree

```mermaid
flowchart TD
  A[Seat in session] --> B{CPU seat?}
  B -- No --> C[Add base points to player1/player2]
  B -- Yes --> D[Add base points to Bot id=-1]
  C --> E[Apply player winner bonuses from ExtraMPJStatWinners]
  D --> F[Check CPU max ties in ExtraMPJStatistics]
  E --> G[Aggregate totals]
  F --> G
  G --> H[Compute average_score]
  H --> I[Sort leaderboard]
```

## When to Modify Which File

- Change point weights by placement: `src/Service/Scoring.php`
- Change tie-break / rank order: `src/Controller/HomeController.php` (`sortScoreTable`)
- Change bonus category handling: `src/Controller/HomeController.php` (`calculateScoreTable`, `calculateDeltas`)
- Change qualification policy: `src/Controller/HomeController.php` (`index`)
