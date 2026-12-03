# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-03

| Currency | 1 unit in INR | Change vs 2026-11-02 |
|---|---|---|
| USD | ₹93.0839 | -2.10% |
| EUR | ₹100.8573 | -4.83% |
| GBP | ₹120.9921 | -4.84% |
| AED | ₹25.3447 | -2.09% |
| SGD | ₹71.8236 | -3.31% |
| JPY | ₹0.5771 | -4.26% |
| CAD | ₹65.2656 | -3.97% |
| AUD | ₹61.7513 | -7.60% |
| CHF | ₹109.4811 | -4.97% |
| CNY | ₹13.8802 | -2.87% |
