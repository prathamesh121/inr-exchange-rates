# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-22

| Currency | 1 unit in INR | Change vs 2026-11-19 |
|---|---|---|
| USD | ₹92.4984 | -1.08% |
| EUR | ₹98.8435 | -3.57% |
| GBP | ₹118.0498 | -4.01% |
| AED | ₹25.1845 | -1.10% |
| SGD | ₹70.9824 | -2.05% |
| JPY | ₹0.5714 | -2.56% |
| CAD | ₹64.1108 | -1.76% |
| AUD | ₹59.9988 | -4.53% |
| CHF | ₹106.5871 | -3.89% |
| CNY | ₹13.766 | -1.82% |
