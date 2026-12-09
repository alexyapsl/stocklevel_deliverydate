# Stock Level Check

Internal tool to check live stock levels and shipping ETAs from Samsung HK shop API.

## Features
- Clean table showing SKU, Product Name, Stock Level, Shipping ETA
- Filter box for the tracked product list + stock/ETA filters
- Live lookup box accepting **SKU or product name**, with typeahead suggestions
  (name ↔ SKU mapping from https://sehk-magic.pages.dev/public/data/sku-ref.csv)
- Manual refresh button (no auto-refresh)
- Export to CSV / Excel
- Batch API calls (max 4 SKUs per call — Samsung API hard limit)
- 100% static — works on GitHub Pages

## Project Structure
```
stocklevel_deliverydate/
├── index.html
├── data/
│   └── products.json
├── scripts/
└── README.md
```

## Deployment (GitHub Pages)

Served from the `main` branch at:
`https://alexyapsl.github.io/stocklevel_deliverydate/`

## Local Testing

**Do NOT open `index.html` directly** (file:// URLs block fetch requests due to CORS).

```bash
# Option 1: Using npx
npx serve .

# Option 2: Using Python
py -m http.server 8000
```

Then open: `http://localhost:3000` (or `http://localhost:8000`).

## Notes
- All data is fetched client-side → no server required
- API source: `https://p1-sms-api-cdn.shop.samsung.com/hk/servicesv2/getSimpleProductsInfo`
- If the SKU-ref CSV is unreachable, the lookup box silently falls back to SKU-only mode

--- 
Built for internal Samsung HK operations.
