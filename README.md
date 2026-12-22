# Timer

A clean, full-screen, zero-dependency timer suite that runs directly in the browser and persists all customization in `localStorage`.

## Modes
- **Stopwatch** — Hundredths precision, laps & splits, fastest (green) / slowest (red) highlights
- **Countdown** — Quick presets (`30s`–`30m`) plus custom minutes/seconds and Web Audio chime
- **Visual** — Classic shrinking color disc timer with minute ticks
- **Pomodoro** — Focus / Short Break / Long Break cycles with customizable durations
- **Interval** — Configurable Work / Rest / Rounds repeat timer
- **Random** — Pick a min/max range for a surprise countdown (with optional hidden countdown mode)
- **Clock** — Large live local clock with `12h`/`24h` toggle

## Customization (saved in `localStorage`)
- **Size slider** (`50%`–`240%`) at the bottom dock to fill the entire screen
- **Dark / White theme** toggle (`T`)
- **Accent colors** (Blue, Red, Green, Amber, Violet, or **No color** to hide the minute progress ring)
- **Display size** slider plus double-click / double-tap the percentage to type a value (`50%`–`240%`)
- **Ring toggle** (`V`) and **Sound alert toggle**

## Shortcuts
- `Space` — Start / Pause (or click the time)
- `L` — Lap (Stopwatch)
- `R` — Reset
- `F` — Fullscreen
- `T` — Dark / White theme
- `V` — Toggle ring
- `+` / `-` — Scale size up / down
- `1`–`7` — Switch modes

## Deploy on Cloudflare Pages
This is a pure static site with no build step:
1. In Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. Select `andepants/timer`
3. Leave **Build command** empty and set **Build output directory** to `/`
