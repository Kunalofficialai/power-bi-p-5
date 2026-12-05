# power-bi-p-5
https://drive.google.com/drive/folders/1jcrjZlAH7a8GXtxz3vAdLdmECrYMbWMY?usp=sharing



https://github.com/Kunalofficialai/power-bi-p-5.git


https://1drv.ms/u/c/533ded077070811e/IQAymSmui47cQI-p6_7aUlslAfxKKOu3JTR1q-j-0wt4ZHQ?e=EidwD0







# Asian Paints Sales Analytics Dashboard

An interactive **Power BI sales analytics report** built around the supplied Asian Paints `.pbix` file and CSV dataset bundle. The report is designed to explore sales performance across regions, products, dealers, customers, inventory, targets, and time.

## Project contents

```text
.
├── ASIAN_PAINTS_SALES_ANALYTICS.pbix
├── DATASETS (2).zip
└── README.md
```

The ZIP archive contains the following CSV files under `Dataset/`:

| File | Purpose / fields available |
|---|---|
| `DimDate.csv` | Calendar attributes: date, year, quarter, month, month name |
| `DimRegion.csv` | Region, zone, state, city |
| `DimProduct.csv` | Product name, category, subcategory |
| `ProductCostMaster.csv` | Manufacturing, packaging, and transportation costs |
| `DimDealer.csv` | Dealer name, type, city, state |
| `DimCustomer.csv` | Customer name and customer type |
| `FactSales.csv` | Invoice, date, product, dealer, customer, region, quantity, sales, discount, net sales, cost, and profit |
| `FactTargets.csv` | Revenue and profit targets by date, region, and product |
| `FactDealerVisits.csv` | Dealer visits, sales representative, visit type, and revenue generated |
| `FactInventory.csv` | Opening and closing stock by date, product, and region |
| `MarketingCampaigns.csv` | Campaign name, budget, and spend |

## Report pages

The supplied Power BI report contains five pages:

1. **Executive Overview** — high-level business overview and key performance indicators.
2. **Regional Performance** — geographic and regional performance analysis.
3. **Product Analytics** — product and category analysis.
4. **Dealer Performance** — dealer-level performance and visit analysis.
5. **Trends & Executive Summary** — trend analysis and summary view.

The report canvas is configured at 1536 × 1024 pixels (Fit to Page).

## Dashboard capabilities

The report definition includes KPI cards, slicers, buttons, text and image elements, and analytical visuals such as:

- Line and column charts
- Clustered bar charts
- Donut and treemap charts
- Map visuals
- Scatter chart
- Pivot tables
- Line and clustered-column combination chart

The report also defines visual interactions for cross-filtering between visuals. The exact values shown depend on the supplied model, filters, and refresh state.

## Dataset overview

The supplied CSV bundle contains 11 tables, with approximately 638,610 data rows in total (based on the files supplied).

| Table | Approx. rows |
|---|---:|
| DimDate | 1,460 |
| MarketingCampaigns | 1,000 |
| DimRegion | 150 |
| DimProduct | 500 |
| ProductCostMaster | 500 |
| DimDealer | 5,000 |
| DimCustomer | 100,000 |
| FactTargets | 30,000 |
| FactDealerVisits | 100,000 |
| FactInventory | 100,000 |
| FactSales | 300,000 |

*Row counts are approximate and exclude CSV header rows.*

## Requirements

- Microsoft Power BI Desktop
- The supplied `ASIAN_PAINTS_SALES_ANALYTICS.pbix` report
- The supplied `DATASETS (2).zip` archive for the source CSV files, if data needs to be reloaded or refreshed

## How to open the report

1. Download or copy both supplied project files into a local project folder.
2. Extract `DATASETS (2).zip`.
3. Open `ASIAN_PAINTS_SALES_ANALYTICS.pbix` in Power BI Desktop.
4. If Power BI prompts for data-source credentials or reports missing source files, use **Transform data → Data source settings** to review the existing source paths and update them to the extracted CSV locations.
5. Select **Refresh** to reload the data after confirming that all source paths and required relationships are valid.
6. Use the page tabs and slicers to explore the report.

> Note: The exact source-path configuration, model relationships, DAX measures, and refresh credentials should be verified in Power BI Desktop. They are not inferred or documented here where they could not be confirmed from the supplied files.

## Suggested analysis workflow

1. Start with **Executive Overview** for the headline metrics.
2. Use **Regional Performance** to compare geographic performance.
3. Review **Product Analytics** to investigate product and category results.
4. Explore **Dealer Performance** for dealer and visit-related insights.
5. Finish with **Trends & Executive Summary** to review time-based patterns and the overall summary.

## Data dictionary at a glance

- **Sales measures:** `Quantity`, `SalesAmount`, `DiscountAmount`, `NetSales`, `CostAmount`, `ProfitAmount`
- **Target measures:** `RevenueTarget`, `ProfitTarget`
- **Inventory measures:** `OpeningStock`, `ClosingStock`
- **Dealer visit measure:** `RevenueGenerated`
- **Campaign measures:** `Budget`, `Spend`
- **Product cost components:** `ManufacturingCost`, `PackagingCost`, `TransportationCost`

## Notes

- This README documents the supplied Asian Paints Sales Analytics Power BI project and its accompanying CSV files.
- It does not claim that the report has been redesigned or that the underlying PBIX model has been modified.
- Validate data-source paths, relationships, measures, and refresh results before publishing or sharing the report.
