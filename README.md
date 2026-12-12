# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-12

| Currency | 1 unit in INR | Change vs 2026-11-10 |
|---|---|---|
| USD | ₹92.5754 | -1.44% |
| EUR | ₹99.9201 | -5.02% |
| GBP | ₹119.6602 | -5.06% |
| AED | ₹25.2073 | -1.44% |
| SGD | ₹71.347 | -2.78% |
| JPY | ₹0.5735 | -3.52% |
| CAD | ₹64.4039 | -3.25% |
| AUD | ₹60.4303 | -6.83% |
| CHF | ₹107.4576 | -6.23% |
| CNY | ₹13.8827 | -1.32% |
