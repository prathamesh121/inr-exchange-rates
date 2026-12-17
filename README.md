# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-17

| Currency | 1 unit in INR | Change vs 2026-11-14 |
|---|---|---|
| USD | ₹92.2169 | -2.19% |
| EUR | ₹98.4931 | -5.29% |
| GBP | ₹117.5088 | -5.64% |
| AED | ₹25.1117 | -2.19% |
| SGD | ₹70.6514 | -3.39% |
| JPY | ₹0.568 | -3.60% |
| CAD | ₹63.674 | -3.60% |
| AUD | ₹58.9866 | -7.81% |
| CHF | ₹105.6301 | -6.00% |
| CNY | ₹13.7276 | -2.60% |
