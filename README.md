# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2027-01-01

| Currency | 1 unit in INR | Change vs 2026-11-30 |
|---|---|---|
| USD | ₹93.6242 | +0.51% |
| EUR | ₹98.912 | -2.80% |
| GBP | ₹118.7931 | -2.47% |
| AED | ₹25.4939 | +0.51% |
| SGD | ₹71.7824 | -0.33% |
| JPY | ₹0.575 | -1.32% |
| CAD | ₹64.7794 | -0.70% |
| AUD | ₹60.6612 | -2.05% |
| CHF | ₹107.2731 | -3.55% |
| CNY | ₹14.059 | +1.31% |
