# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-06

| Currency | 1 unit in INR | Change vs 2026-11-04 |
|---|---|---|
| USD | ₹93.1012 | -1.82% |
| EUR | ₹100.6137 | -5.10% |
| GBP | ₹120.5982 | -5.15% |
| AED | ₹25.3498 | -1.83% |
| SGD | ₹71.7618 | -3.01% |
| JPY | ₹0.5783 | -3.38% |
| CAD | ₹65.2401 | -3.69% |
| AUD | ₹61.297 | -7.28% |
| CHF | ₹109.075 | -5.64% |
| CNY | ₹13.9493 | -2.14% |
