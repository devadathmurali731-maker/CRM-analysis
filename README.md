# CRM-analysis
Interactive Power BI CRM Sales &amp; Pipeline Intelligence Dashboard analyzing win rates, deal-stage conversion, regional performance, top sales reps, and sector revenue.
# Customer Relationship Management (CRM) Sales & Pipeline Analysis

An interactive Power BI business intelligence solution designed to evaluate B2B sales performance, deal-stage conversion efficiency, regional productivity, sales representative rankings, and sector-level customer revenue.

---

## Executive Summary & Business Objective
Sales leadership needs real-time visibility into pipeline health, product-level revenue drivers, and regional conversion bottlenecks. This multi-page Power BI report transforms raw CRM opportunity records into actionable intelligence across three core analytical views:

1. **CRM Sales Performance (Executive Overview):** Tracks won revenue, deal closure volume, win rate, pipeline stage distribution, and monthly revenue seasonality.
2. **Sales Performance & Segmentation:** Compares regional office output (West, Central, East) and ranks top-performing sales agents by closed-won revenue.
3. **Product & Customer Insights:** Evaluates average deal sizes by product line and breaks down revenue contribution across industry sectors and enterprise accounts.

---

## Dashboard Pages & Visual Walkthrough

### 1. Executive Overview | Sales Intelligence
![Executive Overview](images/01_executive_overview.png)
* **Core KPIs (Filtered view — GTX Plus Pro):**
  * **Total Won Revenue:** $3M
  * **Total Closed Deals:** 745
  * **Won Deals:** 479
  * **Win Rate:** 64.0% (`0.64`)
* **Pipeline Distribution:** Visualizes opportunity volume across `Won` (49.48%), `Lost` (27.48%), `Engaging` (18.18%), and `Prospecting` (4.86%) stages.
* **Seasonality & Trend Tracking:** Tracks monthly won revenue fluctuations from March 2017 through December 2017, highlighting recurring peaks in May, September, and December.
* **Interactive Product Slicers:** Left-rail navigation buttons (`GTK 500`, `GTX Basic`, `GTX Plus Basic`, `GTX Plus Pro`, `GTXPro`, `MG Advanced`, `MG Special`) dynamically filter every visual across the report.

---

### 2. Sales Performance & Segmentation
![Sales Performance and Segmentation](images/02_sales_segmentation.png)
* **Regional Comparison:** Benchmarks closed-won revenue and conversion efficiency across the **West**, **Central**, and **East** regional offices.
* **Sales Agent Leaderboard:** Ranks the Top 10 sales representatives by won revenue (led by **Kary Hendrixson**, **Kami Bicknell**, and **Vicki Laflamme**), enabling targeted coaching and quota benchmarking.

---

### 3. Product & Customer Insights
![Product and Customer Insights](images/03_product_customer_insights.png)
* **Deal Value & Sector Concentration:** Evaluates average won deal value alongside total sector revenue (e.g., **MG Advanced** generating **$315K** in the **Medical** sector with an average deal value of **$3.35K**).
* **Top Enterprise Accounts:** Identifies high-value client accounts within selected sectors, including **Isdom**, **Labdrill**, **Ron-tech**, **Condax**, and **Betatech**.

---

## Key Analytical Insights
* **Strong Conversion Efficiency:** Closed opportunities convert at an overall **64% win rate** (479 won out of 745 closed deals), with nearly half of all created opportunities reaching the `Won` stage.
* **Cyclical Revenue Peaks:** Monthly revenue follows a distinct quarterly rhythm, peaking in **May**, **September**, and **December** while dipping in April, July, and October—indicating strong end-of-quarter closing pushes.
* **Top-Heavy Sales Performance:** Revenue generation among sales agents shows clear top-tier concentration, where the top three representatives drive a substantial share of regional revenue compared to the lower quartile.
* **High-Value B2B Verticals:** Filtering by product and sector reveals concentrated enterprise demand in verticals such as **Medical**, providing clear prioritization for account-based marketing.

---

## Technical Implementation
* **Tool:** Microsoft Power BI Desktop
* **Data Modeling & Preparation:** Structured relational CRM tables (`Opportunities`, `Products`, `Sales Agents`, `Accounts`) for fast cross-filtering.
* **DAX Measures Created:**
  * `Total_won_revenue` — Sum of closed-won deal value
  * `Total_Closed_Deals` — Count of all resolved (`Won` + `Lost`) opportunities
  * `Won_deals` — Count of opportunities in the `Won` stage
  * `Win_Rate` — Ratio of `Won_deals` to `Total_Closed_Deals`
  * `Average Won Deal Value` — Mean revenue per closed-won opportunity
* **UX & Design:** Monochrome executive theme with persistent product slicer navigation and clean card-based KPI hierarchy.

---

## How to Use This Project
1. Download `CRM_dashboard_16.pbix` from this repository.
2. Open the file in **Microsoft Power BI Desktop** (free download from Microsoft).
3. Use the product buttons on the left panel or the dropdown slicers (`Product`, `Sector`) to explore specific segments interactively.
```[cite: 2, 3, 4, 5]

---

### Quick Tip Before You Upload
* **Fix two minor typos in your `.pbix` titles (optional, takes 30 seconds):** On Page 1, `"Oppurtunity created in dealstage"` has a small spelling typo (`Opportunity`), and on the cover/Page 2, `"PERFOMANCE"` is missing an `R` (`PERFORMANCE`). Fixing those before exporting your PNG screenshots will make your portfolio look even sharper to hiring managers.
* **Upload the 3 report screenshots** into an `images/` folder in your GitHub repo using the exact filenames listed in the `README.md` (`01_executive_overview.png`, `02_sales_segmentation.png`, `03_product_customer_insights.png`) so they render automatically on the main page.
