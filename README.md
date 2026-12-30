# CloudWise — Architecture Diagram

**The CloudWise sizing bench**: an interactive isometric working model of the CloudWise cloud-cost advisor — one Next.js deploy on Vercel Hobby, a pure TypeScript advisor engine, and Neon Postgres.

Open **`index.html`** (or the deployed site) and **click the bench** (or focus it and press `Enter` / `Space`) to run a request through the whole system.

## What the diagram shows

| On the bench | In CloudWise |
|---|---|
| Intake console with 24-hour traffic bars, template keys and the lit Estimate key | Browser UI: workload sliders, templates, estimator form |
| Conveyor + API gate (`/api/estimate`) | Next.js route handlers on Vercel serverless functions |
| Hopper with a plain-English slip | `/api/parse` workload parser |
| Advisor engine with five knurled rate rollers (I, R, P, S, O) | The five service models: IaaS on-demand, IaaS reserved, PaaS, SaaS, on-premise |
| Selector carriage that scans the rollers and stops over **P** | The engine sizes every model and recommends **PaaS · Public** |
| Cost dial (`COST ₹/MO`, full scale 25K) settling on **₹7,810 / mo** | `estimate(DEFAULT_WORKLOAD).recommendation.recommendedPlan.monthly` |
| Estimate tray with a printed sheet (`PAAS · PUBLIC`, `₹7,810 / MO`) | Scenario page: estimate, invoice and PDF/JSON export |
| Orange cable + pulse to the Neon vault drum | Saved scenarios in Neon Postgres (`/api/scenarios`) |
| GitHub crate feeding the engine | Public repo on GitHub → Vercel deploy |
| Sealed `ENV` canister | Environment variables only; no secrets in code |
| Plaque: **Pranshu Sharma · ROLL 2500320100845 · /health · PROBLEM 2 · OK** | `GET /health` returns name, roll number, problem and commit |

The live readout under the figure cycles through the request:

`POST /api/estimate ← workload` → `scanning 5 service models` → `PaaS · Public · ₹7,810 / mo` → `saving scenario → Neon` → `saved → Neon · run #n`

With `prefers-reduced-motion: reduce`, the bench renders the settled final pose with no animation.

## Files

| File | Purpose |
|---|---|
| `index.html` | Self-contained interactive diagram (inline SVG, CSS and JS — no network requests, no dependencies) |
| `architecture.svg` | Static vector version for slides and documents |
| `architecture.png` | 2440 × 1600 static plate for the README and submission form |
| `.nojekyll` | Lets GitHub Pages serve the files as-is |

## Deploy

It is a static site — **no build step, no environment variables**.

- **Vercel**: import this repo → Framework preset **Other** → Build command empty → Output directory `.` → Deploy.
- **Netlify / Cloudflare Pages**: import this repo → no build command → publish directory `.` (or `/`).
- **GitHub Pages**: Settings → Pages → Source **Deploy from a branch** → branch `main`, folder `/ (root)` → Save. The site is then served at `https://pranshusharma01.github.io/cloudwise-architecture-diagram/`.

## Source

Generated with the anatomy kit from the main CloudWise repository: [`PRANSHUSHARMA01/cloudwise`](https://github.com/PRANSHUSHARMA01/cloudwise) — see `scripts/architecture/build.mjs`, `docs/architecture.svg` and `docs/architecture.html` there. Rebuild with:

```bash
node scripts/architecture/build.mjs
```
