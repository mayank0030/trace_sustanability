# Trace — Factory Sustainability Tracker

Track water, electricity, fuel, and waste per production batch. Get a sustainability score out of 100. Export PDF report cards for buyers.

Built for a 72-hour hackathon. Designed for Indian SME manufacturers — works on 2GB RAM Android phones over 4G. No login required.

## What it does

- **Batch Setup** — Create production batches with type, units, raw material
- **Resource Log** — Tabbed form to log water, electricity, fuel, and waste entries per batch
- **Report Card** — Per-unit resource metrics, score breakdown, observation, A4 PDF export
- **Sustainability Score** — Starts at 100, deducts for water overuse, electricity overuse, fuel usage, waste disposal method, tanker water
- **Trend Dashboard** — Line chart of scores over time, top/bottom 3 batches table

## Tech Stack

React + Vite + Tailwind CSS + Firebase Firestore + Recharts + jsPDF

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:5173, go to Verify page, click "Seed Demo Data" to load 20 sample batches across 3 factories.

## Deploy

Push to GitHub → connect to Netlify. The `netlify.toml` has everything you need. Or just drag `dist/` folder to app.netlify.com/drop.

## Built for

Wooble Hackathon 2026
