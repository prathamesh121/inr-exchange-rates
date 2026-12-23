# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-23

| Currency | 1 unit in INR | Change vs 2026-11-20 |
|---|---|---|
| USD | ₹92.816 | -0.59% |
| EUR | ₹99.2063 | -3.19% |
| GBP | ₹118.5818 | -3.18% |
| AED | ₹25.2755 | -0.59% |
| SGD | ₹71.286 | -1.39% |
| JPY | ₹0.5737 | -1.70% |
| CAD | ₹64.6078 | -0.87% |
| AUD | ₹60.3355 | -3.20% |
| CHF | ₹107.2156 | -3.12% |
| CNY | ₹13.7716 | -1.73% |
