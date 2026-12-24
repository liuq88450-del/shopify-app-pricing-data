# Shopify App Pricing Data (open dataset)

Open dataset behind [AppPriceDB](https://apppricedb.com) — Shopify app prices, billing rules, dated answers and a price-change log. Every figure is read from the vendor's pricing page and stamped with a check date.

- 中文说明：[AppPriceDB](https://apppricedb.com/) 是 Shopify 应用价格数据库，逐条核对官网价格并标注核对日期。

**Report:** [2026 Shopify App Pricing Report](https://apppricedb.com/report/2026-shopify-app-pricing/) — 32 apps, 62 billing rules, 114 answers (108 with checked dates). It includes a PDF and JSON/CSV exports built from this dataset.

**AI search visibility check:** 20 buyer-style questions put to Google Gemini, a one-page report showing what the AI says about your brand and competitors, and 3 fixes. [Order on Fiverr →](https://www.fiverr.com/apppricedb/run-an-ai-search-visibility-geo-and-aeo-audit-for-your-brand)

## Files

| File | What it is |
| --- | --- |
| `data/apps.json` | Apps covered, with checked dates |
| `data/prices.json` | Published plans, price points and billing units |
| `data/rules.json` | Billing rules (overage, caps, seats, usage) |
| `data/answers.json` | Dated answers to common pricing questions |
| `data/price-changes.json` | Log of observed price changes |

## Live API

Same data is served with CORS from the site, no key:

- https://apppricedb.com/data/apps.json
- https://apppricedb.com/data/prices.json
- https://apppricedb.com/data/rules.json
- https://apppricedb.com/data/answers.json
- https://apppricedb.com/data/price-changes.json

## License

Data is published under CC BY 4.0 — reuse with attribution and a link back to https://apppricedb.com/. Prices change; always check the vendor's page before buying.

## Updates

Data is re-checked from vendor pricing pages; the latest check date for each app is in `apps.json` (`checked`). See the site footer for the current "prices checked" date.
