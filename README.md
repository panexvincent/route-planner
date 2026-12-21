# 🧭 Route Planner

A free, open-source route planner PWA built with vanilla HTML/JS/CSS and Leaflet. No build step, no backend, no paid APIs.

**Live app:** Deploy to Netlify (see below) — works offline as an installable PWA.

## Features

- **Search** any place via Nominatim (OpenStreetMap)
- **Multi-stop routes** (up to 12 stops) via OSRM — car, cycling, walking
- **Alternative routes** (up to 3) for two-stop trips
- **Avoid tolls/ferries** via OpenRouteService (free tier, bring your own key)
- **Elevation profile** via Open-Meteo
- **Turn-by-turn** directions with GPX export
- **Drive mode** with GPS navigation:
  - Rotating map (heading-up) with toggle
  - Large maneuver banner with icons, distance, "Then:" preview
  - Live remaining distance / time / ETA
  - Voice prompts at ~400 m and ~100 m before each maneuver
  - Mute & repeat buttons
  - Off-route detection with automatic recalculation
  - Screen wake lock
- **Saved routes** — save, load, rename, delete (up to 30, stored locally)
- **Export/import** saved routes as JSON (share between devices)
- **PWA** — installable, offline shell, maskable icons, safe-area support
- **3 map layers** — Standard (tile.openstreetmap.de), CyclOSM, OpenTopoMap

## Quick start (local)

```bash
# Clone or download this repo, then:
cd route-planner
python -m http.server 8000
# Open http://localhost:8000
```

> **Note:** Geolocation (GPS) only works on `https://` or `localhost`. Opening `index.html` directly via `file://` will work for planning but **not** for drive mode. This is a browser security restriction — not fixable in code.

## Deploy to Netlify (free)

### Option A: Git-based auto-deploy (recommended)

1. **Push to GitHub:**
   ```bash
   git init
   git add -A
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/route-planner.git
   git push -u origin main
   ```

2. **Connect to Netlify:**
   - Go to [netlify.com](https://netlify.com) and sign in with GitHub
   - Click **"Add new site" → "Import an existing project"**
   - Select your `route-planner` repo
   - Build settings (auto-detected, but verify):
     - **Build command:** (leave empty)
     - **Publish directory:** `/` (or `.`)
   - Click **"Deploy"**

3. **Done!** Netlify gives you a live URL like `https://your-app.netlify.app`. Every push to `main` auto-deploys.

### Option B: Netlify Drop (no git needed)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `route-planner` folder onto the page
3. Get your live URL instantly

> To update: drag a new version of the folder onto the same site.

## Free API keys (optional)

| Service | Used for | Free tier | How to get |
|---------|----------|-----------|------------|
| [OpenRouteService](https://openrouteservice.org/dev/#/signup) | Avoid tolls/ferries, more alternatives | 2,000 req/day | Sign up → paste key in app |
| Nominatim | Place search | 1 req/s | No key needed |
| OSRM (routing.openstreetmap.de) | Routing | Fair use | No key needed |
| Open-Meteo | Elevation | 10,000 req/day | No key needed |

All keys are **user-pasted** and stored **only in your browser's localStorage**. Nothing is hardcoded or sent to a server.

## Project structure

```
route-planner/
├── index.html              # The entire app (HTML + CSS + JS)
├── manifest.webmanifest    # PWA manifest
├── sw.js                   # Service worker (offline shell cache)
├── icons/
│   ├── icon-192.png        # PWA icon
│   ├── icon-512.png        # PWA icon (large)
│   ├── icon-maskable-*.png # Maskable icons (Android adaptive)
│   ├── apple-touch-icon.png# iOS home screen icon
│   └── favicon-32.png      # Browser tab icon
└── README.md
```

## Testing drive mode locally

1. Start a local server: `python -m http.server 8000`
2. Open `http://localhost:8000` in Chrome/Edge
3. Open DevTools (`F12`) → **Sensores** (three-dot menu → More tools → Sensors)
4. Under **Location**, select a preset city or enter custom coordinates
5. Plan a route, click **"Start drive mode"**
6. Update the simulated location to see navigation in action

## Browser support

| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| Routing / Search | ✅ | ✅ | ✅ | ✅ |
| Drive mode (GPS) | ✅ | ✅ | ✅* | ✅ |
| Voice prompts | ✅ | ✅ | ✅ | ✅ |
| Wake lock | ✅ | ❌ | ✅ | ✅ |
| PWA install | ✅ | ✅ | ✅ | ✅ |
| Map rotation | ✅ | ✅ | ✅ | ✅ |

\* iOS Safari requires HTTPS for geolocation. Wake lock is not supported on iOS < 16.4.

## Data & privacy

- **No accounts, no tracking, no analytics.**
- Saved routes and settings live in your browser's `localStorage` only.
- API keys you paste are stored locally and sent only to their respective services.
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.

## Backlog / future ideas

- [ ] Live traffic via TomTom Traffic API (free tier, user-keyed)
- [ ] Government open data overlays (NDW Netherlands, DE Autobahn)
- [ ] Proper transit routing (regional GTFS source needed)
- [ ] Round-trip option and multi-stop optimization (nearest-neighbor TSP)

## License

MIT — do whatever you want with it. Map data and routing services have their own terms (see links above).
