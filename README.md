# Olist Tableau Project

## Files
- `Olist_Tableau_Dashboard.twbx` — packaged Tableau workbook (data embedded, opens in Tableau Desktop / Tableau Public)
- `Olist_Dashboard_Preview.png` — preview of the dashboard design (dark navy + purple/magenta, same style as the reference)
- `Olist_Insights_and_Dictionary.xlsx` — KPIs, monthly trend, categories, states, payments, reviews, data dictionary

## Workbook contents
Dashboard: **Olist Executive Dashboard** (1600×1080)
Worksheets: KPI Revenue, KPI Orders, KPI AOV, KPI Review, KPI OnTime, Monthly GMV Trend,
Category GMV, State GMV, Payment Mix, Review Distribution, Delivery vs Review, Top Cities,
Category Detail, Monthly Detail.
Filter actions: clicking a category filters states and vice versa.

## KPIs (delivered orders)
- Total orders 99,441 — delivered 96,478 (97.0%), 110,197 items
- GMV R$13.22M — Freight R$2.20M — Revenue (GMV+freight) R$15.42M — AOV R$159.9
- Avg review 4.09/5 — 5-star 57.8% — 1-star 11.5%
- On-time delivery 91.9% — avg delivery 12.6 days (median 10.2)
- Jan–Aug GMV growth 2017→2018: +141% — peak month Nov 2017 (R$988K, Black Friday)

## Key insights
1. Health & Beauty is the top GMV category (R$1.23M, 9.3%); Watches & Gifts is second with a much higher avg price (~R$199).
2. São Paulo state alone drives 38% of GMV (40,501 orders); top 3 states (SP+RJ+MG) ≈ 63%.
3. Credit card dominates payments (78.5% of value); boleto is second (18.0%).
4. Late delivery is the biggest satisfaction killer: review drops from 4.29 (on time) to 2.57 (late).
5. Repeat customers are only 3.1% — retention/loyalty is the clearest growth gap.
6. Top 100 sellers generate 45.5% of GMV — seller concentration risk/opportunity.

## Data model notes
- Source: the two Google Drive Excel files (Olist Brazilian e-commerce dataset).
- The workbook uses one analysis-ready table (`olist_data`, 112,650 order-item rows) joining
  orders, items, payments, customers, sellers, products, category translation and reviews.
- `Order Weight = 1 / items in order` prevents order-level KPIs (orders, review, on-time) from
  being double-counted on multi-item orders. Calculated fields in Tableau implement all KPIs.
- Tableau cannot reproduce CSS-style gradients natively, so the workbook uses the same dark-navy
  cards with purple/magenta palettes; the PNG shows the exact target look.
