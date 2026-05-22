# Superstore Sales Performance & Interactive Business Intelligence Dashboard
An enterprise-grade Power BI optimization project transforming raw retail data into actionable strategic insights. This repository contains the complete interactive data model (`.pbix`), high-resolution visual reports, and executive summaries designed to isolate revenue drivers, evaluate regional performance variations, and eliminate logistical inefficiencies.
---
## 💻 Project Artifacts
* **Interactive Power BI Desktop File:** `PowerBI_SalesDashboard.pbix` (Download to explore interactive cross-filtering, tooltips, and drill-downs)
* **Executive PDF Report:** `SalesDashboard_Overview.pdf` (For quick, non-interactive visual inspection)
* **Visual Dashboards:** Optimized PNG snapshots (`Sales_Visual1.png`, `Sales_Visual2.png`, `Sales_Visual3.png`) providing immediate design clarity
---
## 🮰 Project Overview & Business Goals
In competitive retail markets, scaling revenue while maintaining healthy profit margins requires precise data tracking across diverse product mix categories and complex logistical networks. This project aims to address the following key operational questions:
* **Customer Segmentation:** Which buyer cohorts (Consumer, Corporate, Home Office) generate the highest lifetime value and order velocity?
* **Product Profitability Matrix:** Which product categories perform best, and which specific sub-categories are experiencing margin dilution?
* **Geographic Performance Mapping:** Where are underperforming geographic regions or structural distribution gaps located?
* **Shipping & Fulfillment Optimization:** How do different shipping modes impact localized profit margins?
---
## 📰 Data Architecture & Star Schema Design
To guarantee optimal calculation speeds and seamless interactive filtering, the underlying dataset was restructured from a flat-file format into an optimized **Star Schema analytical data model**.
* **Fact Table:** `Fact_Sales` (Tracks core transactional values: Sales Amount, Profit, Discount %, Quantity, Order ID, and Order Date)
* **Dimension Tables:**
  * `Dim_Customers`: Fields for Customer ID, Name, Segment, and Historical Value Cohorts.
  * `Dim_Products`: Tracks hierarchy from Category down to individual Sub-Category and Product Name.
  * `Dim_Geography`: Maps regional performance across Country, Region, State, and City designations.
  * `Dim_Calendar`: A dedicated, continuous Date table enabling time-intelligence calculations (YoY Growth, Rolling Averages).
---
## 💻 Advanced DAX Measures (Sample Implementations)
The dashboard relies on custom Data Analysis Expressions (DAX) rather than basic implicit fields to compute core key performance indicators:
```dax
// 1. Core Revenue Calculation
Total Sales = SUM(Fact_Sales[Sales_Amount])
// 2. Comprehensive Profit Margin Percentage
Profit Margin % = DIVIDE(SUM(Fact_Sales[Profit]), [Total Sales], 0)
// 3. Year-Over-Year Sales Growth Comparison
Sales YoY Growth = VAR PreviousYearSales = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Dim_Calendar[Date]))
        RETURN DIVIDE([Total Sales] - PreviousYearSales, PreviousYearSales, 0)
