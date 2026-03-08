# 🦶 AchillesRehab

A personal Achilles tendon rehabilitation PWA (Progressive Web App) — installable on iPhone directly from Safari, works offline, saves all progress locally on your device.

## Features

- **12-week rehab program** — 4 phases based on the Alfredson eccentric protocol + Silbernagel pain-monitoring model
- **Guided sessions** — walks through every exercise with set/rep counters, hold timers (with per-rep countdown), and 30s rest timers
- **Pain-adaptive** — rates your pain after each session (0–10) and automatically adjusts next session's load
- **Resume interrupted sessions** — leave for a call, switch apps, lock your screen — picks up exactly where you left off (up to 4 hours)
- **Data backup** — export/import your progress as JSON; migrate safely across app updates
- **PWA** — installs to home screen on iPhone/Android, runs fullscreen, works offline

## Tech Stack

Pure vanilla HTML + CSS + JS — zero dependencies, zero build step. Single `index.html` file.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Entire app — all HTML, CSS, JS in one file |
| `manifest.json` | PWA manifest — name, icons, display mode |
| `sw.js` | Service worker — offline support, network-first caching |
| `_redirects` | Netlify routing — serves index.html for all routes |
| `_headers` | Netlify headers — cache control |
| `icon-*.png` | App icons for home screen |

## Deploy to Netlify

1. Push this repo to GitHub
2. Go to [app.netlify.com](https://app.netlify.com) → **Add new site → Import from Git**
3. Select this repo — no build command needed, publish directory is `/`
4. Deploy — live in ~30 seconds

Every push to `main` auto-deploys. Your progress data lives in the browser's `localStorage` and is **never affected by redeployments**.

## Install as iPhone App

1. Open your Netlify URL in **Safari** on iPhone
2. Tap the **Share** button (box with arrow)
3. Tap **Add to Home Screen**
4. Tap **Add**

The app now has its own icon, runs fullscreen, and works offline.

## Evidence Base

- **Alfredson eccentric protocol** — the gold standard for mid-portion Achilles tendinopathy
- **Silbernagel pain-monitoring model** — pain ≥7/10 reduces load 20%, pain ≤2/10 adds 2 reps, pain 3–6 holds steady

## Data Storage

All data is stored in `localStorage` under the key `ar_pwa_v1`. It includes:
- Session log (date, pain score, exercises completed)
- Current phase and plan (with any custom rep adjustments)
- Per-exercise progress history

Use the **Stats → Data & Backup** screen to export/import your data as a JSON file.
