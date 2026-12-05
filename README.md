# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-05

| Currency | 1 unit in INR | Change vs 2026-11-03 |
|---|---|---|
| USD | ₹93.0665 | -1.96% |
| EUR | ₹100.6239 | -5.33% |
| GBP | ₹120.6418 | -5.21% |
| AED | ₹25.3421 | -1.96% |
| SGD | ₹71.7618 | -3.28% |
| JPY | ₹0.5783 | -3.78% |
| CAD | ₹65.2742 | -3.85% |
| AUD | ₹61.2783 | -7.84% |
| CHF | ₹109.0869 | -5.76% |
| CNY | ₹13.9493 | -2.18% |
