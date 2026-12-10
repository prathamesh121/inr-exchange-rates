# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-10

| Currency | 1 unit in INR | Change vs 2026-11-08 |
|---|---|---|
| USD | ₹92.6441 | -1.57% |
| EUR | ₹100.6441 | -4.18% |
| GBP | ₹120.6418 | -4.19% |
| AED | ₹25.2245 | -1.57% |
| SGD | ₹71.5768 | -2.48% |
| JPY | ₹0.5738 | -3.43% |
| CAD | ₹64.8298 | -2.94% |
| AUD | ₹61.0799 | -5.56% |
| CHF | ₹108.2837 | -5.73% |
| CNY | ₹13.8646 | -2.14% |
