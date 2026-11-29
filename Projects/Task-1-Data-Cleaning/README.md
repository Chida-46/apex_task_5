# Task 1 — Sales Data Cleaning & Preprocessing

**Internship:** ApexPlanet Software Pvt Ltd — Data Analyst Internship  
**Author:** Chidananda M  
**Original Repository:** [https://github.com/Chida-46/apex_task_1](https://github.com/Chida-46/apex_task_1)

---

## 1. Project Overview
This project establishes the foundational data-hygiene pipeline for the ApexPlanet retail sales dataset. Using Python and Pandas in Jupyter Notebook, the raw Excel ledger was profiled, cleaned, validated, and exported to analysis-ready CSV and Excel formats.

## 2. Business Problem
Raw operational sales exports frequently contain missing demographic/geographic attributes, inconsistent date text formatting, unverified calculated totals, and ambiguous order identifiers. Feeding uncleaned data into BI dashboards or statistical models risks silent aggregation errors and misleading KPIs.

## 3. Objectives
- Inspect dataset dimensions, schemas, data types, and summary statistics.
- Detect and remediate missing values and duplicate records.
- Standardize `Order_Date` into a proper datetime format.
- Investigate repeated `Order_ID` occurrences without losing source traceability.
- Validate `Total_Sales = Quantity * Unit_Price` across all records.
- Engineer time-based and demographic grouping columns for downstream BI.

## 4. Dataset Description
- **Raw File:** `ApexPlanet_DataAnalytics_Dataset.xlsx` (`1,000` rows × `12` columns: `Order_ID`, `Order_Date`, `Customer_ID`, `Customer_Name`, `Age`, `Gender`, `City`, `Product`, `Category`, `Quantity`, `Unit_Price`, `Total_Sales`).
- **Cleaned Output:** `cleaned_sales_dataset.csv` and `cleaned_sales_dataset.xlsx` (`1,000` rows × `16` columns, adding `Sales_Month`, `Sales_Year`, `Customer_Age_Group`, and `Original_Order_ID`).
- **Coverage:** `2025-01-01` to `2026-01-01` | Total Sales: `139,399,439.65 MU` | Total Units: `5,435`.

## 5. Tools and Technologies
- Python 3
- Pandas & NumPy
- Jupyter Notebook (Visual Studio Code)
- `openpyxl`
- Git & GitHub

## 6. Methodology
1. **Structural Profiling:** Checked shape, column types, null counts, and unique values.
2. **Missing Value Remediation:** Imputed `20` missing `Age` values with the dataset median; replaced `13` missing `City` values with `'Unknown'`.
3. **Date Parsing:** Converted `Order_Date` from text/object to datetime.
4. **Order ID Disambiguation:** Identified `8` repeated `Order_ID` occurrences (`ORD100050` appearing 9 times total), assigned unique suffixed IDs (`_FIX01`–`_FIX08`), and preserved raw values in `Original_Order_ID`.
5. **Arithmetic Validation:** Checked `Total_Sales` against `Quantity * Unit_Price` for all `1,000` rows.
6. **Feature Engineering & Export:** Derived `Sales_Year`, `Sales_Month`, and `Customer_Age_Group`, then exported CSV, Excel, and `data_quality_report.csv`.

## 7. Data Preparation
All cleaning transformations are logged in `data_quality_report.csv` (6 documented quality checks), ensuring downstream tasks can trace every modification back to the raw source.

## 8. Analysis and Implementation
Executed in `apex_1_tsk.ipynb` (21 notebook cells) with reproducible Pandas transformations and programmatic validation assertions at the end of the pipeline.

## 9. Key Findings
- **Final Dimensions:** `1,000` rows × `16` columns.
- **Missing Values:** `0` remaining (remediated 20 `Age` and 13 `City` nulls).
- **Exact Duplicate Rows:** `0`.
- **Duplicate Order IDs:** `0` after disambiguation (8 repeated occurrences preserved in `Original_Order_ID`).
- **Sales Calculation Mismatches:** `0` (`Total_Sales == Quantity * Unit_Price` holds for 100% of rows).

## 10. Business Recommendations
- Confirm the 8 repeated `Order_ID` occurrences against the upstream ERP/POS system to determine whether they represent multi-line orders or primary-key generation bugs.
- Audit the 13 `City = 'Unknown'` records (`1,540,617.54 MU`) before regional budget allocation.

## 11. Challenges and Limitations
- Repeated `Order_ID`s were disambiguated under the assumption that each row requires a unique identifier; downstream tasks (Tasks 2–4) intentionally retained the `992` distinct original Order IDs for order-level AOV reporting.
- `README.md` in the original repo references `ApexPlanet_Data_Cleaning.ipynb`, while the actual notebook file is named `apex_1_tsk.ipynb`.

## 12. Deliverables
- `apex_1_tsk.ipynb` — Cleaning & validation notebook
- `cleaned_sales_dataset.csv` & `cleaned_sales_dataset.xlsx` — Cleaned datasets
- `data_quality_report.csv` — Structured audit log

## 13. How to Access or Reproduce the Project
1. Clone the original repository: `git clone https://github.com/Chida-46/apex_task_1.git`
2. Install dependencies: `pip install pandas numpy openpyxl jupyter`
3. Open and run `apex_1_tsk.ipynb` top-to-bottom.

## 14. Original Repository Link
[https://github.com/Chida-46/apex_task_1](https://github.com/Chida-46/apex_task_1)
