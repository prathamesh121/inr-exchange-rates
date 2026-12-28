# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-28

| Currency | 1 unit in INR | Change vs 2026-11-26 |
|---|---|---|
| USD | ₹92.9973 | +0.71% |
| EUR | ₹99.3641 | -1.69% |
| GBP | ₹118.7085 | -1.66% |
| AED | ₹25.3235 | +0.72% |
| SGD | ₹71.4847 | +0.08% |
| JPY | ₹0.5735 | -1.04% |
| CAD | ₹64.6956 | -0.14% |
| AUD | ₹60.5437 | -0.70% |
| CHF | ₹107.5847 | -3.07% |
| CNY | ₹13.9063 | -0.24% |
