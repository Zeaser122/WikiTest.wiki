# Leaderboard Data Model

## Entity Relationships

```mermaid
erDiagram
  Session ||--o{ Seat : has
  Seat }o--|| Player : player1
  Seat }o--|| Player : player2
  Seat ||--o| ExtraMPJStatistics : stats
  Session ||--o| ExtraMPJStatWinners : winners
  ExtraMPJStatWinners }o--o{ Player : category_winners
```

## Diagram Legend

- `||` = exactly one
- `o|` = zero or one (optional one)
- `|{` = one or more
- `o{` = zero or more
- `A ||--o{ B` means one `A` can have many `B`
- `A }o--|| B` means many `A` can point to one `B`

## Key Entities and Fields

### Session (`src/Entity/Session.php`)

- `playedAt` (`src/Entity/Session.php:21`)
- `rounds` (`src/Entity/Session.php:24`)
- `game_number` (`src/Entity/Session.php:27`)
- `finalGame` (`src/Entity/Session.php:36`)
- `map` enum (`src/Entity/Session.php:39`)
- `seats` one-to-many (`src/Entity/Session.php:32`)
- `extraMPJStatWinners` one-to-one (`src/Entity/Session.php:41`)

### Seat (`src/Entity/Seat.php`)

- `placement` (`src/Entity/Seat.php:25`)
- `stars` (`src/Entity/Seat.php:28`)
- `coins` (`src/Entity/Seat.php:31`)
- `isCpu` (`src/Entity/Seat.php:34`)
- `player1`, `player2` (`src/Entity/Seat.php:38`, `src/Entity/Seat.php:41`)
- `extraMPJStatistics` (`src/Entity/Seat.php:22`)

### ExtraMPJStatistics (`src/Entity/ExtraMPJStatistics.php`)

Contains the per-seat numeric values for each extra category (17 tracked fields).
Those values are used to detect bot category wins and to build player detail statistics.

### ExtraMPJStatWinners (`src/Entity/ExtraMPJStatWinners.php`)

Stores winners per category as many-to-many `Player` collections.
Used for assigning +0.1 bonus points to players in score calculations.

## Repository Queries

- By year: `findByYear` (`src/Repository/SessionRepository.php:24`)
- By player: `findByPlayer` (`src/Repository/SessionRepository.php:42`)
- Final sessions: `findFinalSessions` (`src/Repository/SessionRepository.php:56`)

## Year Selector Contract

- Form type: `src/Form/YearSelectType.php:9`
- Available range: current year down to `2025`
