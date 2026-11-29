# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-11-29

| Currency | 1 unit in INR | Change vs 2026-11-02 |
|---|---|---|
| USD | ₹92.9195 | -2.28% |
| EUR | ₹101.7915 | -3.95% |
| GBP | ₹121.7582 | -4.24% |
| AED | ₹25.3081 | -2.23% |
| SGD | ₹71.9632 | -3.12% |
| JPY | ₹0.5821 | -3.43% |
| CAD | ₹65.1763 | -4.11% |
| AUD | ₹61.8353 | -7.48% |
| CHF | ₹111.1235 | -3.54% |
| CNY | ₹13.8777 | -2.89% |
