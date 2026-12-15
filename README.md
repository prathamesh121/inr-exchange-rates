# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-15

| Currency | 1 unit in INR | Change vs 2026-11-12 |
|---|---|---|
| USD | ₹92.2424 | -1.72% |
| EUR | ₹99.0982 | -4.87% |
| GBP | ₹118.5958 | -4.83% |
| AED | ₹25.1162 | -1.72% |
| SGD | ₹70.9925 | -2.83% |
| JPY | ₹0.5697 | -3.06% |
| CAD | ₹63.9223 | -2.90% |
| AUD | ₹59.6516 | -7.22% |
| CHF | ₹106.4396 | -5.62% |
| CNY | ₹13.8244 | -1.69% |
