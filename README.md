# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-31

| Currency | 1 unit in INR | Change vs 2026-11-29 |
|---|---|---|
| USD | ₹93.7647 | +0.91% |
| EUR | ₹99.3049 | -2.44% |
| GBP | ₹119.0051 | -2.26% |
| AED | ₹25.5323 | +0.89% |
| SGD | ₹71.9424 | -0.03% |
| JPY | ₹0.5765 | -0.96% |
| CAD | ₹64.9266 | -0.38% |
| AUD | ₹60.6833 | -1.86% |
| CHF | ₹107.8749 | -2.92% |
| CNY | ₹14.0235 | +1.05% |
