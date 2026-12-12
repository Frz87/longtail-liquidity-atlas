# LongTail Liquidity Atlas

An analytics dashboard for crypto's **long tail** — tokens ranked **#100–#1000** by market cap —
built on [CoinGecko](https://www.coingecko.com) market data for the Superteam × CoinGecko
“Long Tail” hackathon, **Analytics, Data & Media** track.

Most dashboards stare at the top 20 coins. The long tail is where liquidity gets thin, turnover
gets extreme, and category rotation shows up first. This atlas maps that territory — globally,
and through a dedicated **Solana ecosystem lens** that runs the identical liquidity methodology
on every token CoinGecko classifies in its `solana-ecosystem` category.

## Two lenses, one methodology

- **🌐 Global long-tail** — CoinGecko `/coins/markets`, ranks 100–1000 by market cap.
- **◎ Solana ecosystem** — CoinGecko `/coins/markets?category=solana-ecosystem`
  (up to 3 pages × 250 tokens, deduplicated, sorted by market cap). This is CoinGecko's own
  ecosystem classification, so it includes native Solana tokens (SOL, DEX/governance tokens,
  memecoins, DePIN…) **and bridged assets such as stablecoins** — disclosed in the UI rather
  than silently filtered, so the numbers stay reproducible from the public API.

Every panel — KPIs, scatter, turnover histogram, heatmap, concentration curve, table and
CSV export — recomputes for the active lens. A permanent **Solana vs global** panel compares
median daily turnover between the two universes (with the ratio), and an
**extreme-turnover spotlight** lists the current lens's highest-turnover tokens, so Solana's
liquidity character can be read against the global long tail at a glance. Each lens is fetched
lazily on first open and cached separately for 10 minutes to respect rate limits.

## Features

- **KPI strip** — combined long-tail market cap & volume, median turnover, count of
  extreme-turnover tokens, market breadth, top-10 volume concentration.
- **Market cap vs 24h volume scatter** (log–log, hand-drawn canvas) with the
  `volume = market cap` (1× turnover) diagonal; hover any dot for token details.
- **Turnover distribution histogram** — how tokens spread across turnover bands,
  exposing the anomaly tail.
- **24h price heatmap** — top 120 long-tail tokens, green/red intensity by move size.
- **Category rotation** — CoinGecko categories ranked by 24h market-cap change.
- **Liquidity concentration curve** — cumulative share of long-tail volume by token rank.
- **Filterable / sortable token table** (search, flag filter, move filter, click-to-sort)
  with one-click **CSV export** of the current view.
- **Never-empty demo** — if CoinGecko is unreachable or rate-limited, the app switches to
  clearly-labelled sample data (amber badge naming the lens) instead of showing a blank page.
  The Solana lens has its own fictional sample set (one dominant SOL-like asset + long tail,
  higher typical turnover) so the comparison panel still demonstrates correctly offline.

## Metrics & methodology

- **Universes:** global = CoinGecko `/coins/markets`, `order=market_cap_desc`, ranks 100–1000;
  Solana = same endpoint with `category=solana-ecosystem`. Both USD, both fetched with
  `price_change_percentage=24h,7d`, page requests spaced ~1.2s, cached 10 minutes per lens.
- **Solana-vs-global comparison:** median turnover of each universe and their ratio. Medians
  (not means) are used so a few extreme-turnover outliers or one dominant asset (e.g. SOL,
  bridged USDT) cannot distort the comparison.
- **Turnover** = 24h total volume ÷ market cap. It measures how much of a token's value
  changes hands per day.
- **Flags:**
  - `EXTREME TURNOVER` — turnover > 2× (token trades twice its market cap daily;
    possible momentum, listing/airdrop flow, or wash trading — a screening signal, not proof).
  - `THIN` — turnover < 0.1% (very illiquid; exits are hard).
  - `LIQUID` — turnover 5–50% (healthy trading activity for the long tail).
- **Breadth** = share of long-tail tokens green over 24h.
- **Concentration** = cumulative volume share of tokens ranked by volume.
- Responses are cached in the browser for 10 minutes to respect API rate limits;
  page requests are spaced ~1.2s apart on the public demo endpoints.

## Run it

No build step. Either open `index.html` directly in a browser, or serve the folder:

```bash
cd analytics-app
python3 -m http.server 8000
# open http://localhost:8000
```

Any static host works (GitHub Pages, Vercel, Netlify, Cloudflare Pages).

## CoinGecko API key (optional)

The app works **without a key** using CoinGecko's public demo endpoints
(`api.coingecko.com/api/v3`, strict rate limits). To use an Analyst/Pro key:

1. Click **“CoinGecko API key (optional)”** at the top of the page.
2. Paste the key and press **Save & reload**.

The key is stored only in your browser's `localStorage` and sent only to CoinGecko
(`pro-api.coingecko.com` with the `x-cg-pro-api-key` header). It is never committed to
this repo or sent anywhere else.

## Tech

Single static page: HTML/CSS/vanilla JS, charts drawn by hand on `<canvas>`
(no chart library, no build tooling, no dependencies). Responsive down to phones.

## Disclaimer

Analytics and screening only — not financial advice. Extreme turnover is a flag for
further research, not evidence of manipulation.
