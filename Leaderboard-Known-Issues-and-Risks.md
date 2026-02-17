# Leaderboard Known Issues and Risks

## Current Risks Found in Code

### 1) Potential bug in `getLastPlayedAt`

File: `src/Controller/HomeController.php:317`

- Method initializes `$resultt = [];` but later pushes into `$result[]`.
- This should be validated/fixed because it can lead to undefined variable behavior.

### 2) Encoding artifacts in templates

Files include mojibake characters (for example `—`, `Ø`, `👑`).

- `templates/home/index.html.twig`
- `templates/home/show_session.html.twig`
- `templates/home/show_player.html.twig`
- `assets/app.js`

Risk: inconsistent rendering, readability, and translation quality.

### 3) Hardcoded year logic

File: `src/Controller/HomeController.php:82`

- Threshold logic special-cases `2025` and defaults otherwise.
- As seasons grow, this should move to config or persistence.

### 4) Hardcoded countdown target date

File: `src/Controller/HomeController.php:96`

- Target date is fixed to `2026-12-29 19:00:00`.
- Risk: stale UI without code deploy.

### 5) Category definitions duplicated in multiple places

Repeated category lists exist in:

- `calculateScoreTable`
- `calculateDeltas`
- `templates/home/show_session.html.twig`
- `templates/home/show_player.html.twig`

Risk: drift when adding/removing categories.

## Testing Gap

Current automated tests are minimal (only `tests/bootstrap.php` exists).

Recommended first tests:

1. Unit tests for `Scoring::pointsForPlacement`
2. Unit tests for sorting/tie-break behavior
3. Unit tests for delta calculations with/without bot seats
4. Integration test for year filtering and qualification split
5. Snapshot-like rendering checks for key Twig leaderboard rows
