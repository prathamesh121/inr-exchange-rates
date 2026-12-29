# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-29

| Currency | 1 unit in INR | Change vs 2026-11-27 |
|---|---|---|
| USD | ₹93.5279 | +1.08% |
| EUR | ₹99.7506 | -1.65% |
| GBP | ₹119.3317 | -1.49% |
| AED | ₹25.4686 | +1.09% |
| SGD | ₹71.7927 | +0.23% |
| JPY | ₹0.5747 | -0.98% |
| CAD | ₹65.0787 | +0.24% |
| AUD | ₹60.8347 | -0.85% |
| CHF | ₹108.003 | -2.56% |
| CNY | ₹13.9022 | +0.55% |
