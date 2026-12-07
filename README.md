# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-07

| Currency | 1 unit in INR | Change vs 2026-11-05 |
|---|---|---|
| USD | ₹93.1532 | -1.55% |
| EUR | ₹100.5834 | -5.33% |
| GBP | ₹120.6273 | -5.38% |
| AED | ₹25.3659 | -1.55% |
| SGD | ₹71.7566 | -3.02% |
| JPY | ₹0.578 | -3.20% |
| CAD | ₹65.2571 | -3.70% |
| AUD | ₹61.2895 | -7.52% |
| CHF | ₹108.9681 | -5.93% |
| CNY | ₹13.9493 | -1.77% |
