# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-24

| Currency | 1 unit in INR | Change vs 2026-11-22 |
|---|---|---|
| USD | ₹92.9109 | +0.03% |
| EUR | ₹99.1473 | -2.72% |
| GBP | ₹118.4553 | -2.64% |
| AED | ₹25.2992 | +0.02% |
| SGD | ₹71.3521 | -0.89% |
| JPY | ₹0.5739 | -1.71% |
| CAD | ₹64.612 | -0.32% |
| AUD | ₹60.3755 | -1.99% |
| CHF | ₹107.2271 | -2.85% |
| CNY | ₹13.8259 | -0.87% |
