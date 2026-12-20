# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-20

| Currency | 1 unit in INR | Change vs 2026-11-17 |
|---|---|---|
| USD | ₹92.6698 | -1.37% |
| EUR | ₹98.6972 | -4.51% |
| GBP | ₹118.008 | -4.74% |
| AED | ₹25.2328 | -1.38% |
| SGD | ₹70.8918 | -2.74% |
| JPY | ₹0.5711 | -2.99% |
| CAD | ₹63.9672 | -2.64% |
| AUD | ₹59.8767 | -5.50% |
| CHF | ₹106.2925 | -5.01% |
| CNY | ₹13.7586 | -2.59% |
