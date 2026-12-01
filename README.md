# SYNERGY 2026 · United University

Website for SYNERGY 2026, the annual fest of United University, Prayagraj (5–6 December 2026, with Sachin-Jigar live at Star Night on 6 December).

Live site: https://ashutosh26-uu.github.io/senergy2026/ (the same build also runs on any other domain, see *Host on another domain*)

## Stack

- **React 18** + **Vite**
- **React Three Fiber** (`@react-three/fiber`, `drei`, `postprocessing`) for the real-time 3D concert stage the camera flies through as you scroll
- Plain CSS (`src/styles.css`)

## What's inside

- 3D stage with moving-head lights, lasers, an LED wall, a crowd that bounces on a 126 BPM beat, and bloom (desktop)
- Countdown, SYNERGY 2026 events with search, day filters, saved picks, live registration deadlines, a schedule view, add-to-calendar and share
- Star Night, past editions (glimpses + full SYNERGY 2025 / 2024 galleries), campus photo ring, venue map and contact

## Project layout

```
src/
  App.jsx              page shell, lazy-loads the 3D stage
  three/Stage.jsx      the 3D stage (React Three Fiber)
  three/shared.js      scroll/pointer state shared with the stage
  components/          sections (Events2026, Archive, Venue, CampusRing, ...) and shared UI (viewer, modal, toast)
  data/                events, galleries and site settings
public/assets/         photos, flyers and logos (served as-is)
```

Event details live in `src/data/events2026.js`; fest dates in `src/data/site.js`.

## Develop

```bash
npm install
npm run dev
```

Then open http://localhost:5173/

## Deploy

Every push to `main` builds the site and publishes it to GitHub Pages through `.github/workflows/deploy.yml` (Pages source: GitHub Actions).

## Credits

Photos, flyers and videos: United University, Prayagraj.

Built by [REASONATEAI](https://reasonateai.com/).

## Host on another domain (for example a college `.edu.in` site)

The build uses relative paths, so the `dist/` folder works as it is at the root of a domain
(`https://synergy.example.edu.in/`) or inside a folder (`https://www.example.edu.in/synergy/`). Nothing in the code names the domain.

**Option A: copy the files to the college web server**

```bash
npm ci
npm run build
```

Upload everything inside `dist/` (including the `gate/`, `assets/`, `fonts/` and `static/` folders) to the web folder.
Any static web server works (Apache, Nginx, IIS, cPanel). It must serve over **HTTPS**, because the pass camera and the gate
scanner camera only work on HTTPS pages.

**Option B: keep GitHub Pages and point the college subdomain at it**

1. College IT adds a DNS record: `CNAME  synergy  ->  ashutosh26-uu.github.io`
2. In the repo: Settings -> Pages -> Custom domain -> `synergy.example.edu.in`, then tick **Enforce HTTPS**.
3. Pushes to `main` keep deploying as before.

**Pages on the site**

| Page | Path |
|---|---|
| Website | `/` |
| Gate scanner (guards' phones) | `/gate/` |
| Admin dashboard | `/gate/admin.html` |

**After moving to a new domain**

- The pass server (Google Apps Script) accepts requests from any domain, so it needs no change.
- Passes already downloaded keep working: the QR code holds only the signed pass, not the website address.
- Gate phones and admin logins are saved per website address. On the new domain, log in to the admin dashboard again
  (the server URL is filled in already) and open each gate's setup link or QR again on the guard's phone.

