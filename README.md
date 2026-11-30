# Fantastic Battles — Online Army Builder & Battle Companion

An unofficial, fan-made, zero-dependency web application for building, validating, comparing, playing, sharing, and printing **Fantastic Battles** armies.

## Features

- **Complete Rules Engine**: All 12 base profiles (5 standalone characters + 7 company types), all 53 traits with automatic stat modifiers and bidirectional incompatibility enforcement, all 14 relics (including Mage-only restrictions), all 8 strategies (including *Cloaks and Daggers* unlocking a 2nd Rogue), and all 10 spells with automatic spell-level budgets.
- **38 Built-in Faction Presets (25 Fantasy + 13 Historical)**: Generic fantasy & historical army templates (High Elves, Human Empire, Infernal Dwarfs, Undead, Orcs, Goblins, Ogres, Saurian Legions, Dark Elves, Eastern Shogunate, Mongols, Free Company Mercenaries, Free Men, Inquisitors of the True Faith, Infernal Legions, Pastoral Halflings, Burgher Halflings, Dwarven Kingdoms, Ziggurat Dwarves, Wyld Elves, Beastfolk, Ratkin Hordes, Shadow Legions, The Bacchae, Children of the Mist, plus 13 Historical hosts) — plus **My Presets** for saving your own custom faction templates.
- **Saved Armies Library & Custom Presets**: Save changes, save copies, manage saved armies, reorder units via buttons or drag-and-drop, duplicate units with automatic sequential numbering (`Unit 2`, `Unit 3`, …), and undo/redo (`Ctrl+Z` / `Ctrl+Y`).
- **Live Tabletop Battle Mode & Pre-Game Helper**: Track turns, activations, Resolve pips per base, Scattered vs Break Point, Reload, Warbeasts, Stimulants, Summon Pool, and Prophesy dice.
- **Side-by-Side Army Comparison (Matchup Balance View)**: Compare any two saved armies or faction presets across points, bases, durability, melee, shooting, magic, mobility, special threats, and tactical notes.
- **Unit-Type SVG Icons**: 17 crisp tabletop unit-type icons (bow & arrow, horse head, shields, spears, artillery, dragons, magic, etc.) with automatic detection and manual override.
- **Printable Battle Sheet & Cut-Out Stat Cards**: Ink-friendly roster sheets with optional Rules Appendix, plus printable cut-out tabletop Unit Stat Cards with Resolve checkboxes.
- **Online-Ready Persistence & Sharing**: Saves automatically in `localStorage`, exports/imports JSON backups, copies formatted plain-text rosters, and generates self-contained shareable URL links (`#army=...`).
- **Dark & Light Themes**: Charcoal & Gold War-Table (dark default) and Field Ledger (light).

## Offline Use & Installation

The **Fantastic Battles Army Builder** is an offline-capable Progressive Web App (PWA). Once you open [fantastic-battles-army-builder.pages.dev](https://fantastic-battles-army-builder.pages.dev) once while connected to the internet, your browser automatically caches the app, rules, and faction presets locally. All saved armies are stored privately on your device.

### Google Chrome & Microsoft Edge
* **Desktop (Windows, macOS, Linux):** Click the **Install** icon (a monitor with a downward arrow) on the right side of the address bar—or open the browser menu (`⋮` in Chrome / `⋯` in Edge) and select **Install Fantastic Battles** (or **Apps → Install this site as an app**). The builder will open in its own standalone window and add a desktop or Start menu shortcut.
* **Android:** Tap the `⋮` menu in the top-right corner, select **Install app** (or **Add to Home screen**), and confirm **Install**.

### Safari (iPhone, iPad & macOS)
* **iOS / iPadOS:** Open the link in **Safari**, tap the **Share** button (square with an upward arrow), scroll down to **Add to Home Screen**, and tap **Add**. *(Tip: Open the app once while online every few weeks so iOS keeps the offline cache active.)*
* **macOS:** Open the link in **Safari** and choose **File → Add to Dock** from the top menu bar.

### Opera
* **Android:** Tap the `⋮` menu, select **Add to Home screen** (or **Install**), and confirm to add a standalone icon to your home screen.
* **Desktop (Opera One / Opera GX):** Desktop Opera does not include a standalone app-window installer, but offline mode still works inside a regular tab. Open the site once while online, click the **Heart** icon on the right side of the address bar (`Ctrl+D` / `Cmd+D`), and save it to your **Speed Dial** or **Bookmarks Bar**. You can then launch it from there anytime without an internet connection.

> **Note on downloading the GitHub ZIP:** Because the app uses standard ES JavaScript modules, opening `index.html` directly from an unzipped local folder (`file://`) is blocked by browser security policies. Use the browser caching/installation steps above for zero-setup offline play, or run a lightweight local web server if launching from source files.

## Running Locally

Because the app uses standard ES modules, serve the folder with any static HTTP server (such as Python):

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Hosting Online

This is a 100% static web application (HTML, CSS, JS, SVG) with no backend or build step required. Deploy the web application files (`index.html`, `styles.css`, `app.js`, `data.js`, `engine.js`, `battle.js`, `compare.js`, `icons.js`, `favicon.svg`, `manifest.webmanifest`, `sw.js`) to any static host such as **Cloudflare Pages**, **GitHub Pages**, **Vercel**, or **Netlify**.

## Credits & Official Rules

- **Fantastic Battles** ruleset created by **Nic Wright** ([Irregular Wars](https://irregularwars.com)) — purchase the official rulebook and download official supplements at [irregularwars.com/pages/downloads](https://irregularwars.com/pages/downloads).
- Inspired by **Mike Wilson's** community Excel Army Builder spreadsheet available on the Irregular Wars downloads page.

---

*Disclaimer: This is a free, non-commercial, unofficial fan-made companion tool for Fantastic Battles. All included faction templates use generic fantasy and historical archetypes.*
