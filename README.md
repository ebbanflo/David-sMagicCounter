# The Millennium Calendar — Counter

An installable phone PWA for tracking time counters on *The Millennium Calendar* (Lost Caverns of Ixalan).

## Features

- Counter starting at zero, with `+` / `−` stepping by a chosen amount
- Editable amount field plus 1 / 2 / 3 / 5 / 10 presets, and an **Add X Counters** button
- **Double the Counters** button, with the resulting value previewed on the button
- The next 3 possible doubles listed underneath, flagged in red once they cross the card's 1,000 threshold
- Progress bar and "N more until the end" readout toward 1,000
- Sacrifice banner at 1,000+ counters
- Undo and Reset; state persists across reloads via `localStorage`
- Works fully offline once loaded (service worker), dark souls / Elden Ring styling

## Install on a phone

Open the GitHub Pages URL, then **Share → Add to Home Screen** (iOS) or **Install app** (Android). It launches fullscreen with no browser chrome.

## Enabling GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → pick this branch, folder `/ (root)`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Entire app — markup, styling, and logic |
| `manifest.webmanifest` | PWA metadata (name, icons, standalone display) |
| `sw.js` | Service worker, cache-first offline support |
| `icon-192.png`, `icon-512.png` | Home screen icons |
