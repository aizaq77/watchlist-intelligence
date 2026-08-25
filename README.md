# Watchlist Intelligence

An n8n workflow that produces a daily research briefing on a watchlist of crypto and
equities. It computes technical indicators deterministically, pulls recent headlines and a
macro backdrop, then asks an AI model to interpret them through three separate lenses —
macro, asset-level, and technical — with a confidence score that is capped by how much data
was actually available.

Output goes to Telegram. An optional dashboard adds price charts, a persistent call log, and
a browser-editable watchlist.

![briefing](docs/screenshot.png)

---

## The one idea worth stealing

**The model never sees raw candles.**

Every number — SMA20/50/200, Wilder RSI, annualised volatility, 52-week position, volume
versus average — is computed in a Code node before the prompt is built. Ask an LLM to derive
RSI from a price series and it will produce a confident wrong number, then reason
impeccably from it.

The second half of that idea: **data completeness is computed in code too.**

```
DATA INVENTORY (what you can actually see this run):
  Price history: 366 sessions
  Headlines: 2  <-- THIN, fewer than 3
  Macro backdrop: complete
```

That block goes into the prompt, and the schema requires `confidence.score` not to exceed
`confidence.data_quality`. A model that can only see two headlines cannot report 85%
confidence. When a fetch fails entirely, the section degrades to "technical analysis is
unavailable" with confidence 20, instead of inventing levels.

---

## Setup

### 1. Import

`n8n/watchlist-intelligence.json` → **Workflows → ⋯ → Import from File**

### 2. Get two free API keys

| Service | Free tier | Used for |
|---|---|---|
| [CoinGecko Demo](https://www.coingecko.com/en/developers/dashboard) | 30 calls/min | crypto prices |
| [Twelve Data](https://twelvedata.com/) | 800 calls/day, 8/min | equities + macro |

No card for either. News (Google News RSS) and sentiment (alternative.me) need no key.

Set them as n8n environment variables `CG_KEY` and `TD_KEY`, or paste them directly into the
**Watchlist** and **Macro Symbols** nodes.

### 3. Edit the watchlist

Open the **Watchlist** node:

```js
const WATCHLIST = [
  { symbol: 'BTC',  name: 'Bitcoin', type: 'crypto', id: 'bitcoin', news: '"Bitcoin" OR BTC crypto' },
  { symbol: 'NVDA', name: 'NVIDIA',  type: 'equity', id: 'NVDA',    news: 'NVIDIA NVDA stock' },
];
```

**`id` is not the ticker for crypto.** CoinGecko uses lowercase slugs: `bitcoin`, `ethereum`,
`ripple` (not XRP), `pax-gold` (not XAU). Wrong id → zero price history. Look yours up at
`https://api.coingecko.com/api/v3/coins/list`.

For equities, `id` is the ticker as Twelve Data spells it.

### 4. Attach an AI model

Click the **Model** connector under **Asset Analyst (AI)** and pick any provider — Gemini,
OpenAI, Anthropic, Ollama. Connect the same model node to **Portfolio Digest (AI)** as well;
one model node can feed both.

Gemini Flash and GPT-4o-mini both handle the structured schema fine. Cost is N+1 calls per
run, so a six-asset watchlist is seven calls a day.

### 5. Delivery

Set your chat ID in **Telegram Briefing**, or delete that node and connect **Format Digest**
to whatever you use — the message is in `{{ $json.message }}`, pre-escaped as Telegram HTML.

### 6. Run it

Use ▶ for the whole workflow rather than stepping node by node — single-node execution
reuses cached input from upstream nodes, which makes edits look like they had no effect.

---

## Storage modes

The **Watchlist** node opens with:

```js
const STORAGE = 'memory';
```

**`memory`** (default) — watchlist lives in the node. Works on any n8n including Cloud. No
persistence, no dashboard. Telegram only.

**`file`** — watchlist is read from `/data/watchlist/watchlist.json`, and each run appends to
`watchlist-data.json`. Enables the dashboard and the call log. Self-hosted only; requires
`NODE_FUNCTION_ALLOW_BUILTIN=fs` and a mounted volume.

In `memory` mode **Persist Snapshot** is a pass-through. If you set `file` without the env
var, it degrades silently rather than failing the run.

---

## Optional: the dashboard

Only in `file` mode. See [`web/README.md`](web/README.md) for the compose service, the
watchlist-save webhook, and the PWA install.

It gives you price charts with a marker at every past call, a confidence instrument
decomposing the score into data quality and signal agreement, the three-lens reading, bull/base/bear
scenarios, and a call log with forward returns.

---

## What it does not do

**It does not tell you what to trade.** The prompt forbids buy/sell language. Output is a
stance (constructive / neutral / cautious), the evidence, and — the useful part — a stated
invalidation: what would show the read is wrong.

**Forward return is not a scorecard.** The call log shows what price did after each call.
That is not the same as whether the reasoning was sound, and a handful of calls cannot
separate skill from noise. It exists so that after a few months you can notice if, say, every
4/5 conviction call has been wrong.

**Headlines are the weakest input.** Google News RSS returns clickbait, promotional posts,
and articles about different companies with similar tickers. The prompt instructs the model
to discount them explicitly, and it usually does, but garbage does get through.

**Prompt injection surface.** Headlines flow into the prompt unfiltered. A crafted headline
could in principle steer the analysis. Nothing executes on the output, so the blast radius
is a bad paragraph — worth knowing about all the same.

This is not investment advice, and neither is anything it generates.

---

## Rate limits

Ten API calls per run on a six-asset watchlist: 3 crypto + 3 equity + 7 macro, minus overlap.
Both HTTP nodes batch at one request per 9 seconds to stay under Twelve Data's 8/min ceiling.

**Retries are deliberately off on every HTTP node.** n8n retries the whole node rather than
the failed item, so one rate-limited request re-fires every request in that node. That turns
a single hiccup into a genuine 429 burst. Continue-on-error plus batching handles it better:
a throttled asset becomes a `DATA PROBLEM` line in its own prompt, and the rest of the
briefing is unaffected.

---

## Troubleshooting

| Symptom | Cause |
|---|---|
| `insufficient price history`, 0 sessions | Wrong `id`. Crypto needs the CoinGecko slug, not the ticker. |
| 429 from Twelve Data | Raise Batch Interval to 12000 on both HTTP nodes. |
| Telegram `can't parse entities` | Parse Mode must be **HTML**, not Markdown. |
| Chart renders blank | Duplicate dates in the series. CoinGecko's last point is the live price and repeats the final date. |
| Edits appear to do nothing | You ran a single node. It reused cached upstream input — run the whole workflow. |
| Asset priced wrong (e.g. gold at 46) | Ticker resolved to a different instrument. `XAU` is the gold **miners index**; use `GLD` or `pax-gold`. |

---

## Licence

MIT.
