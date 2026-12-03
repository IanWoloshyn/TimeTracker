# Time Tracker (v1.0)

A single-file, offline time tracker for logging an 8-hour workday across color-coded folders and work codes, with zero setup or backend required.

## Quick Start

Double-click `index.html` to open it in any modern browser (`file://`). No installs, servers, or internet connection needed.

## How It Works

1. **Set up Folders & Work Codes (`F`):** Group your work into color-coded parent folders and task sub-codes. Drag handles to reorder or archive old folders.
2. **Log & Adjust Time:** Click and drag on the 12-hour AM/PM timeline to create a block (snaps to 15-minute increments), or click **+ Log Time** (`N`). Drag blocks to move them, drag top/bottom edges to resize, or click any block to edit notes and set up **recurring entries** (such as weekday stand-ups).
3. **Track Your 8-Hour Workday:** Switch between **Daily (`1`)**, **Weekly (`2`)**, and **Monthly (`3`)** views. Totals automatically convert raw minutes into hours (rounded to `0.08 hr` steps) and 8-hour workdays (`480 min = 1.00 day`), with a live progress bar and folder/code analytics breakdown.

## Data Storage & Moving Between Computers

- Everything saves automatically in your browser's local storage (`Saved Locally`) and never leaves your computer.
- Click **Export JSON** to download a backup (`time-tracker-YYYY-MM-DD.json`).
- Click **Import / Backup** (`E`) on another computer or browser to load your `.json` file (or paste JSON) and click **Validate & Import JSON** to restore your data.

## Under the Hood

- **Zero-Dependency Single File:** All styles, markup, modals, and vanilla JavaScript live inside `index.html`—no frameworks, build step, or network requests.
- **State & Storage (`AppStore`):** A lightweight store manages `folders`, `codes`, `entries`, and active view state. Every edit immediately persists to browser `localStorage` and triggers a UI re-render; JSON imports are checked by `validateAppState()` before overwriting state.
- **Exact Time Math (`TimeMath` & `AnalyticsEngine`):** Entries are stored as raw integer minutes (`startMinute`, `durationMinutes`) snapped to 15-minute increments. Rollups sum raw minutes first, then convert to 8-hour workdays (`minutes / 480`) and `0.08 hr` (`0.01 day`) steps to avoid rounding drift.
- **Timeline Interactions:** The Daily view renders 96 quarter-hour slots (`24 hrs × 4`) using pointer events for drag-to-create, move, and resize with edge auto-scroll, plus an overlap layout pass (`computeEntryOverlapLayout`) that places concurrent blocks side by side.

## Keyboard Shortcuts

`N` log time · `F` folders & codes · `E` import/backup · `1`/`2`/`3` Daily/Weekly/Monthly · `T` today · `←`/`→` prev/next period · `?` shortcuts & 8h math guide · `Esc` close modal
