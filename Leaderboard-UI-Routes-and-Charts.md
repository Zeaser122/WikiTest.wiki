# Leaderboard UI Routes and Charts

## Routes and Templates

- `app_home` `/` -> `templates/home/index.html.twig` (`src/Controller/HomeController.php:18`)
- `app_session_show` `/session/{id}` -> `templates/home/show_session.html.twig` (`src/Controller/HomeController.php:117`)
- `app_player_show` `/player/{id}` -> `templates/home/show_player.html.twig` (`src/Controller/HomeController.php:157`)

## Main Leaderboard Table (`index.html.twig`)

Key render zones:

- Qualification badges and thresholds: `templates/home/index.html.twig:25`
- Qualified rows: `templates/home/index.html.twig:86`
- Bot row: `templates/home/index.html.twig:142`
- Unqualified rows: `templates/home/index.html.twig:174`
- Delta columns (`delta_total`, `delta_avg`): `templates/home/index.html.twig:117`, `templates/home/index.html.twig:126`

## Charts Data Bridging

Twig writes JSON into globals, JS consumes those globals on `DOMContentLoaded`.

- `window.stackData`: `templates/home/index.html.twig:276`
- `window.lineChartData`: `templates/home/show_player.html.twig:359`
- `window.pieChartsData`: `templates/home/show_player.html.twig:380`
- `window.spiderChartData`: `templates/home/show_player.html.twig:397`

JS consumers in `assets/app.js`:

- Stacked bar mount: `assets/app.js:26`
- Countdown: `assets/app.js:55`
- Pie charts: `assets/app.js:171`
- Radar/spider chart: `assets/app.js:180`
- Line chart: `assets/app.js:334`

## UI Data Flow Diagram

```mermaid
flowchart LR
  A[HomeController payload] --> B[index.html.twig]
  B --> C[window.stackData]
  C --> D[assets/app.js mountStackedBar]

  E[showPlayer payload] --> F[show_player.html.twig]
  F --> G[window.lineChartData]
  F --> H[window.pieChartsData]
  F --> I[window.spiderChartData]
  G --> J[assets/app.js line chart]
  H --> K[assets/app.js pie charts]
  I --> L[assets/app.js radar chart]
```

## Common UI Change Points

- Change ranking columns/labels: `templates/home/index.html.twig`
- Change session detail categories table: `templates/home/show_session.html.twig`
- Change player chart layout/cards: `templates/home/show_player.html.twig`
- Change chart styles/behavior: `assets/app.js`
