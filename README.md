# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-19

| Currency | 1 unit in INR | Change vs 2026-11-16 |
|---|---|---|
| USD | ₹92.4727 | -2.04% |
| EUR | ₹98.6582 | -5.12% |
| GBP | ₹118.008 | -5.27% |
| AED | ₹25.1794 | -2.04% |
| SGD | ₹70.8868 | -3.11% |
| JPY | ₹0.571 | -3.12% |
| CAD | ₹63.9795 | -3.15% |
| AUD | ₹59.7621 | -6.61% |
| CHF | ₹106.2812 | -5.40% |
| CNY | ₹13.7586 | -2.38% |
