# 🎯 Darts Score Pro

An interactive darts scorer for 301 / 501 / 701 (two players): a clickable dartboard with automatic multiplier detection, checkout hints, turn history, sound & haptic feedback, and automatic game saving right in the browser.

**Single file, no build step, no dependencies** — open it with a double click or serve it straight from GitHub Pages.

Demo: https://miketests.github.io/dart-dashboard

## ✨ Features

- **Interactive dartboard** — click rings and sectors; single / double / triple / bull are detected automatically.
- **Sector marking** — every dart of the current turn outlines its sector with a white-orange dashed contour; click a marked sector again to remove that dart. Once three darts are in, further sectors highlight in gray.
- **Number input** — an alternative pad: pick a multiplier, then a sector (handy on phones and with a keyboard).
- **Checkout hint** — suggests a finishing combination for the active player (double-out aware), e.g. 40 → `D20`, 170 → `T20 · T20 · Bull`.
- **501 rules** — three darts per turn, bust logic, optional double-out.
- **Stats** — remaining score, 3-dart average, best turn, number of 100+ turns.
- **Turn history** and **undo** of the last completed turn.
- **Game saving** — progress is stored on the device (localStorage) and restored on return.
- **Sound & haptics** — feedback on throws, scoring, bust and win (can be turned off).
- **RU / EN** — interface language switch.
- **Fully responsive** — desktop, tablet and phone; large touch targets; keyboard accessible.
- **Onboarding** — a short first-run guide plus a "How to play" reference.

## 🚀 Run & host

### Locally
Just open `index.html` in a browser — nothing else required.

### GitHub Pages
1. Put `index.html` in the repository root (branch `main`).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Branch `main`, folder `/ (root)` → **Save**.
4. After a minute the site is live at `https://<username>.github.io/<repo>/`.

> Fonts are loaded from Google Fonts (needs internet). Everything else is offline inside the file.

## 🎮 Controls

| Action | How |
|---|---|
| Record a hit | Click the board or the number pad |
| Remove a marked sector | Click it again |
| Remove the last dart | "Remove dart" button |
| Score the turn | "Score turn" button |
| Undo the turn | "Undo turn" button |
| New game | "New game" button at the top |
| Switch language | RU / EN toggle |

The board is keyboard accessible: sectors are focusable with `Tab` and triggered with `Enter` / `Space`.

## 🛠️ Tech

Vanilla HTML/CSS/JS, Space Grotesk + Space Mono fonts. The board is built as an interactive SVG; game state is kept in `localStorage`. No external libraries, no build step.

## 📄 License

MIT — use and modify freely.
