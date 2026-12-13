# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-13

| Currency | 1 unit in INR | Change vs 2026-11-11 |
|---|---|---|
| USD | ₹92.5497 | -1.50% |
| EUR | ₹99.96 | -4.88% |
| GBP | ₹119.7031 | -4.75% |
| AED | ₹25.201 | -1.49% |
| SGD | ₹71.347 | -2.75% |
| JPY | ₹0.5735 | -3.26% |
| CAD | ₹64.4081 | -2.88% |
| AUD | ₹60.4266 | -6.50% |
| CHF | ₹107.4922 | -5.78% |
| CNY | ₹13.8827 | -1.37% |
