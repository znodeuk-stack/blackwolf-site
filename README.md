# Black Wolf Ballistics — landing page

A single-page, static marketing site for the Black Wolf Ballistics Android app.

## Structure

```
blackwolf/
  index.html              self-contained landing page (no build step, no dependencies)
  assets/
    hero-framed.png        device-framed hero shot used above the fold
    logo/
      logo.svg             app mark, redrawn from app/src/main/res/drawable/ic_launcher_foreground.xml
    screenshots/
      01-wez.png            Hit Probability (WEZ) analysis
      02-solver-holdover.png Solver — Holdover
      03-solver-table.png    Solver — Table
      04-solver-graph.png    Solver — Graph
      05-solver-reticle.png  Solver — Reticle
      06-environment.png     Environment / weather input
```

All screenshots are real captures from the running app (not mockups).

## Colors

Pulled from `app/src/main/res/values/colors.xml` so the site matches the app:

| Token | Hex |
|---|---|
| wolf_grey_950 | `#0E1013` |
| wolf_grey_900 | `#15181C` |
| steel_blue_400 | `#5C8AA6` |
| steel_blue_200 | `#A9C6D6` |
| off_white | `#E8EAED` |

## Viewing locally

Open `index.html` directly in a browser, or serve the folder:

```
npx serve blackwolf
```

## Updating copy

Feature copy is sourced from the app's actual navigation and screens (Solver, Rifles,
Environment, Sessions, Settings, WEZ analysis) — update `index.html` in step with the app
if the feature set changes.
