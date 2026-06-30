# Banglalink FIFA Ad Sales Portal

Interactive prototype of the Toffee Ad Sales Portal — built for Banglalink's FIFA World Cup 2026 ad sales workflow.

## What's inside

- **Inventory Planner** — Browse and filter FIFA ad placements by objective, platform, audience, and match moment. Add to a campaign basket.
- **Campaign Builder** — Build a structured campaign requisition, set flight dates, budget, audience preferences, and creative notes.
- **Approval Console** — Banglalink internal control room: operational review checklist, inventory & availability confirmation, pricing confirmation, manual activation, and reporting source management.
- **Campaign Report** — Post-campaign delivery report with verdict, hero metrics, placement fill rate, requested vs. delivered audience, match moment split, brand lift results, and export actions.

## Deploy to Vercel

### Option 1: Vercel CLI

```bash
npm i -g vercel
vercel --prod
```

### Option 2: Vercel dashboard

1. Push this repo to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new).
3. Import the repository.
4. Framework preset: **Other** (static).
5. Build command: *(leave blank)*
6. Output directory: *(leave blank or `.`)*
7. Click **Deploy**.

## Local preview

Open `index.html` directly in any browser — no build step, no server required. The file is fully self-contained.

## Stack

Single-file HTML/JS — no framework, no bundler, no npm dependencies. The prototype runs entirely in the browser from `index.html`.
