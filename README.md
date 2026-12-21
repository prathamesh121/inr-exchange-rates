# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-21

| Currency | 1 unit in INR | Change vs 2026-11-18 |
|---|---|---|
| USD | ₹92.584 | -0.99% |
| EUR | ₹98.6388 | -4.04% |
| GBP | ₹118.008 | -4.37% |
| AED | ₹25.215 | -0.98% |
| SGD | ₹70.8918 | -2.25% |
| JPY | ₹0.5709 | -2.69% |
| CAD | ₹64 | -2.12% |
| AUD | ₹59.8086 | -5.05% |
| CHF | ₹106.2925 | -4.45% |
| CNY | ₹13.7586 | -2.37% |
