# Task 2 — Exploratory Data Analysis & Business Intelligence

**Internship:** ApexPlanet Software Pvt Ltd — Data Analyst Internship  
**Author:** Chidananda M  
**Original Repository:** [https://github.com/Chida-46/apex_task_2](https://github.com/Chida-46/apex_task_2)  
**LinkedIn Post:** [View Task 2 Post](https://www.linkedin.com/feed/update/urn:li:activity:7516518837358624769/)

---

## 1. Project Overview
This project performs exploratory data analysis (EDA) and relational business intelligence on the cleaned ApexPlanet sales dataset using Python, MySQL, and Microsoft Excel.

## 2. Business Problem
Management required a structured breakdown of revenue trends, top-performing products and categories, city-level revenue, and customer demographics—backed by a normalized relational SQL layer that avoids fan-out revenue inflation.

## 3. Objectives
- Perform multi-dimensional EDA in Python (`ApexPlanet_Task2_EDA.ipynb`).
- Design and query a normalized MySQL database (`apexplanet_eda`) in `ApexPlanet_Task2.sql`.
- Reconcile raw table revenue against joined table revenue to verify relational integrity.
- Build an interactive multi-sheet Excel BI dashboard (`ApexPlanet_Task2_Dashboard.xlsx`).

## 4. Dataset Description
- **File:** `apexplanet_cleaned_sales.csv` (`1,000` rows × `17` columns, adding `Calculated_Sales` and `Sales_Difference` = `0` across all rows).
- **Period:** `2025-01-01` to `2026-01-01` | **Total Revenue:** `139,399,439.65 MU`.

## 5. Tools and Technologies
- Python & Pandas (Jupyter Notebook)
- MySQL & SQL
- Microsoft Excel (Pivot/Summary sheets & 4-chart `DashBoard` tab)
- Git & GitHub

## 6. Methodology
1. **Python EDA:** Computed univariate and bivariate distributions across category, product, city, age, gender, and month.
2. **MySQL Relational Modeling:** Created `apexplanet_eda` with fact table `sales` and dimension tables `customers` and `products`.
3. **Data Integrity Verification in SQL:** Detected `Customer_ID`s mapping to multiple `Customer_Name`s, deduplicated dimension tables using `GROUP BY`, and verified `Original_Revenue == Joined_Revenue` (`139,399,439.65 MU`).
4. **Excel Dashboarding:** Structured summary tabs (`Category_Sales`, `Monthly revenue`, `Top products`, `City revenue`, `Raw_Data`) feeding a `DashBoard` sheet with 4 native charts.

## 7. Data Preparation
Verified `Calculated_Sales - Total_Sales = 0` for all `1,000` records and normalized `customers` (`Customer_ID` primary key) and `products` (`Product` primary key) in MySQL.

## 8. Analysis and Implementation
- `ApexPlanet_Task2_EDA.ipynb` (19 cells): Python exploratory analysis.
- `ApexPlanet_Task2.sql` (271 lines): Revenue by product, monthly trend (`DATE_FORMAT`), category, city, gender, SQL `CASE` age groups (`Under 25`, `25-34`, `35-44`, `45-54`, `55+`), and relational join validation.
- `ApexPlanet_Task2_Dashboard.xlsx`: 6-sheet Excel workbook with 4 embedded charts.

## 9. Key Findings
- **Top Category:** Electronics led revenue at `50,778,581.70 MU` (`36.43%` of total revenue).
- **Top Product by Volume:** Mobile led units sold (`1,008` units); Laptop led revenue (`25,443,008.51 MU`).
- **Top City:** Patna recorded the highest city revenue (`19,285,966.89 MU`).
- **Top SQL Age Group:** Customers aged `35–44` (closed SQL `BETWEEN 35 AND 44` interval) contributed the highest revenue among SQL age cohorts.
- **SQL Join Reconciliation:** `Original_Revenue` and `Joined_Revenue` matched exactly after dimension deduplication.

## 10. Business Recommendations
- Monitor stock levels for Mobile and Laptop across high-volume hubs (Patna, Kolkata, Bengaluru, Mumbai).
- Investigate why multiple customer names share the same `Customer_ID` in the source ledger.

## 11. Challenges and Limitations
- `SELECT DISTINCT` initially produced duplicate `Customer_ID` rows in `customers` due to colliding names/demographics, which would inflate joined revenue if not grouped.
- Closed SQL age-group intervals (`35–44`) differ slightly from half-open Pandas/Task 3 intervals (`36–45`), reconciled later in Task 4.

## 12. Deliverables
- `ApexPlanet_Task2_EDA.ipynb`
- `ApexPlanet_Task2.sql`
- `ApexPlanet_Task2_Dashboard.xlsx`
- `apexplanet_cleaned_sales.csv`

## 13. How to Access or Reproduce the Project
1. Clone: `git clone https://github.com/Chida-46/apex_task_2.git`
2. Run `ApexPlanet_Task2_EDA.ipynb` in Jupyter, load `apexplanet_cleaned_sales.csv` into MySQL, execute `ApexPlanet_Task2.sql`, and open `ApexPlanet_Task2_Dashboard.xlsx` in Excel.

## 14. Original Repository Link
[https://github.com/Chida-46/apex_task_2](https://github.com/Chida-46/apex_task_2)
