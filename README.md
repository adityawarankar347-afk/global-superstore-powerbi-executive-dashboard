# Global Superstore — Executive Sales, Profitability & Operations Dashboard (Power BI)

![Executive Overview](executive_overview.png)

## Project Overview
An end-to-end Business Intelligence and Data Modeling solution built in **Microsoft Power BI Desktop** analyzing **51,290 order-line records** (**25,728 unique orders**) across global markets, customer segments, product categories, and regional managers. Designed to move beyond static reporting into interactive root-cause profitability and return-rate diagnostics.

---

## Key Business Metrics & Audit Summary
* **Total Revenue:** `$12,642,501.91`
* **Total Net Profit:** `$1,467,457.29` (`11.61%` Overall Profit Margin)
* **Total Orders:** `25,728` unique orders (`178,312` total units sold)
* **Returned Orders:** `1,079` orders (`4.19%` Return Rate | `$525,932` returned sales value)

---

## Data Engineering & Star-Schema Modeling
1. **Power Query ETL (`M`):**
   * Standardized data types across all 51,290 order-line rows and engineered `Shipping_Days` (`Ship Date - Order Date`) and `Discount_Band` (`0%`, `1%–20%`, `21%–40%`, `>40%`).
   * Deduplicated `Returns` to `1,079` unique returned `Order ID`s and removed redundant `Region` fields to prevent ambiguous filter paths.
   * Standardized `People` (`Eastern Canada` & `Western Canada` mapped to `Canada`) to `23` unique regional manager mappings.
2. **Star-Schema Architecture:**
   * Built a dynamic DAX `Dim_Date` calendar table (`1,461` days) marked as the official Date Table with chronological month sorting.
   * Established clean single-direction `1:*` relationships from `Dim_Date`, `Returns`, and `People` into the central `Orders` fact table, with a dedicated `_Measures` table housing 13 DAX KPIs and Time-Intelligence measures (`SAMEPERIODLASTYEAR`, `YoY Sales Growth %`, and dynamic executive insight banners).

![Star Schema Data Model](star_schema_model.png)

---

## Dashboard Pages & Interactive Features
* **1. Executive Overview:** Tracks top-line revenue, profit, margin, YoY growth, monthly seasonality, segment share, and global geographic distribution. Includes a **Field Parameter (`Metric_Selector`)** to dynamically toggle KPIs and a **custom Report Page Tooltip (`Tooltip_Market_Detail`)**.
* **2. Product & Discount Profitability:** Evaluates sub-category profit margins with rule-based conditional formatting, maps discount bands against margin erosion, and isolates Top 5 profitable vs. Bottom 5 loss-making SKUs.
* **3. Regional Managers & Returns:** Benchmarks regional manager performance across margin, return rate, and fulfillment speed (`Avg Shipping Days`) by `Ship Mode`.
* **Interactive Navigation & Root-Cause Drill-Through:** Includes cross-page synced slicers (`Year`, `Market`, `Segment`), a one-click **Reset Filters** bookmark button, and an **Order-Level Drill-Through (`Order_Drillthrough`)** page for inspecting individual loss-making transactions.

| Product & Discount Profitability | Regional Managers & Returns |
| :---: | :---: |
| ![Product Profitability](product_discount_profitability.png) | ![Regional Managers](regional_managers_returns.png) |

### Order-Level Root-Cause Drill-Through
![Order Drill-Through](order_drillthrough.png)

---

## Key Analytical Findings & Recommendations
1. **Margin Erosion Above 20% Discount:** Orders with `0%` to `20%` discounts sustain healthy positive margins, whereas discounts exceeding `20%` consistently drive negative order profitability. Implementing an approval threshold for discounts `>20%` is the highest-leverage margin recovery action.
2. **Sub-Category Loss Concentration:** **Copiers** (`+$258.6K`) and **Phones** (`+$216.7K`) anchor overall profitability, while **Tables** (`-$64.1K`) is the sole net loss-making sub-category due to heavy discounting and high shipping costs.
3. **Regional Revenue vs. Margin Divergence:** **Asia Pacific** leads top-line revenue (`$4.04M`), while **Europe** achieves higher total net profit (`$449.6K`), highlighting stronger pricing discipline in European markets.

---

## Repository Files
* `Global_Superstore_Executive_Dashboard.pbix` — Interactive Power BI Desktop report & Star-Schema data model
* `Global_Superstore_Executive_Dashboard.pdf` — Multi-page static PDF export for instant browser viewing
* `global_superstore.xlsx` — Raw Global Superstore dataset (`Orders`, `Returns`, `People`)
* `*.png` — High-resolution dashboard & data model screenshots

---

## Tools & Technologies
* **Power BI Desktop** (Power Query M, Star-Schema Modeling, DAX Time Intelligence, Field Parameters, Bookmarks, Drill-Through, Custom Tooltips)
* **Dataset:** Global Superstore Retail Dataset (`51,290` records)

---

## Author
**Aditya Warankar**
* **LinkedIn:** [linkedin.com/in/aditya-warankar-2013571b9](https://www.linkedin.com/in/aditya-warankar-2013571b9)
