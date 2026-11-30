<div align="center">
  <img src="public/logo.png" alt="गतिFlow logo" width="140">

# गतिFlow

A traffic control room dashboard for a city: live congestion on the map, camera feeds per junction, and manual signal control, on one screen.

</div>

## What it does

| Page | What you see |
|---|---|
| **Live map** | Leaflet + OpenStreetMap with TomTom's live flow layer. Road segments are coloured by how far current speed has dropped below free-flow speed. Double-click to pick a 1 km area to watch. |
| **Cameras** | Up to two junction feeds side by side, assigned per intersection, expandable to full view. The feeds are recorded clips in `videos/`. |
| **Signals** | Four intersections with a manual RED / YELLOW / GREEN override and a confirmation step before any change. |
| **Analytics, Weather, Emergency, Events** | Dashboard panels for trends, weather impact, incident response and event traffic. |

## What is real and what is simulated

- Real: road geometry (OpenStreetMap) and live traffic flow (TomTom Traffic API).
- Simulated: signal states (they change on their own every 30 to 60 s so the demo moves), camera feeds (recorded clips), and the analytics numbers.
- Not built yet: vehicle detection on the camera feeds and signal timing driven by the data. The name promises AI; this version is the operator's dashboard it would plug into.

## Run it

Needs Node.js 18+.

```bash
npm install
npm run dev
```

Open http://localhost:8080.

## Stack

React 18, TypeScript, Vite, Tailwind, shadcn/ui, Leaflet, TomTom Traffic API.

## Layout

```
src/pages/        Live map, cameras, analytics, emergency, weather, events, settings
src/components/   Dashboard, weather and event panels, shadcn/ui primitives
src/lib/          trafficNodeService.ts: TomTom flow fetch and segment colouring
videos/           Recorded junction clips used as camera feeds
```

## Team

Built by a team of five. Original repository: [nanarigadi/GatiFlow---AI-based-Traffic-Management-System](https://github.com/nanarigadi/GatiFlow---AI-based-Traffic-Management-System). I was one of the main contributors.
