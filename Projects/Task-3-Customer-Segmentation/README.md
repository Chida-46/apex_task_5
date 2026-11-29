# Task 3 — Customer Segmentation & Power BI Dashboard

**Internship:** ApexPlanet Software Pvt Ltd — Data Analyst Internship  
**Author:** Chidananda M  
**Original Repository:** [https://github.com/Chida-46/apex_task_3](https://github.com/Chida-46/apex_task_3)  
**LinkedIn Post:** [View Task 3 Post](https://www.linkedin.com/posts/chidananda-m-8a2791341_apexplanet-internship-task3-activity-7525933016863440896-9jUk)

---

## 1. Project Overview
This project delivers an interactive Power BI dashboard (`apex.pbix`) and a 12-section deep-dive report analyzing five core business KPIs, customer age-group segmentation, and product, category, city, gender, and monthly sales trends.

## 2. Business Problem
Decision-makers needed a self-service interactive reporting layer to answer: *"Which customer segments contribute most to sales, and how can the business use customer, product, city, and monthly trends to guide commercial decisions?"*—while transparently documenting data-quality caveats.

## 3. Objectives
- Define and calculate five core business KPIs using DAX.
- Perform a customer age-group segmentation deep-dive (`Customer_Age_Group`).
- Analyze revenue by category, product, city, gender, and month.
- Build an interactive Power BI Desktop report with slicers for City, Category, Gender, Age Group, and Order Date.
- Document data-quality limitations and practical business recommendations.

## 4. Dataset Description
- **File:** `apexplanet_cleaned_sales.xlsx`
- **Verified Records:** `1,000` transaction rows (`17` columns) | `992` distinct `Order_ID`s | `947` distinct `Customer_ID`s.
- **Date Coverage:** `2025-01-01` to `2026-01-01`.
- **Currency:** Reported in **Monetary Units (MU)** / workbook units (the source workbook contains no currency code or symbol).

## 5. Tools and Technologies
- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Data Modeling & Sales Analytics
- Data Visualization

## 6. Methodology
1. **Power Query Ingestion:** Imported `apexplanet_cleaned_sales.xlsx` via `Get Data -> Excel Workbook -> Transform Data` and enforced types (`Order_Date` as Date, `Age`/`Quantity` as Whole Number, sales/price as Numeric).
2. **Date Modeling:** Created a Date table with a numeric Year-Month sort key for chronological monthly trending.
3. **DAX KPI Layer:** Authored 5 core measures on the `Sales` table:
   - `Total Revenue = SUM(Sales[Total_Sales])` → `139,399,439.65 MU`
   - `Total Orders = DISTINCTCOUNT(Sales[Order_ID])` → `992`
   - `Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)` → `140,523.63 MU`
   - `Total Customers = DISTINCTCOUNT(Sales[Customer_ID])` → `947`
   - `Revenue per Customer = DIVIDE([Total Revenue], [Total Customers], 0)` → `147,201.10 MU`
4. **Interactive Report Design:** Built KPI cards, trend visuals, segmentation charts, and interactive slicers.

## 7. Data Preparation
Workbook-level checks confirmed `0` missing cells, `0` exact duplicate rows, and `Sales_Difference = 0` across all `1,000` rows. Three critical caveats were documented:
- **8 repeated `Order_ID` rows** beyond the first occurrence (`992` distinct orders vs. `1,000` rows).
- **47 `Customer_ID`s** appear in more than one `Customer_Age_Group`.
- **Incomplete January 2026:** Only `5` rows (`809,389.99 MU`, `0.58%` of total revenue) on `2026-01-01`.

## 8. Analysis and Implementation
Documented in `ApexPlanet_Task3_Deep_Dive_Report.docx` and implemented in `apex.pbix`. *(Note: No live Power BI Service URL is published; `.pbix` is provided for local Power BI Desktop inspection.)*

## 9. Key Findings
- **Five Core KPIs:** `139,399,439.65 MU` Total Revenue | `992` Orders | `140,523.63 MU` AOV | `947` Customers | `147,201.10 MU` Revenue per Customer.
- **Top Age Segment:** `36–45` led recorded revenue at `31,533,245.71 MU` (`22.6%`), followed by `26–35` (`29,632,336.96 MU`).
- **Top Category & Product:** Electronics (`50,778,581.70 MU`, `36.4%`) and Laptop (`25,443,008.51 MU`).
- **Top City & Peak Month:** Patna (`19,285,966.89 MU`) and March 2025 (`13,059,899.94 MU`).

## 10. Business Recommendations
- Investigate purchasing drivers of the `36–45` cohort before assuming higher profitability or retention.
- Review Electronics margin, stock availability, and returns alongside revenue.
- Resolve `13` `City = 'Unknown'` records (`1,540,617.54 MU`) before regional allocation.
- Exclude or label partial January 2026 in month-over-month comparisons.
- Remediate the `47` overlapping `Customer_ID` assignments before publishing segment-level customer rankings.

## 11. Challenges and Limitations
- Because `47` Customer IDs span multiple age groups, segment-level distinct customer counts overlap and do not sum to `947`.
- The original repo did not include exported PNG screenshots or a PDF export of the `.docx` report, and no live Power BI Service URL is available.

## 12. Deliverables
- `apex.pbix` — Power BI Desktop report
- `ApexPlanet_Task3_Deep_Dive_Report.docx` — 12-section analytical report
- `apexplanet_cleaned_sales.xlsx` — Cleaned dataset

## 13. How to Access or Reproduce the Project
1. Clone: `git clone https://github.com/Chida-46/apex_task_3.git`
2. Open `apex.pbix` in **Microsoft Power BI Desktop** to interact with KPIs and slicers.
3. Read `ApexPlanet_Task3_Deep_Dive_Report.docx` for full narrative analysis.

## 14. Original Repository Link
[https://github.com/Chida-46/apex_task_3](https://github.com/Chida-46/apex_task_3)
