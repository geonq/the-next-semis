# CODEMAP

The Next Semis is a Next.js 15 (App Router) portfolio and research dashboard deployed to Cloudflare Workers through OpenNext. Pages under `app/` render client components from `components/`; API routes under `app/api/` call helpers in `lib/` for quotes (Yahoo, CoinGecko, Bitstamp), Upstash Redis persistence (`lib/kv.ts`, JSON fallback in `data/`), auth and SSRF guards. Checked by `node scripts/check-codemap.mjs`.

## Layout

| Dir | Purpose |
| --- | --- |
| `app/` | Pages (`app/page.tsx`, `app/portfolio/page.tsx`, `app/research/page.tsx`, `app/login/page.tsx`) and API routes (`app/api/`) |
| `components/` | Client components; chart kit in `components/charts/` |
| `lib/` | Data, market, auth, KV, discovery and security helpers |
| `data/` | Local JSON seed and fallback data |
| `public/` | Logos |
| `tests/` | Vitest suites |
| `scripts/` | `scripts/check-codemap.mjs` |

## Features

| Feature | Code | Entry point | Tests | Verify |
| --- | --- | --- | --- | --- |
| Portfolio overview and positions | `components/overview-client.tsx`, `components/portfolio-client.tsx`, `components/portfolio-chart.tsx`, `lib/portfolio.ts`, `app/api/positions/route.ts`, `app/api/cash/route.ts`, `app/api/realized-pnl/route.ts` | `app/page.tsx`, `app/portfolio/page.tsx` | `tests/portfolio.test.ts`, `tests/positions-route.test.ts`, `tests/cash-route.test.ts`, `tests/realized-pnl-route.test.ts` | `npm run dev`, open `/portfolio` |
| Live quotes and history | `lib/market.ts`, `components/use-live-quotes.ts`, `app/api/quotes/route.ts`, `app/api/history/[ticker]/route.ts`, `components/price-chart.tsx` | `app/api/quotes/route.ts` | `tests/market.test.ts` | `/api/quotes` in dev |
| Perpetuals | `lib/perps.ts`, `components/use-live-perp-quotes.ts`, `app/api/perps/route.ts` | `app/api/perps/route.ts` | `tests/perps.test.ts` | same |
| Research watchlist and ticker pages | `lib/research.ts`, `components/research-client.tsx`, `components/ticker-state-editor.tsx`, `app/api/watchlist/route.ts`, `app/research/[ticker]/page.tsx` | `app/research/page.tsx` | `tests/research.test.ts` | open `/research/<ticker>` |
| Thesis, reading list, research docs | `components/thesis-editor.tsx`, `components/reading-list.tsx`, `components/research-docs.tsx`, `app/api/thesis/route.ts`, `app/api/saved-items/route.ts`, `app/api/research-docs/route.ts`, `app/api/fetch-meta/route.ts` | same routes | `tests/data.test.ts` | edit as admin, reload |
| Sector discovery | `lib/discovery-scoring.ts`, `lib/discovery-sectors.ts`, `lib/discovery-sources.ts`, `lib/edgar.ts`, `components/sector-discovery.tsx`, `components/discovery-intel-panel.tsx`, `app/api/discovery-scan/route.ts` | `app/api/discovery-scan/route.ts` | `tests/discovery-scoring.test.ts` | run a scan on `/research` |
| News and search | `components/news-panel.tsx`, `components/ticker-autocomplete.tsx`, `app/api/news/[ticker]/route.ts`, `app/api/search/route.ts` | same routes | none | dev server |
| Brand colours and logos | `lib/brand-color.ts`, `lib/brand-color-resolver.ts`, `lib/brandfetch.ts`, `components/use-brand-color.ts`, `app/api/brand-color/route.ts` | `app/api/brand-color/route.ts` | `tests/brand-color.test.ts` | same |
| Auth and admin writes | `lib/auth.ts`, `lib/rate-limit.ts`, `middleware.ts`, `app/api/auth/login/route.ts`, `app/api/auth/logout/route.ts` | `middleware.ts` | `tests/auth-rate-limit.test.ts`, `tests/middleware-login.test.ts`, `tests/public-routes.test.ts` | log in at `/login` |
| Persistence | `lib/kv.ts`, `lib/data.ts`, `data/` | `lib/kv.ts` | `tests/data.test.ts` | writes fail closed without Upstash env |

## Where to fix X

| Bug class | Look here first |
| --- | --- |
| Quote missing or stale | `lib/market.ts`, `components/use-live-quotes.ts` |
| PnL or cost basis wrong | `lib/portfolio.ts`, `data/positions.json` |
| Route open without login | `middleware.ts`, `tests/public-routes.test.ts` |
| Outbound fetch abuse (SSRF) | `lib/ssrf.ts`, `tests/ssrf.test.ts` |
| Write lost after deploy | `lib/kv.ts` (Upstash env) |
| Chart rendering glitch | `components/charts/` |
| Number formatting | `lib/format.ts` |
| Worker config or secrets | `wrangler.jsonc`, `open-next.config.ts`, `.env.example` |

## Commands

| Task | Command |
| --- | --- |
| Install | `npm ci` |
| Dev | `npm run dev` |
| Tests | `npm test` (Vitest) |
| Typecheck | `npm run typecheck` |
| Build | `npm run build` |
| Deploy | `npx wrangler deploy` after the OpenNext build (the README names `npm run build:worker`, which is not in `package.json`) |
| Codemap | `node scripts/check-codemap.mjs` |
