# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-09

| Currency | 1 unit in INR | Change vs 2026-11-07 |
|---|---|---|
| USD | ₹92.6698 | -1.56% |
| EUR | ₹100.4621 | -4.30% |
| GBP | ₹120.2935 | -4.40% |
| AED | ₹25.2353 | -1.55% |
| SGD | ₹71.5512 | -2.50% |
| JPY | ₹0.5758 | -3.08% |
| CAD | ₹64.8971 | -2.78% |
| AUD | ₹60.9125 | -5.82% |
| CHF | ₹108.1432 | -5.81% |
| CNY | ₹13.9057 | -1.85% |
