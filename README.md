# Crypto Market Dashboard

A polished, single-file crypto market dashboard that shows the **top 25 cryptocurrencies by market cap** — price, 24-hour change, market cap, and a 7-day sparkline for each coin. It runs entirely in the browser, uses the **public CoinGecko API with no API key**, and has **zero dependencies**: no frameworks, no CDN, no web fonts. Just one `index.html`.

## Features

- **Top 25 coins** by market cap, fetched live from CoinGecko
- **Rank, coin icon, name + symbol** for every coin (icons come from the API response)
- **Price in USD**, formatted with `Intl.NumberFormat` (sensible decimals for both $60,000 and $0.000012 coins)
- **24h % change** with green/red pill badges and ▲/▼ indicators
- **Market cap** in compact notation (e.g. `$1.23T`, `$456.78B`)
- **7-day sparkline** drawn on a small `<canvas>` from `sparkline_in_7d.price`, colored by the 7-day trend, with the 7-day % change labeled underneath
- **Market summary strip**: combined top-25 market cap, average 24h change, gainers count, and BTC's share of the top 25
- **Search filter** by name or symbol (client-side, instant)
- **Sorting** by rank, price, 24h change, or market cap — via the sort buttons or by clicking the table headers (click again to reverse direction)
- **Auto-refresh every 60 seconds** with a visible countdown, a "last updated" timestamp, and a manual Refresh button
- **Polite to the API**: auto-refresh pauses while the tab is hidden (`visibilitychange`) and resumes when you come back
- **Graceful error handling**: if a fetch fails or CoinGecko returns HTTP 429 (rate limited), a clear banner explains what happened, the last good data stays on screen, and a Retry button is offered
- **Loading skeleton** (shimmer rows + spinner) on first load
- **Dark theme, fully responsive**: a table on desktop that turns into cards on mobile, system font stack only

## API endpoints used

Only **one** endpoint is used:

```
GET https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=25&page=1&sparkline=true&price_change_percentage=24h
```

Why this one:

- `vs_currency=usd` — prices and market caps in US dollars
- `order=market_cap_desc` + `per_page=25&page=1` — exactly the top 25 coins by market cap, already ranked
- `sparkline=true` — includes `sparkline_in_7d.price` (hourly prices for the last 7 days), which powers the canvas sparklines without any extra requests
- `price_change_percentage=24h` — includes `price_change_percentage_24h` for the 24h change badges

One request returns everything the dashboard needs: `market_cap_rank`, `image`, `name`, `symbol`, `current_price`, `price_change_percentage_24h`, `market_cap`, and the 7-day sparkline. No API key is required for this public endpoint, and none is used anywhere in the code.

Data source credit: [CoinGecko](https://www.coingecko.com).

## How to run locally

No build step, no install. Pick whichever is easiest:

**Option A — just open the file**

Double-click `index.html`, or open it in any modern browser. It works from `file://` because the CoinGecko public API allows cross-origin requests.

**Option B — tiny local server** (nicer if you plan to tweak the code)

```bash
# Python 3
python3 -m http.server 8000

# or Node
npx serve .
```

Then visit <http://localhost:8000>.

## How to deploy to GitHub Pages

1. Create a new GitHub repository (public), e.g. `crypto-market-dashboard`.
2. Add these files to the repo root: `index.html`, `README.md`, `LICENSE`.
3. Commit and push to the `main` branch.
4. In the repo, go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to "Deploy from a branch", choose branch `main` and folder `/ (root)`, then **Save**.
6. Wait a minute — your dashboard will be live at `https://<your-username>.github.io/crypto-market-dashboard/`.

Because everything lives in one static HTML file, any static host works the same way (Netlify, Vercel, Cloudflare Pages, etc.).

## Rate-limit notes

- The CoinGecko **public (keyless) API is rate-limited** — roughly a limited number of calls per minute per IP, and the exact limit can change. This dashboard is designed to stay well within it:
  - It makes **one request per 60 seconds**, and only while the tab is visible.
  - Manual refreshes are user-triggered; avoid hammering the Refresh button.
- If you do hit the limit, CoinGecko returns **HTTP 429**. The dashboard detects this, shows a banner explaining the rate limit, keeps displaying the last good data, and offers a Retry button. The auto-refresh backs off to the next 60-second cycle instead of retrying aggressively.
- If you fork this project and want higher limits or more coins, consider CoinGecko's free Demo API key — but note this project intentionally ships **without** any key so it works out of the box with zero setup.
- Please respect [CoinGecko's API terms](https://www.coingecko.com/en/api_terms) when reusing this code.

## Tech stack

- **HTML5 + CSS3 + vanilla JavaScript** — all inline in a single `index.html`
- **Fetch API** for the CoinGecko request
- **Canvas 2D** for the 7-day sparklines (device-pixel-ratio aware, redrawn on resize)
- **`Intl.NumberFormat` / `Intl.DateTimeFormat`** for currency, compact market caps, and timestamps
- **System font stack only** — no external fonts, scripts, or stylesheets, so the page works fully offline except for the API call itself

## Project structure

```
.
├── index.html   # the entire app: markup, styles, and logic
├── README.md    # this file
└── LICENSE      # MIT
```

## License

MIT — see [LICENSE](LICENSE). Copyright © 2026 Fahri / riial.

Market data is provided by CoinGecko; this project is not affiliated with CoinGecko. Prices shown are for information only and are not financial advice.

## Live demo

https://cdn.statically.io/gh/Riial/mlh-crypto-dashboard/main/index.html
