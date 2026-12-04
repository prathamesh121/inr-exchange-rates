# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-04

| Currency | 1 unit in INR | Change vs 2026-11-02 |
|---|---|---|
| USD | ₹93.0839 | -2.10% |
| EUR | ₹100.6036 | -5.07% |
| GBP | ₹120.6273 | -5.13% |
| AED | ₹25.3473 | -2.08% |
| SGD | ₹71.8236 | -3.31% |
| JPY | ₹0.5787 | -4.00% |
| CAD | ₹65.1848 | -4.09% |
| AUD | ₹61.6447 | -7.76% |
| CHF | ₹109.3016 | -5.13% |
| CNY | ₹13.9571 | -2.34% |
