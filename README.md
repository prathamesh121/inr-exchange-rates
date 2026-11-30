# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-11-30

| Currency | 1 unit in INR | Change vs 2026-11-02 |
|---|---|---|
| USD | ₹93.1532 | -2.03% |
| EUR | ₹101.7605 | -3.98% |
| GBP | ₹121.8027 | -4.20% |
| AED | ₹25.3653 | -2.01% |
| SGD | ₹72.0202 | -3.05% |
| JPY | ₹0.5827 | -3.33% |
| CAD | ₹65.2358 | -4.02% |
| AUD | ₹61.931 | -7.33% |
| CHF | ₹111.2223 | -3.46% |
| CNY | ₹13.8777 | -2.89% |
