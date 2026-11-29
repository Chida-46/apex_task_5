# Internship Overview — ApexPlanet Software Pvt Ltd

**Intern:** Chidananda M  
**Role:** Data Analyst Intern  
**Organization:** ApexPlanet Software Pvt Ltd  
**Master Portfolio:** `Chidananda-M-DataAnalyst-Internship-Portfolio`

---

## 1. Program Structure

The ApexPlanet Data Analytics Internship was designed as a progressive, four-task analytical capstone simulating an end-to-end enterprise analytics lifecycle:

1. **Task 1 — Data Cleaning & Preprocessing (`apex_task_1`):** Transforming raw, imperfect Excel transaction records into a validated analytical dataset.
2. **Task 2 — Exploratory Data Analysis & Business Intelligence (`apex_task_2`):** Conducting Python EDA, normalizing relational tables in MySQL, and building an Excel BI dashboard.
3. **Task 3 — Customer Segmentation & Power BI Dashboard (`apex_task_3`):** Authoring DAX KPIs, performing customer age-group segmentation, and building an interactive Power BI Desktop report.
4. **Task 4 — Data Storytelling & Statistical Validation (`apex_task_4`):** Testing business hypotheses ($\alpha = 0.05$), reconciling cross-task data discrepancies, and delivering executive-ready reporting.

---

## 2. Unified Analytical Dataset

Across all four tasks, the analytical foundation is a retail transaction ledger covering:
- **Records:** `1,000` transaction rows (`992` distinct original Order IDs; `947` distinct Customer IDs)
- **Date Range:** `2025-01-01` to `2026-01-01`
- **Total Revenue:** `139,399,439.65 Monetary Units (MU)`
- **Total Units Sold:** `5,435 units`
- **Geographic Footprint:** `8` Indian commercial hubs (`Patna`, `Kolkata`, `Bengaluru`, `Mumbai`, `Hyderabad`, `Delhi`, `Pune`, `Gaya`) plus `13` `'Unknown'` city records
- **Product Portfolio:** `5` categories (`Electronics`, `Education`, `Grocery`, `Furniture`, `Fashion`) and `6` products (`Laptop`, `Mobile`, `Book`, `Rice`, `Chair`, `Shoes`)

---

## 3. End-to-End Progression

| Stage | Primary Question Answered | Key Output |
| :--- | :--- | :--- |
| **Task 1** | *Is the raw data clean, complete, and arithmetically consistent?* | Cleaned CSV/XLSX (`0` nulls, `0` calc errors) + `data_quality_report.csv` |
| **Task 2** | *What are the revenue trends, top products/cities, and SQL metrics?* | `ApexPlanet_Task2.sql` (`apexplanet_eda` DB) + 4-chart Excel dashboard |
| **Task 3** | *Which customer age segments and KPIs drive performance?* | `apex.pbix` (5 DAX KPIs) + 12-section Deep-Dive Word report |
| **Task 4** | *Are observed differences statistically significant or volume-driven?* | 5 hypothesis tests, 95% CIs, effect sizes, & cross-task data-quality audit |
