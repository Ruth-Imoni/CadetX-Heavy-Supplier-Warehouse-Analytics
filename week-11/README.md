# Week 11: Business Performance Analytics

## Project Overview

Reviews business performance across 6 branches, 500 customers, and 30 products from January 2019 to December 2024 on all delivered sales orders. Revenue fell 3.84% in 2024 compared with 2023 on a pre-GST basis, driven mainly by Ahmedabad West Hub and the Engine and Hydraulic categories. Profit margin sits near 21.56% across periods, branches, and segments, so cost basis verification is needed before final decisions.
   
**Stakeholders:** Management, Finance, Sales, Operations

---

## Team

| Name | Role | Task |
|------|------|------|
| Ruth | SQL Analyst & Scrum Master | SQL queries, validation, README |
| Tobiloba | Power BI Analyst | Data model and dashboard |

---

## Business Questions

1. Is the business growing in revenue and profitability?
2. Which products and categories drive business performance?
3. Which customers contribute the most revenue?
4. Which branches or warehouses perform best?
5. What factors explain business underperformance?
6. What actions can improve overall business performance?

---

## Datasets Used

- `sales_orders_header.csv` — Order date, status, branch, customer, GST-inclusive totals
- `sales_orders_lines.csv` — Product, quantity, pre-GST line total, GST amount
- `products.csv` — Product name, category, unit cost, unit price
- `customers.csv` — Customer ID, customer type
- `branches.csv` — Branch ID, branch name
- `inventory_master.csv` — Stock on hand, maximum stock (provisional)

---

## Tech Stack

- **Query Language:** SQL (aggregations, joins, period comparisons)
- **Visualization:** Power BI
- **Version Control:** GitHub

---

## Key Deliverables

1. Reconciled sales and profit metrics across periods, branches, segments, categories, and products
2. Product review flags for below-average margin and trend shifts
3. 72-month performance series (`monthly_performance_trend.csv`)
4. Power BI multi-page Business Performance dashboard (`sales_fact` star schema)
5. Query catalog and CSV output exports

---

## Dashboard

![Business Performance Dashboard](./business_performance_dashboard.png)

* 📥 **Power BI File:** [`business_performance_dashboard.pbix`](./business_performance_dashboard.pbix)

---

## Dashboard Visuals

**Filters & Model:**
* Star schema with `sales_fact` (117,656 delivered order lines), `Date`, `branches`, `customers`, and `products`

**Page 1: Overview**
* Pre-GST Revenue: 22.96bn, Profit: 4.95bn, Margin: 21.56%, Orders: 18,033, Growth: -3.84%, plus monthly trend line

**Page 2: Branch**
* Revenue: 22.96bn, Orders: 18,033, Units: 1,234,939, Profit: 4,950,006,740, Prior 12M: 3.82bn, Last 12M: 3.68bn, Growth: -3.84% (including CHN001 at 740,907,990 last 12M vs 778,290,680 prior 12M)

**Page 3: Customer**
* Revenue Last 12M: 3.68bn, Total Customers: 500, Total Orders: 18,033, with pre-GST segment charts and table

**Page 4: Product**
* Total Orders: 18,033, Units: 1,234,939, Profit: 4,950,006,740, Margin: 21.56%, top 20 by profit and revenue, and category profit share pie

---

## Key Metrics

| Metric | Value |
|--------|-------|
| Revenue, pre-GST | 22,958,987,430 (22.96bn) |
| Revenue, incl. GST | 29,253,993,162.40 (29.25bn) |
| Total cost | 18,008,980,690 |
| Profit | 4,950,006,740 (4.95bn) |
| Profit margin | 21.56% |
| Orders / Units sold | 18,033 / 1,234,939 |
| Revenue last 12m (2024, pre-GST) | 3,677,995,560 (3.68bn) |
| Revenue prior 12m (2023, pre-GST) | 3,824,675,310 (3.82bn) |
| Revenue growth, pre-GST / incl. GST | -3.84% / -3.85% |
| Profit growth | -3.75% |

---

## Analysis & Results

### Executive Summary

Delivered pre-GST revenue fell by 146.7m (-3.84%) in 2024 against 2023, and profit fell 3.75% from 824.6m to 793.6m. Ahmedabad West Hub dropped 18.00% (-126.2m, 86% of net decline), while Engine (-7.59%) and Hydraulic (-4.32%) drove 144.4m of the shift across categories.

### Key Findings

1. **2024 Revenue Decline:** Pre-GST revenue fell 3.84% and GST-inclusive revenue reached 4.69bn (lowest since 2019; 2020 peaked at 4.99bn).
2. **Branch Concentration of Loss:** Ahmedabad West Hub fell 18.00% (-126.2m), while Hyderabad Logistics grew +6.29% (+31.2m).
3. **Category Drivers:** Engine and Hydraulic account for 144.4m of the 146.7m net decline.
4. **Segment Shifts:** Dealer (-15.44%) and Corporate (-10.35%) fell, while Government (+7.06%) and Retail (+5.50%) grew.
5. **Low Customer Concentration:** Top customer C0153 represents 0.37% of revenue, and top 7 customers hold 2.3%.
6. **Below-Average Margin Products:** Turbocharger TB-900 (17.19%), Engine Block EB-600 (19.75%), Track Chain TC-45 (18.34%), and Transmission Assembly TA-800 (17.96%) sit below 21.56%.
7. **Flat Margin Pattern:** Margins across periods, branches, and segments stay tightly clustered between 21.3% and 21.7%.

---

## Business Recommendations

1. Investigate Ahmedabad West Hub order volume, customer retention, and stock availability behind the 18.00% drop.
2. Review pricing and costs in the Engine category, especially Engine Block EB-600 (-8.63% growth) and Turbocharger TB-900 (-10.92% growth).
3. Address retention in Dealer and Corporate segments where year-on-year revenue fell sharpest.
4. Track Swing Motor SWM-350 (-15.64% growth) monthly and study Hyderabad Logistics (+6.29% growth) drivers.

---

## Data Quality and Validation Log

* **Totals Reconciled:** Header `grand_total` (29,253,993,162.40), pre-GST revenue (22,958,987,430), `sales_fact` line cost (18,008,980,690), 18,033 Delivered orders (1,967 Cancelled excluded), 500 customers, 30 products, and 72 monthly rows all matched.
* **Cost Basis Caveat:** Cost uses `quantity * products.unit_cost` (current unit cost) and yields a uniform ~21.56% margin across periods; verify against historical costs and `products.margin_percentage`.
* **Inventory Caveat:** Inventory figures remain provisional pending stock unit verification.

---

## Scrum Master Notes

**Sprint Goal:** Deliver a reconciled view of revenue, profit, branch, segment, category, and product performance from 2019 to 2024.  
**Actual Output:** Validated SQL queries (Queries 1 to 14 and `sales_fact`), CSV exports, and a 4-page Power BI report.  
**Key Decision:** Use pre-GST `line_total` for core performance analysis and flag cost basis and provisional inventory items before action.  
**Confidence Level:** High on sales and revenue totals; moderate on margin and stock actions pending cost and stock verification.

---

## SQL Queries

### Fact Table Query (Power BI Base)

```sql
-- Week 11 fact table: one row per Delivered order line
-- Revenue basis: line_total (pre-GST). Cost: quantity x products.unit_cost

SELECT
    h.so_id,
    h.order_date,
    h.branch_id,
    h.customer_id,
    l.product_id,
    l.quantity,
    l.line_total,
    l.quantity * p.unit_cost AS line_cost
FROM sales_orders_lines AS l
JOIN sales_orders_header AS h ON l.so_id = h.so_id
JOIN products AS p ON l.product_id = p.product_id
WHERE h.order_status = 'Delivered';
```sql

---

## Output Files

* **SQL Queries:** `week-11/queries/`
* **Data Exports:** `week-11/data/`
  - `revenue_growth_12m.csv`
  - `profit_margin_by_period.csv`
  - `category_performance.csv`
  - `customer_revenue_contribution.csv`
  - `branch_performance.csv`
  - `product_performance.csv`
  - `monthly_performance_trend.csv`
  - `branch_inventory_summary_provisional.csv`
  - `product_review_flags.csv`
  - `kpi_summary.csv`

---

## Files in This Directory

```text
├── README.md (this file)
├── queries/
│   
├── data/
│   ├── revenue_growth_12m.csv
│   ├── profit_margin_by_period.csv
│   ├── category_performance.csv
│   ├── customer_revenue_contribution.csv
│   ├── branch_performance.csv
│   ├── customer_segment_performance.csv
│   ├── product_performance.csv
│   ├── monthly_performance_trend.csv
│   ├── branch_inventory_summary_provisional.csv
│   ├── product_review_flags.csv
│   ├── kpi_summary.csv
│   ├── sales_fact.csv
│   ├── branches.csv
│   ├── customers.csv
│   └── products.csv
└── dashboards/
    └── business_performance_dashboard.pbix
