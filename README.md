# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-25

| Currency | 1 unit in INR | Change vs 2026-11-23 |
|---|---|---|
| USD | ₹92.9541 | +0.21% |
| EUR | ₹99.3739 | -2.25% |
| GBP | ₹118.7366 | -2.14% |
| AED | ₹25.3113 | +0.22% |
| SGD | ₹71.5052 | -0.46% |
| JPY | ₹0.5737 | -1.70% |
| CAD | ₹64.7165 | +0.11% |
| AUD | ₹60.5767 | -1.60% |
| CHF | ₹107.55 | -2.46% |
| CNY | ₹13.8462 | -0.73% |
