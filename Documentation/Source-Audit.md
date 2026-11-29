# Source Audit — ApexPlanet Data Analyst Internship Portfolio

**Portfolio Owner:** Chidananda M  
**Organization:** ApexPlanet Software Pvt Ltd  
**Role:** Data Analyst Intern  
**Audit Scope:** All four original internship repositories (`apex_task_1` through `apex_task_4`) and supporting LinkedIn references.

---

## 1. Executive Audit Summary

All four public GitHub repositories under `https://github.com/Chida-46` were cloned and inspected at the file level (code, notebooks, SQL scripts, Excel workbooks, Word documents, PowerPoint slides, and PNG visualizations).

- **Workspace Status:** The local workspace (`apex_task_5`) was initially empty. The master portfolio repository `Chidananda-M-DataAnalyst-Internship-Portfolio` was scaffolded locally without modifying any of the four original repositories.
- **LinkedIn References:** LinkedIn post URLs require authenticated session access; per safety and access-control guidelines, authentication walls were not bypassed and the four public GitHub repositories served as the primary source of truth.
- **Data Integrity:** All numerical findings, KPIs, and statistical test results were cross-checked directly against `apexplanet_cleaned_sales.xlsx` (`1,000` rows) and `Task4_Hypothesis_Testing_Summary.xlsx`.

---

## 2. Repository Inventory & Available Deliverables

### Task 1 — Data Cleaning and Preprocessing
- **Repository:** [https://github.com/Chida-46/apex_task_1](https://github.com/Chida-46/apex_task_1)
- **Files Inspected:**
  - `ApexPlanet_DataAnalytics_Dataset.xlsx` (76,009 bytes) — Raw dataset (`1,000` rows × `12` columns)
  - `apex_1_tsk.ipynb` (63,654 bytes) — Jupyter Notebook (21 cells)
  - `cleaned_sales_dataset.csv` (126,478 bytes) — Cleaned dataset (`1,000` rows × `16` columns)
  - `cleaned_sales_dataset.xlsx` (93,729 bytes) — Cleaned dataset in Excel
  - `data_quality_report.csv` (520 bytes) — 6-row summary of data quality actions
  - `README.md` (2,574 bytes)
- **Verified Technologies:** Python, Pandas, NumPy, Jupyter Notebook (VS Code), openpyxl, Git, GitHub.
- **Documentation Gaps:**
  - `README.md` references `ApexPlanet_Data_Cleaning.ipynb`, whereas the actual file in the repository is `apex_1_tsk.ipynb`.
  - No standalone visual screenshots or PDF summary report.

### Task 2 — Exploratory Data Analysis & Business Intelligence
- **Repository:** [https://github.com/Chida-46/apex_task_2](https://github.com/Chida-46/apex_task_2)
- **Files Inspected:**
  - `ApexPlanet_Task2_EDA.ipynb` (339,235 bytes) — Jupyter Notebook (19 cells)
  - `ApexPlanet_Task2.sql` (5,815 bytes) — 271-line MySQL script (`apexplanet_eda` database, normalized `customers` and `products` tables, revenue reconciliation)
  - `ApexPlanet_Task2_Dashboard.xlsx` (223,584 bytes) — 6 sheets (`Category_Sales`, `Monthly revenue`, `Top products`, `City revenue`, `Raw_Data`, `DashBoard` with 4 native Excel charts)
  - `apexplanet_cleaned_sales.csv` (132,276 bytes) — `1,000` rows × `17` columns (includes `Calculated_Sales` and `Sales_Difference`)
  - `README.md` (1,080 bytes)
- **Verified Technologies:** Python, Pandas, Jupyter Notebook, MySQL, SQL, Microsoft Excel, GitHub.
- **Documentation Gaps:**
  - `README.md` is minimal (27 lines) and lacks exact revenue figures, methodology details, SQL schema documentation, and dashboard screenshots.

### Task 3 — Customer Segmentation & Power BI Dashboard
- **Repository:** [https://github.com/Chida-46/apex_task_3](https://github.com/Chida-46/apex_task_3)
- **Files Inspected:**
  - `apex.pbix` (162,063 bytes) — Power BI Desktop workbook
  - `apexplanet_cleaned_sales.xlsx` (96,023 bytes) — `1,000` rows × `17` columns
  - `ApexPlanet_DataAnalytics_Dataset (2).xlsx` (76,009 bytes) — Raw dataset copy
  - `ApexPlanet_Task3_Deep_Dive_Report.docx` (199,106 bytes) — 12-section deep-dive report (69 paragraphs, 3 tables)
  - `README.md` (7,680 bytes)
- **Verified Technologies:** Power BI, DAX, Microsoft Excel, Data Modeling, Sales Analytics, Data Visualization.
- **Missing Resources & Gaps:**
  - `README.md` contains unreplaced template placeholders (`[insert verified row count]`, `[insert start date – end date]`, `[confirm currency from the data source]`, `[Add your published Power BI report URL here]`, `[Add your LinkedIn video URL here]`).
  - `ApexPlanet_Task3_Deep_Dive_Report.pdf` is referenced in `README.md` but is not present in the repository.
  - `Screenshots/` folder (`Dashboard_Overview.png`, `Customer_Segmentation.png`) is referenced in `README.md` but not present; `.pbix` files cannot be rendered headlessly without Power BI Desktop.
  - No verified live Power BI Service URL exists; therefore, no live dashboard link is claimed.

### Task 4 — Data Storytelling & Statistical Validation
- **Repository:** [https://github.com/Chida-46/apex_task_4](https://github.com/Chida-46/apex_task_4)
- **Files Inspected:**
  - `Task4_Statistical_Analysis.ipynb` (504,709 bytes) — Executed notebook with clean relative paths
  - `Task4_Hypothesis_Testing_Summary.xlsx` (14,826 bytes) — 3 sheets (`Hypothesis_Testing_Summary`, `Descriptive_Statistics`, `Data_Quality_Reconciliation`)
  - `Task4_Statistical_Summary.pdf` (1,085,486 bytes) — Executive PDF report
  - `Task4_Final_Presentation.pptx` (1,578,167 bytes) — 15-slide corporate presentation
  - `Task4_Visualizations/` — 21 PNG files (12 unique 300 DPI charts `01_`–`12_` plus 9 named aliases)
  - `data/apexplanet_cleaned_sales.xlsx` & `data/ApexPlanet_DataAnalytics_Dataset.xlsx`
  - `requirements.txt` (240 bytes) & `README.md` (18,526 bytes)
- **Verified Technologies:** Python, Pandas, NumPy, SciPy, Statsmodels, Matplotlib, Seaborn, Jupyter Notebook, Excel, PowerPoint, ReportLab.
- **Documentation Gaps:**
  - Minimal gaps; Task 4 is comprehensive and includes the cross-task data-quality audit. However, it focuses on Task 4 rather than serving as a unified career portfolio covering Tasks 1–4 equally for recruiters.

---

## 3. Verified Cross-Project Data-Quality Issues (Preserved)

1. **Transaction Records vs. Order IDs:** `1,000` transaction rows vs. `992` distinct original Order IDs (`ORD100050` repeats 9 times across different dates/customers/products; Task 1 appended `_FIX01`–`_FIX08` while Tasks 2–4 retained `992` distinct original IDs).
2. **Monetary Units (MU):** Raw Excel formatting contains no currency symbol or ISO code. Indian commercial hubs suggest INR, but values are strictly reported in **Monetary Units (MU)** to preserve audit integrity.
3. **Age-Group Boundary Discrepancy:** Task 2 SQL used closed intervals (`BETWEEN 35 AND 44` → `35–44` leading at `32.80M MU`), whereas Task 3 & Pandas used half-open intervals (`(35, 45]` → `36–45` leading at `31.53M MU`).
4. **Customer ID Collisions:** `47` Customer IDs appear across multiple conflicting names, ages, cities, and age groups (e.g., `CUST1463`). Segment-level customer counts overlap and cannot be summed.
5. **Incomplete January 2026 Period:** Data ends on `2026-01-01` with only `5` orders totaling `809,389.99 MU` (`0.58%` of revenue), explaining the apparent Jan 2026 drop.
6. **Unknown City Records:** `13` records have `City = 'Unknown'` (`1,540,617.54 MU`).

---

## 4. Integration Recommendations Implemented

1. Standardize all four project READMEs inside `Projects/` using verified data and linking back to the original repositories.
2. Fill Task 3's missing metadata (`1,000` records, `2025-01-01` to `2026-01-01`, `MU` currency note) and clearly state that `.pbix` requires Power BI Desktop (no fabricated live URL).
3. Consolidate all 12 verified 300 DPI visualizations into `Media/Project-Visualizations/` without duplicating large raw datasets.
4. Build a unified `Reports/Internship-Final-Report.pdf` (+ `.docx`), an integrated 18-slide `Presentation/Final-Internship-Presentation.pptx`, and a responsive GitHub Pages portfolio website.
