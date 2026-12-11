# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-11

| Currency | 1 unit in INR | Change vs 2026-11-09 |
|---|---|---|
| USD | ₹92.8419 | -1.28% |
| EUR | ₹100.3915 | -4.08% |
| GBP | ₹120.3804 | -4.04% |
| AED | ₹25.2793 | -1.29% |
| SGD | ₹71.6332 | -2.11% |
| JPY | ₹0.5748 | -3.05% |
| CAD | ₹64.6329 | -2.83% |
| AUD | ₹60.6833 | -6.06% |
| CHF | ₹107.7586 | -5.88% |
| CNY | ₹13.8554 | -2.20% |
