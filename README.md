# Sleeping Well · 睡眠记录

A simple, private sleep diary that runs in your browser. Take a minute to log last night's sleep, and see over time which habits affect it. The interface is in Chinese.

**Try it:** https://lambent-axolotl-b1ee3a.netlify.app

## Features

- Log bedtime, wake time, sleep quality (1–5 stars), how you felt on waking, and notes
- Track habits: sleep medication, naps, exercise and meditation
- See average duration and quality, plus a chart, for your 7 most recent records
- Compare your sleep with and without naps, exercise and meditation
- Edit or delete past records
- Export to JSON or CSV, and restore from a JSON backup
- Install it to your home screen and use it offline

## Your data

Records are stored only in your browser (`localStorage`). There is no account, and the app doesn't upload your records.

This also means they don't sync between devices, and clearing your browser data deletes them. **Export a JSON backup regularly.** Importing a backup replaces all current records; it does not merge them.


## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and logic |
| `sw.js` | Service worker for offline support |
| `manifest.webmanifest` | App name, icons and install settings |
| `icon-*.png`, `apple-touch-icon.png` | App icons |
| `使用说明.txt` | Release notes and update steps (Chinese) |

## Deploy

This is a static site, so any static host works. On Netlify, leave the build command empty and publish the repository root.

If you change the icons or manifest, update `CACHE_NAME` in `sw.js` and the `?v=` numbers in `index.html`, `sw.js` and `manifest.webmanifest`, so returning visitors get the new files.
