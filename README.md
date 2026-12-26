# INR Exchange Rates

A daily record of what one unit of major world currencies costs in Indian rupees, from the free [ExchangeRate-API](https://www.exchangerate-api.com/docs/free). Every day adds a row to [`data/rates.csv`](data/rates.csv), building a history you can chart or load into a spreadsheet.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Rates on 2026-12-26

| Currency | 1 unit in INR | Change vs 2026-11-24 |
|---|---|---|
| USD | ₹92.9454 | -0.06% |
| EUR | ₹99.3739 | -2.07% |
| GBP | ₹118.7931 | -2.07% |
| AED | ₹25.3088 | -0.05% |
| SGD | ₹71.495 | -0.64% |
| JPY | ₹0.5738 | -1.76% |
| CAD | ₹64.7207 | +0.02% |
| AUD | ₹60.5987 | -1.67% |
| CHF | ₹107.5847 | -2.61% |
| CNY | ₹13.9063 | +0.13% |
