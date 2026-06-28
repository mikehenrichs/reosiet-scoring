# CLAUDE.md

Guidance for Claude (or any AI assistant) working on this repository.

## What this is

A single-file score tracker for the family card game **Reosiet** (a *Hearts* variant). The entire application is `reosiet-tracker.html`. There is **no build system, no package manager, no framework, and no network access** — it is intended to run by opening the file directly in a browser, including offline and from a phone home screen.

When making changes, **preserve these properties**. Do not introduce a bundler, npm dependencies, external script/CDN tags, or split the app into multiple files unless explicitly asked.

## File layout

Everything lives in `reosiet-tracker.html`:

- `<style>` — all CSS, using CSS custom properties (`:root`) for the casino/felt theme.
- Markup — two main screens (`#setupScreen`, `#gameScreen`) plus two overlays (`#rulesOverlay`, `#confirmOverlay`), and a `.lang-bar` (`#langBar`) of flag buttons at the end of `<body>`. Static text nodes carry `data-i18n="key"` attributes so they can be localized in place (see i18n below).
- `<script>` — one IIFE (`(function(){ ... })()`) holding all logic. No globals leak.

The page also renders the app logo in the `.logo-banner` using an **inline** copy of the elaborate icon SVG, so the app still displays fully on its own. Separately, the repo ships static icon assets for the browser tab and home-screen install — `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, and `site.webmanifest` — referenced from `<head>` with relative paths. These are **not** required for the app to function; they only need to sit next to `index.html` when hosted. All icon art derives from the Reosiet card-fan motif and uses the same felt/gold/cream/red palette as `:root`.

## How the code is organized (inside the IIFE)

- **State**: a single `state` object (`freshState()`), persisted to `localStorage` under `reosiet_tracker_v1` via `save()` / `load()`. The chosen language is stored separately under `reosiet_lang` (`loadLang()` / `saveLang()`).
  - `state.history` is the source of truth: an array of round records `{ picker, mode, phase, scores:{playerId:delta}, label }`.
  - `state.players` is `[{id, name}]` in **seating order**.
  - `state.settings` holds the (configurable) point values.
- **UI-only variables** (not persisted): `sbView` (`"scores"|"chosen"`), `sbSort` (`"asc"|"desc"|"seat"`).
- **Phase / round helpers**: `phase()` returns `"main" | "final" | "done"`; round counts derive from `state.count`.
- **Render functions**: `render()` is the top-level dispatcher; it calls `renderSetup`, `renderScoreboard`, `renderWinner`, `renderFlow`, `renderHistory`, `renderRules`. The pattern is *recompute derived values from `state` on every render* — never store derived totals.
- **Scoring entry**: `renderEntry()` builds a per-mode form; `updateEntryState()` validates and enables/disables Submit; `submitEntry()` writes a round into `state.history`.
- **Icons**: inline SVG strings (`handsFan`, `heartsFan`, `reoFan`, and the `ICON` map) referenced by `MODE_ICON`. All card icons share the cream face `#fbf5e6` + red border `#b23a33` look. The shared `heartPath` constant **must be declared before the `ICON` object** — it is interpolated into `ICON.kingheart` (and the `heartsFan` icon), so declaring it later throws a temporal-dead-zone `ReferenceError` and breaks the whole IIFE.
- **i18n (English + Dutch)**: a single `STR = { en:{...}, nl:{...} }` dictionary holds every user-facing string. Entries are either plain strings or small functions for the parameterized ones (e.g. `deckLine(n,deck,h)`, `mainPhase(a,b)`, `sliderHint(kind,target)`, `rulesBody(cnt,deck,hearts,s,modesHtml)`). `LANG` (`"en"|"nl"`) selects the active set; `T()` returns `STR[LANG]`; `modeName(key)` returns the localized game name from `STR[LANG].modes`. `applyI18n()` walks every `[data-i18n]` element setting `textContent`, toggles the selected `.lang-btn`, and sets `<html lang>`; `setLang(l)` saves, applies, and re-renders. **All display text must route through `T()` / `modeName()`** — game names come from `modeName(key)`, *not* from `MODES[].name` (the array keeps `key`/color only). Switching language mid-game just re-renders from `state`, so scores are untouched.

## Domain rules that must stay correct

These are the actual game rules — breaking them silently corrupts scoring:

- A full game is `players × 6` rounds: each player picks all **5** games once (main phase), then **1** mandatory Reosiet each (final phase).
- Each round has exactly **8 tricks**. Hearts in play `= players × 2`; there are always **4 queens** and **1 K♥**.
- Default scoring: trick `10`, heart `10`, queen `25`, K♥ `50`, sweep `80`, Reosiet winner `-100`, runner-up `-50`. All read from `state.settings`, never hard-coded at the point of scoring.
- **No hands sweep ("shoot the moon")** applies only to No hands: if one player takes all 8 tricks they choose `−sweep` for themselves *or* `+sweep` for every other player.
- The `×`-style scoring of Flip 7 does **not** apply here — different game; don't confuse the two trackers.
- Lowest total wins. Ties at the top share the win (`renderWinner` lists all players at the minimum total).
- The six scoreboard columns (4 avoidance games + Reosiet `main` + Reosiet `final`) partition all rounds, so they always sum to a player's Score. Keep that invariant if you touch `modeTotal` / `cellFor`.

## Conventions & gotchas

- **No native dialogs.** Use the in-app `askConfirm(message, onConfirm)` helper, not `confirm()`/`alert()` — native modals are suppressed in sandboxed/embedded contexts and made the Reset button appear "dead." Inline messages (e.g. the missing-name warning) update the DOM instead of alerting.
- **No `localStorage` assumptions beyond the one key.** Wrap storage access in try/catch (already done) so the app still runs where storage is unavailable.
- **Re-render, don't mutate the DOM piecemeal.** Most handlers update `state` (or a UI var) then call the relevant `render*` function.
- **Escape user text** with `esc()` whenever interpolating player names into HTML.
- **Icons are SVG strings**; to add/adjust an icon, edit the relevant constant and keep the shared cream/red card styling for visual consistency.
- **Never hard-code user-facing text.** Add new strings to **both** `en` and `nl` in `STR`; static markup gets a `data-i18n` key, dynamic strings go through `T()` (and game names through `modeName()`). One trap: the slider `tally(target)` string must keep the literal `<b id="tallyNum">0</b>` — `updateEntryState()` updates that node by id. Dutch game names are capitalized ("Geen slagen"), and the No-hands sweep is "alles" in Dutch.

## Testing

There is no test framework. Validate changes by:

1. **Syntax-check the JS** without running a browser:
   ```bash
   awk '/^<script>/{f=1;next} /^<\/script>/{f=0} f' reosiet-tracker.html > /tmp/reo.js && node --check /tmp/reo.js
   ```
2. **Open the file in a browser** and play through: add players, run a few rounds of each mode (including a No-hands sweep), reach the end, and confirm the winner banner, Undo, the Scores/Chosen toggle, header sorting, the Rules page, and Reset all behave. Toggle **EN ↔ NL** at the flag bar (mid-game too) and confirm every screen — including the Rules page and the scoreboard headers — switches and that scores survive the switch.
3. Sanity-check scoring logic (e.g. that columns sum to the total, sweep math, phase transitions) with a small standalone Node script mirroring the relevant functions if the change is logic-heavy.

## Common tasks

- **Change a default point value** → `DEFAULT_SETTINGS`, the matching `value="..."` on the settings input, and the fallback in `startGame()`'s `num(...)` call. Keep all three in sync.
- **Adjust an icon** → edit the SVG constant (`handsFan`, `heartsFan`, `reoFan`, or an `ICON.*` entry); it propagates to the game-choice buttons, scoreboard headers, entry titles, and rules page automatically via `MODE_ICON`. If you change the Reosiet motif and want the favicon/app-icon set to match, regenerate the static icon assets from the same artwork and keep the `:root` palette.
- **Tweak the theme** → edit the CSS variables in `:root`.
- **Add / change a piece of text** → edit the matching key in **both** `STR.en` and `STR.nl`; if it's static markup, make sure the element has the right `data-i18n` attribute.
- **Add another language** → add a third key to `STR` (mirroring all keys/functions of `en`), add a flag `.lang-btn[data-lang="..."]` to `#langBar`, and extend the `"en"|"nl"` guards in `loadLang()` / `setLang()`.
- **Add a new configurable rule** → extend `DEFAULT_SETTINGS`, add a settings input, read it in `startGame()`, and use `state.settings` wherever it scores.

## Out of scope (unless asked)

Adding frameworks, build tooling, external assets, analytics, or multi-file structure. The value of this project is that it is one portable, offline HTML file.
