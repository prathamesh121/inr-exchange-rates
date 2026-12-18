# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-18

| Currency | 1 unit in INR | Change vs 2026-11-15 |
|---|---|---|
| USD | ₹92.3873 | -1.99% |
| EUR | ₹98.8631 | -4.97% |
| GBP | ₹117.9106 | -5.34% |
| AED | ₹25.156 | -1.99% |
| SGD | ₹70.8767 | -3.09% |
| JPY | ₹0.5713 | -3.02% |
| CAD | ₹63.8774 | -3.29% |
| AUD | ₹59.4566 | -7.08% |
| CHF | ₹106.2473 | -5.49% |
| CNY | ₹13.7186 | -2.66% |
