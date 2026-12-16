# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-16

| Currency | 1 unit in INR | Change vs 2026-11-13 |
|---|---|---|
| USD | ₹92.081 | -2.13% |
| EUR | ₹98.8728 | -4.99% |
| GBP | ₹118.0777 | -5.20% |
| AED | ₹25.0746 | -2.12% |
| SGD | ₹70.7464 | -3.20% |
| JPY | ₹0.568 | -3.48% |
| CAD | ₹63.7877 | -3.28% |
| AUD | ₹59.2698 | -7.56% |
| CHF | ₹105.9883 | -5.98% |
| CNY | ₹13.7652 | -1.94% |
