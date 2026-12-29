# National Bank of Tajikistan Exchange Rates API — national-bank-of-tajikistan-exchange-rate

[![npm version](https://img.shields.io/npm/v/national-bank-of-tajikistan-exchange-rate.svg)](https://www.npmjs.com/package/national-bank-of-tajikistan-exchange-rate)
[![license](https://img.shields.io/npm/l/national-bank-of-tajikistan-exchange-rate.svg)](https://github.com/AllRates-Today/national-bank-of-tajikistan-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/national-bank-of-tajikistan-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/TJS today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fnbt%3Fsource%3DUSD%26target%3DTJS&query=%24.rate&label=USD%2FTJS%20official%2C%20National%20Bank%20of%20Tajikistan&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/nbt/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fnbt%3Fsource%3DUSD%26target%3DTJS&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/nbt/)

**Official National Bank of Tajikistan (Tajikistan) daily exchange rates for Node.js and TypeScript. The published central bank rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers National Bank of Tajikistan itself prints, every business day.**

## 🚀 Why this client?

- 🏛️ **Official rates** — National Bank of Tajikistan's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2010** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number National Bank of Tajikistan itself published, fixed once printed and carrying the central bank's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest National Bank of Tajikistan table](https://allratestoday.com/api/open/central-bank/nbt/table.svg)](https://allratestoday.com/central-bank-rates-api/nbt/)

The image is rendered live from the keyless endpoint, so it follows the central bank's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the central bank publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-12-29 by National Bank of Tajikistan — 65 rates, first 60 shown. Updated 2026-12-29.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | TJS | reference | 2.5182 |
| AFN | TJS | reference | 0.137 |
| AMD | TJS | reference | 0.025737 |
| ARS | TJS | reference | 0.0057 |
| AUD | TJS | reference | 6.0081 |
| AZN | TJS | reference | 5.4246 |
| BGN | TJS | reference | 5.5542 |
| BYN | TJS | reference | 3.0702 |
| CAD | TJS | reference | 6.4358 |
| CHF | TJS | reference | 10.6862 |
| CLP | TJS | reference | 0.009051 |
| CNY | TJS | reference | 1.3836 |
| COP | TJS | reference | 0.002726 |
| CZK | TJS | reference | 0.40286 |
| DKK | TJS | reference | 1.3207 |
| DZD | TJS | reference | 0.06598 |
| EGP | TJS | reference | 0.1715 |
| EUR | TJS | reference | 9.8732 |
| GBP | TJS | reference | 11.8127 |
| GEL | TJS | reference | 3.5369 |
| HKD | TJS | reference | 1.1798 |
| HUF | TJS | reference | 0.026971 |
| IDR | TJS | reference | 0.0005014 |
| ILS | TJS | reference | 2.7797 |
| INR | TJS | reference | 0.09891 |
| IQD | TJS | reference | 0.0060808 |
| IRR | TJS | reference | 0.0000045 |
| ISK | TJS | reference | 0.07272 |
| JOD | TJS | reference | 13.0266 |
| JPY | TJS | reference | 0.05683 |
| KGS | TJS | reference | 0.1057 |
| KRW | TJS | reference | 0.006901 |
| KWD | TJS | reference | 29.8207 |
| KZT | TJS | reference | 0.02033 |
| LBP | TJS | reference | 0.000103 |
| MDL | TJS | reference | 0.4885 |
| MNT | TJS | reference | 0.002547 |
| MXN | TJS | reference | 0.4638 |
| MYR | TJS | reference | 2.218 |
| NGN | TJS | reference | 0.00659 |
| NOK | TJS | reference | 0.928 |
| NPR | TJS | reference | 0.06182 |
| NZD | TJS | reference | 4.9713 |
| OMR | TJS | reference | 24.0212 |
| PHP | TJS | reference | 0.14326 |
| PKR | TJS | reference | 0.03337 |
| PLN | TJS | reference | 2.2258 |
| QAR | TJS | reference | 2.531 |
| RON | TJS | reference | 1.8455 |
| RSD | TJS | reference | 0.08395 |
| RUB | TJS | reference | 0.1126 |
| SAR | TJS | reference | 2.465 |
| SEK | TJS | reference | 0.8781 |
| SGD | TJS | reference | 7.1063 |
| SYP | TJS | reference | 0.075501 |
| THB | TJS | reference | 0.2716 |
| TMT | TJS | reference | 2.6388 |
| TND | TJS | reference | 2.9483 |
| TRY | TJS | reference | 0.1791 |
| TWD | TJS | reference | 0.27941 |

</details>

[Full table on the National Bank of Tajikistan rates page](https://allratestoday.com/central-bank-rates-api/nbt/) · Source: [Official rates published by NBT, served by AllRatesToday](https://allratestoday.com/central-bank-rates-api/nbt/). Rates are as printed by the central bank; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install national-bank-of-tajikistan-exchange-rate
```

```bash
yarn add national-bank-of-tajikistan-exchange-rate
```

```bash
pnpm add national-bank-of-tajikistan-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/national-bank-of-tajikistan-exchange-rate`](https://www.npmjs.com/package/@allratestoday/national-bank-of-tajikistan-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'national-bank-of-tajikistan-exchange-rate';

const pair = await getRate('USD', 'TJS', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official National Bank of Tajikistan rate, on the central bank's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the central bank printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the central bank does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'TJS', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'nbt',
  name: 'National Bank of Tajikistan',
  rate_date: '2026-11-11',   // National Bank of Tajikistan's own publication date
  source: 'USD',
  target: 'TJS',
  rate: 9.2086,
  rate_type: 'reference',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'national-bank-of-tajikistan-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'nbt',
  name: 'National Bank of Tajikistan',
  rate_date: '2026-11-11',
  rates: [
    { "base": "USD", "quote": "TJS", "type": "reference", "value": 9.2086 },
    // … the rest of the official table (36 currencies vs TJS)
  ],
  disclaimer: '…'
}
```

### Table for a date

Medium plan and up. The official table for any date since 2010 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'national-bank-of-tajikistan-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'TJS' });
```

**Response:**

```javascript
{
  bank: 'nbt',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Medium plan and up. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'national-bank-of-tajikistan-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'TJS', from: '2026-01-01', to: '2026-11-11' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'nbt',
  source: 'USD',
  target: 'TJS',
  from: '2026-01-01',
  to: '2026-11-11',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-11', rate: 9.2086, rate_type: 'reference', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

National Bank of Tajikistan currently publishes rates covering **36 currencies** against the TJS (as of the latest table):

🇦🇪 `AED` · 🇦🇫 `AFN` · 🇦🇲 `AMD` · 🇦🇺 `AUD` · 🇦🇿 `AZN` · 🇧🇾 `BYN` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇩🇰 `DKK` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇬🇪 `GEL` · 🇮🇳 `INR` · 🇮🇷 `IRR` · 🇮🇸 `ISK` · 🇯🇵 `JPY` · 🇰🇬 `KGS` · 🇰🇷 `KRW` · 🇰🇼 `KWD` · 🇰🇿 `KZT` · 🇲🇩 `MDL` · 🇲🇾 `MYR` · 🇳🇴 `NOK` · 🇵🇰 `PKR` · 🇵🇱 `PLN` · 🇷🇺 `RUB` · 🇸🇦 `SAR` · 🇸🇪 `SEK` · 🇸🇬 `SGD` · 🇹🇭 `THB` · 🇹🇲 `TMT` · 🇹🇷 `TRY` · 🇺🇦 `UAH` · 🇺🇸 `USD` · 🇺🇿 `UZS`

## 🏛️ Source

The National Bank of Tajikistan sets the official somoni rate for 36 currencies every business day — the US dollar, euro, Chinese yuan and Russian ruble that dominate Tajik trade and remittances, the Central Asian and Caucasus units, and the majors — in somoni per unit. The bank publishes each table the evening before it takes effect, Tuesday to Saturday, and its dated XML archive reaches back to 2010.

- Publisher's own page: [Official exchange rates](https://nbt.tj/en/kurs/kurs.php) · [nbt.tj](https://nbt.tj)
- Publication: every business day; the exact schedule, freshness status and any current delay are on the [National Bank of Tajikistan rates page](https://allratestoday.com/central-bank-rates-api/nbt/)
- In the API: usually by **23:15 UTC** (measured over the last 11 publications). Schedule a sync at or after that time and retry hourly until `rate_date` moves; every response carries the same figure as `available_by_utc` — see [when to poll](https://allratestoday.com/docs/#when-to-poll)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- National Bank of Tajikistan quotes **TJS per 1 unit of foreign currency** (e.g. `base: "USD", quote: "TJS"` means TJS per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the central bank's series a row belongs to (`reference` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official National Bank of Tajikistan rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/nbt/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('nbt')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate nbt ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need the [Medium plan or higher](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If National Bank of Tajikistan does not print a pair directly, the API resolves it from the central bank's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The central bank printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via TJS from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs the [Medium plan or higher](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by National Bank of Tajikistan |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'national-bank-of-tajikistan-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('national-bank-of-tajikistan-exchange-rate');

getRate('USD', 'TJS', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once per business day — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The central bank's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Medium and up | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Medium and up | Daily series since 2010 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/nbt.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/nbt/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [National Bank of Tajikistan rates page](https://allratestoday.com/central-bank-rates-api/nbt/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/national-bank-of-tajikistan-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/national-bank-of-tajikistan-exchange-rate)

## 📜 License

MIT
