# Reosiet Score Tracker

A single-file, offline-friendly score tracker for **Reosiet** — a family card game in the *Hearts* family, with a twist. Built as one self-contained `reosiet-tracker.html` page: no build step, no dependencies, no server. Open it in any modern mobile or desktop browser and start scoring.

> **Goal of the game:** finish with the **lowest** total score.

_Current version: **1.2**_

---

## Features

- **4–6 players**, named in clockwise seating order at the start.
- **Guided round flow** — the app tells you whose turn it is to choose a game and greys out games a player has already played.
- **Five games + a mandatory final round**, each scored with the correct rules (including the *shoot-the-moon* sweep in No hands).
- **Slider entry** for the count-based games (No hands / No hearts / No queens), capped so a round total can never be invalid.
- **Configurable points** — every point value can be tweaked on the start screen.
- **Scoreboard table** with one column per game (using card-suit icons as headers) plus a Score column.
  - Toggle between **Scores** (per-game points) and **Chosen** (a check for games already played).
  - Tap **Player** to sort by seating order; tap **Score** to sort by points (high↔low).
- **Round history**, **undo**, and an in-app **Rules** page generated from the current settings.
- **Bilingual (English / Dutch)** — flag buttons at the bottom switch the entire interface, including the Rules page, between English and Dutch. The choice is remembered between visits.
- **Persistent** — everything is saved to `localStorage`, so closing or refreshing the page never loses a game in progress.
- **Casino felt theme** with hand-tuned, inline-SVG card icons.

---

## Quick start

1. Download / clone this repo.
2. Open `reosiet-tracker.html` in a browser. That's it.

### Host it on GitHub Pages

GitHub Pages serves `index.html` by default, so the easiest path is to copy the file:

```bash
cp reosiet-tracker.html index.html
```

Then enable **Settings → Pages → Deploy from branch** (`main`, `/root`) for your repo, and the app will be live at `https://<you>.github.io/<repo>/`.

**Upload the icon files alongside `index.html`** (at the repo root) so the browser-tab and home-screen icons work — they are referenced with relative paths:

```
index.html
favicon.svg
favicon.ico
apple-touch-icon.png
icon-192.png
icon-512.png
site.webmanifest
```

### Custom domain (optional)

To serve the app from an apex domain such as `reosiet.nl`:

1. In **Settings → Pages → Custom domain**, set `reosiet.nl` (this writes a `CNAME` file to the repo root — keep it).
2. At your DNS provider, point the apex domain to GitHub's Pages IPs:
   - **A** records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - (optional) **AAAA** records for `@` → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - (optional) **CNAME** `www` → `@`
3. Once the DNS check passes, tick **Enforce HTTPS**.

### Add to a phone home screen

- **iOS (Safari):** open the site → Share → **Add to Home Screen**.
- **Android (Chrome):** you'll get an install / Add to Home Screen prompt (driven by `site.webmanifest`).

The app icon (a stylized version of the in-app Reosiet card-fan motif) and the standalone display mode come from `site.webmanifest` and the PNG icons.

---

## How the game works

### Setup & dealing

Pick 4, 5, or 6 players. The deck is sized so each player always receives **8 cards**, which means every round has exactly **8 tricks** — more players just means more cards per trick.

| Players | Deck | Tricks | Hearts in play | Queens | K♥ |
|--------:|------|:------:|:--------------:|:------:|:--:|
| 4 | 7–A (32 cards) | 8 | 8  | 4 | 1 |
| 5 | 5–A (40 cards) | 8 | 10 | 4 | 1 |
| 6 | 3–A (48 cards) | 8 | 12 | 4 | 1 |

### Flow of a full game

On each turn (clockwise by seating), the active player chooses one of the five games they have **not** played yet. After every player has played all five, a **final phase** has each player play one mandatory round of Reosiet. That is `players × 6` rounds in total (e.g. 24 rounds for 4 players).

### The five games & default scoring

All values below are defaults and can be changed on the start screen.

| Game | Scoring (penalty unless noted) |
|------|--------------------------------|
| **No hands** | `10` per trick taken (8 tricks → 80). *Shoot the moon:* if one player takes **all 8** tricks, they choose either **−80 for themselves** or **+80 for every other player**. |
| **No hearts** | `10` per heart taken (`players × 2` hearts in play). |
| **No queens** | `25` per queen taken (4 queens → 100). |
| **No king of hearts** | `50` for taking the K♥ (one card, one player). |
| **Reosiet** | **Winner** (first to empty their hand) `−100`; **runner-up** (second) `−50`; everyone else `0`. These reduce the score. |

The six scoreboard columns (the four avoidance games, picked Reosiet, and mandatory Reosiet) always add up to a player's Score.

### Playing a Reosiet round (for reference)

The app only records the **winner** and **runner-up** of a Reosiet round — the cards are played at the table. For completeness, the in-app Rules page describes how Reosiet is played: the opener lays one card whose rank becomes the opening rank for every suit; each player in turn either opens a new suit at that rank or extends a suit's run by one rank up or down; Aces attach only above a King; you must play if you can; and if you can play an Ace you may keep placing cards. The first two players to empty their hands take the winner and runner-up bonuses, and the round ends there.

---

## Settings

Tweakable at the start of every game (defaults shown):

| Setting | Default |
|---------|:-------:|
| Points per trick (No hands) | `10` |
| Points per heart (No hearts) | `10` |
| Points per queen (No queens) | `25` |
| King of hearts | `50` |
| No-hands sweep (all 8 tricks) | `80` |
| Reosiet winner | `-100` |
| Reosiet runner-up | `-50` |

---

## Languages

The app ships in **English** and **Dutch**. Two flag buttons at the bottom of the page (a UK and a Dutch flag, drawn as inline SVG so they render identically everywhere) switch the whole interface live — no reload, and a game in progress keeps all its scores. The selected language is saved separately from the game data, so the app reopens in whatever language you last used.

Dutch game names:

| English | Dutch |
|---------|-------|
| No hands | Geen slagen |
| No hearts | Geen harten |
| No queens | Geen vrouwen |
| No king of hearts | Geen harten heer |
| Reosiet | Reosiet *(unchanged — international)* |

The No-hands sweep is called **"alles"** in Dutch, and the King of Hearts is the **Hartenheer** (shown as H♥).

---

## Tech notes

- **One file.** All HTML, CSS (`<style>`), and JavaScript (a single IIFE) live in `reosiet-tracker.html`.
- **No dependencies, no build, no network.** Plain vanilla JS; all icons are inline SVG.
- **Persistence** via `localStorage`: game state under `reosiet_tracker_v1`, and the language choice under `reosiet_lang`.
- **Confirmations** use a small in-app modal rather than the browser's native `confirm()`/`alert()` (those are blocked in some embedded/sandboxed contexts).
- Tested in mobile and desktop browsers.

---

## Repo contents

```
reosiet-tracker.html   # the entire app (copy to index.html for GitHub Pages)
favicon.svg            # primary browser-tab icon (vector)
favicon.ico            # 16/32/48px tab-icon fallback
apple-touch-icon.png   # 180×180 iOS home-screen icon
icon-192.png           # PWA / Android icon
icon-512.png           # PWA / Android icon
site.webmanifest       # web app manifest (name, theme, icons)
README.md              # this file
CLAUDE.md              # guidance for AI assistants working on the code
```

The icon files are static assets used only for the browser tab and home-screen install; the app itself remains a single self-contained HTML file (the in-page logo also uses an inline copy of the icon, so the app still renders fully on its own).

---

## License

Released under the MIT License. Replace this section with your own license file if you prefer.
