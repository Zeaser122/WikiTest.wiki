# Leaderboard Change Playbook

## Fast Triage Map

If a bug arrives, use this map first.

- Wrong points per placement:
- `src/Service/Scoring.php:7`

- Wrong player totals / average / bot totals:
- `src/Controller/HomeController.php:348` (`calculateScoreTable`)
- `src/Controller/HomeController.php:534` (`calculateDeltas`)

- Wrong ranking order:
- `src/Controller/HomeController.php:297` (`sortScoreTable`)

- Wrong qualified/unqualified split:
- `src/Controller/HomeController.php:82` (year-based threshold)
- `templates/home/index.html.twig:86` and `templates/home/index.html.twig:174`

- Last played day delta seems incorrect:
- `src/Controller/HomeController.php:317` (`getLastPlayedAt`)

- Missing/incorrect chart data:
- Producer in controller: `src/Controller/HomeController.php:241`, `src/Controller/HomeController.php:925`, `src/Controller/HomeController.php:970`, `src/Controller/HomeController.php:1027`
- Twig globals: `templates/home/index.html.twig:276`, `templates/home/show_player.html.twig:359`
- Renderer: `assets/app.js:26`, `assets/app.js:334`

## Typical Change Scenarios

### 1) New placement system

Update:

- `src/Service/Scoring.php`
- Revalidate:
- `calculateScoreTable`
- `calculateDeltas`
- `calculateAveragePointsDevelopment` (uses internal placements table)

### 2) Add/remove extra-stat categories

Update consistently in these places:

- `ExtraMPJStatistics` fields (`src/Entity/ExtraMPJStatistics.php`)
- `ExtraMPJStatWinners` collections (`src/Entity/ExtraMPJStatWinners.php`)
- Category getter arrays in:
- `calculateScoreTable`
- `calculateDeltas`
- Category arrays in templates:
- `templates/home/show_session.html.twig`
- `templates/home/show_player.html.twig`

### 3) Change qualification policy

Update:

- Threshold switch in `index` (`src/Controller/HomeController.php:82`)
- UI badge wording in `templates/home/index.html.twig:25`

### 4) Change rank tie-breakers

Update only:

- `sortScoreTable` (`src/Controller/HomeController.php:297`)

## Regression Checklist

- Year filter still returns expected sessions (`SessionRepository::findByYear`).
- Bot row still appears correctly when CPU seats exist.
- Deltas appear only for last played day and values are signed correctly.
- Qualified badge/crown assignment still matches ranking + threshold.
- Charts still render without console errors when data is empty.
