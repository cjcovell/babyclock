# Baby Clock

**Version** 1.0 · **Date** 2026-12-21 22:34 EST · **Author** CJ Covell · **Drafted with** Claude Code (Claude Fable 5.2)

A mission-control countdown to an estimated due date. Static files, no build step, served by GitHub Pages at https://cjcovell.github.io/babyclock/.

## Display modes

- **Auto** (default). Follows the window: one column on a phone in portrait, two columns on anything wider, capped at 1440 px and centered on a desktop.
- **16:9**. A fixed 16:9 stage, letterboxed on black, for AirPlay to a TV. The controls fade after 4 seconds without input and come back on a tap or mouse move. The page asks the browser to keep the screen awake.

Switch with the Auto / 16:9 button. The choice is saved on the device. A link can force a mode, and that wins over the saved choice:

- `?mode=tv` opens in 16:9
- `?mode=auto` opens in Auto

## iPhone

iPhone Safari cannot make a page full screen. To lose the browser bars, open the site in Safari, tap Share, then Add to Home Screen. Open `?mode=tv` first if you want the icon to start in 16:9.

## Changing the dates

Both dates are constants at the top of the script in `index.html`: `LMP` (day 0) and `DUE` (the countdown target). They are written as UTC instants for midnight Eastern. Milestones are the `data-day` values on the event rows, counted in days from `LMP`. The dates shown in the milestone rows and the target line are plain text, so change them to match.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page: markup, styles, script |
| `manifest.webmanifest` | Home Screen web app settings |
| `manifest-tv.webmanifest` | Same, but starts in 16:9. Used when the page is opened with `?mode=tv` |
| `icons/` | Home Screen icons at 180, 192 and 512 px |
