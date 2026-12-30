# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-30

| Currency | 1 unit in INR | Change vs 2026-11-28 |
|---|---|---|
| USD | ₹93.633 | +0.72% |
| EUR | ₹99.6512 | -2.10% |
| GBP | ₹119.3887 | -1.90% |
| AED | ₹25.4952 | +0.70% |
| SGD | ₹71.9321 | -0.02% |
| JPY | ₹0.575 | -1.19% |
| CAD | ₹65.0195 | -0.21% |
| AUD | ₹60.8754 | -1.58% |
| CHF | ₹107.9331 | -2.83% |
| CNY | ₹13.9907 | +0.81% |
