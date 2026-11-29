# Chidananda M — Data Analyst Internship Portfolio

[![Organization](https://img.shields.io/badge/Internship-ApexPlanet%20Software%20Pvt%20Ltd-0F172A?style=flat-square)](https://github.com/Chida-46)
[![Role](https://img.shields.io/badge/Role-Data%20Analyst%20Intern-0284C7?style=flat-square)](https://www.linkedin.com/in/chidananda-m-8a2791341/)
[![Python](https://img.shields.io/badge/Python-3.x%20%7C%20Pandas%20%7C%20SciPy-1E293B?style=flat-square&logo=python&logoColor=white)](Documentation/Technical-Skills.md)
[![SQL](https://img.shields.io/badge/SQL-MySQL-1E293B?style=flat-square&logo=mysql&logoColor=white)](Documentation/Technical-Skills.md)
[![BI](https://img.shields.io/badge/BI-Power%20BI%20%7C%20DAX%20%7C%20Excel-1E293B?style=flat-square)](Documentation/Technical-Skills.md)

---

## Navigation

[About Me](#about-me) | [Internship Overview](#internship-overview) | [Internship Journey](#complete-internship-journey) | [Featured Projects](#four-featured-projects) | [Key Findings](#key-analytical-findings) | [Visualization Gallery](#dashboard-and-visualization-gallery) | [Skills & Learnings](#technical-skills) | [Reports & Presentation](#final-presentation) | [Contact](#contact-information)

---

## 1. Professional Introduction

Welcome to the consolidated **Data Analyst Internship Portfolio** of **Chidananda M**, completed at **ApexPlanet Software Pvt Ltd**.

This master repository integrates four progressive, end-to-end analytics projects spanning **data cleaning and validation**, **exploratory data analysis (EDA) and SQL business intelligence**, **customer segmentation and Power BI dashboarding**, and **inferential statistical hypothesis testing and executive storytelling**. Every metric, visualization, and recommendation in this portfolio is backed by verifiable code, reproducible notebooks, and a formal cross-project data-quality audit.

---

## 2. About Me

I am **Chidananda M**, an aspiring **Data Analyst** focused on transforming raw operational datasets into clear, statistically validated business decisions. During my internship at **ApexPlanet Software Pvt Ltd**, I built end-to-end analytical workflows across Python, SQL, Microsoft Excel, and Power BI—moving beyond descriptive dashboards to test underlying assumptions with formal hypothesis testing and enterprise data-governance audits.

- **Portfolio Owner:** Chidananda M
- **Internship Role:** Data Analyst Intern
- **Organization:** ApexPlanet Software Pvt Ltd
- **GitHub:** [github.com/Chida-46](https://github.com/Chida-46)
- **LinkedIn:** [linkedin.com/in/chidananda-m-8a2791341](https://www.linkedin.com/in/chidananda-m-8a2791341/)

---

## 3. Internship Overview

The ApexPlanet Data Analyst Internship was structured as a four-stage analytical lifecycle applied to a retail sales dataset covering **1,000 transaction records** (**992 distinct original Order IDs**) across **8 Indian commercial hubs** from **January 1, 2025 to January 1, 2026**, totaling **139,399,439.65 Monetary Units (MU)** and **5,435 units sold**.

> **Audit Note on Currency:** Because the raw Excel source contains no currency symbols or ISO currency codes, all financial figures are reported in **Monetary Units (MU)** to preserve strict audit integrity.

---

## 4. Internship Organization

- **Organization:** ApexPlanet Software Pvt Ltd
- **Track:** Data Analytics Internship
- **Core Focus:** Building production-grade analytical pipelines from raw data ingestion and relational SQL modeling to interactive BI reporting and inferential statistical validation.

---

## 5. Internship Objectives

1. **Data Engineering & Hygiene:** Profile, clean, validate, and engineer analytical features from raw retail transaction records while preserving full auditability.
2. **Exploratory & Relational BI:** Query normalized MySQL tables and build Excel dashboards to uncover revenue, product, category, geographic, and demographic patterns.
3. **Interactive Visualization & Segmentation:** Design DAX-driven KPIs and customer age-group segmentation in Power BI Desktop.
4. **Statistical Validation & Storytelling:** Test whether observed revenue leads reflect true purchasing-power differences or transaction-volume skew, and reconcile cross-task data discrepancies.

---

## 6. Complete Internship Journey

```text
[Task 1: Data Cleaning] ──▶ [Task 2: EDA & SQL BI] ──▶ [Task 3: Power BI & Segmentation] ──▶ [Task 4: Statistical Validation]
  1,000 raw rows              MySQL normalized schema     5 DAX KPIs & age-group deep dive      5 hypothesis tests (alpha=0.05)
  0 missing / 0 calc errors   Excel 4-chart dashboard     47 ID collisions flagged              Cross-task data-quality audit
```

For a full narrative of the internship architecture, see [Documentation/Internship-Overview.md](Documentation/Internship-Overview.md).

---

## 7. Four Featured Projects

| Task | Project Name | Core Focus | Primary Tools | Original Repository |
| :--- | :--- | :--- | :--- | :--- |
| **Task 1** | [Sales Data Cleaning & Preprocessing](Projects/Task-1-Data-Cleaning/README.md) | Missing value imputation, Order ID audit, sales validation, feature engineering | Python, Pandas, NumPy, openpyxl, Jupyter | [Chida-46/apex_task_1](https://github.com/Chida-46/apex_task_1) |
| **Task 2** | [EDA & Business Intelligence](Projects/Task-2-EDA-Business-Intelligence/README.md) | Exploratory analysis, normalized MySQL queries, Excel BI dashboard | Python, Pandas, MySQL, SQL, Excel | [Chida-46/apex_task_2](https://github.com/Chida-46/apex_task_2) |
| **Task 3** | [Customer Segmentation & Power BI Dashboard](Projects/Task-3-Customer-Segmentation/README.md) | 5 DAX KPIs, age-group segmentation, interactive Power BI reporting | Power BI, DAX, Excel, Data Modeling | [Chida-46/apex_task_3](https://github.com/Chida-46/apex_task_3) |
| **Task 4** | [Data Storytelling & Statistical Validation](Projects/Task-4-Statistical-Validation/README.md) | 5 formal hypothesis tests, CIs, effect sizes, cross-task audit | Python, SciPy, Statsmodels, Matplotlib, Seaborn | [Chida-46/apex_task_4](https://github.com/Chida-46/apex_task_4) |

---

## 8. Project Descriptions

### Task 1 — Sales Data Cleaning & Preprocessing
- **Objective:** Inspect, clean, and validate a 1,000-row × 12-column retail sales dataset for downstream BI.
- **Problem Statement:** Raw data contained 20 missing `Age` values, 13 missing `City` values, text-formatted dates, and 8 repeated `Order_ID` occurrences.
- **Methodology:** Imputed missing ages with the median, replaced missing cities with `Unknown`, parsed `Order_Date` to datetime, disambiguated repeated Order IDs while preserving `Original_Order_ID`, verified `Total_Sales = Quantity * Unit_Price`, and engineered `Sales_Year`, `Sales_Month`, and `Customer_Age_Group`.
- **Key Findings:** Achieved `0` missing values, `0` exact duplicate rows, and `0` sales calculation mismatches across all 1,000 rows (16 final columns).
- **Deliverables:** `apex_1_tsk.ipynb`, `cleaned_sales_dataset.csv`, `cleaned_sales_dataset.xlsx`, `data_quality_report.csv`.
- **Links:** [Portfolio Page](Projects/Task-1-Data-Cleaning/README.md) | [Original GitHub](https://github.com/Chida-46/apex_task_1)

### Task 2 — Exploratory Data Analysis & Business Intelligence
- **Objective:** Analyze sales trends, product/category leaders, city performance, and demographics using Python, MySQL, and Excel.
- **Problem Statement:** Stakeholders needed structured visibility into revenue drivers and a normalized SQL layer without double-counting joined revenue.
- **Methodology:** Executed EDA in Python, built a normalized `apexplanet_eda` MySQL database (`sales`, `customers`, `products`), resolved multi-name customer collisions in SQL, reconciled `Original_Revenue` vs. `Joined_Revenue`, and created a 6-sheet Excel workbook with a 4-chart `DashBoard` tab.
- **Key Findings:** Electronics led categories (`50.78M MU`), Mobile led units sold (`1,008 units`), Patna led named cities (`19.29M MU`), and `35–44` led SQL age-group revenue.
- **Deliverables:** `ApexPlanet_Task2_EDA.ipynb`, `ApexPlanet_Task2.sql`, `ApexPlanet_Task2_Dashboard.xlsx`, `apexplanet_cleaned_sales.csv`.
- **Links:** [Portfolio Page](Projects/Task-2-EDA-Business-Intelligence/README.md) | [Original GitHub](https://github.com/Chida-46/apex_task_2) | [LinkedIn Post](https://www.linkedin.com/feed/update/urn:li:activity:7516518837358624769/)

### Task 3 — Customer Segmentation & Power BI Dashboard
- **Objective:** Build an interactive Power BI report (`apex.pbix`) tracking 5 core KPIs and customer age-group segmentation.
- **Problem Statement:** Leadership needed self-service filtering across city, category, gender, age group, and date, alongside clear documentation of data-quality caveats.
- **Methodology:** Modeled `apexplanet_cleaned_sales.xlsx` in Power BI Desktop, authored 5 DAX measures (`Total Revenue`, `Total Orders`, `Average Order Value`, `Total Customers`, `Revenue per Customer`), and authored a 12-section deep-dive Word report.
- **Key Findings:** Recorded `139,399,439.65 MU` across `992` distinct orders (`AOV: 140,523.63 MU`) and `947` distinct customers (`Revenue per Customer: 147,201.10 MU`). The `36–45` age group led at `31,533,245.71 MU` (`22.6%`), while `47` Customer IDs overlapped across age groups. *(Note: No live Power BI Service URL is published; `.pbix` opens in Power BI Desktop.)*
- **Deliverables:** `apex.pbix`, `ApexPlanet_Task3_Deep_Dive_Report.docx`, `apexplanet_cleaned_sales.xlsx`.
- **Links:** [Portfolio Page](Projects/Task-3-Customer-Segmentation/README.md) | [Original GitHub](https://github.com/Chida-46/apex_task_3) | [LinkedIn Post](https://www.linkedin.com/posts/chidananda-m-8a2791341_apexplanet-internship-task3-activity-7525933016863440896-9jUk)

### Task 4 — Data Storytelling & Statistical Validation
- **Objective:** Validate descriptive findings using inferential hypothesis testing ($\alpha = 0.05$) and reconcile cross-task discrepancies.
- **Problem Statement:** Descriptive totals risked conflating transaction volume with customer spending power, while earlier tasks showed minor discrepancies in Order IDs, age-group labels, and Jan 2026 trends.
- **Methodology:** Paired parametric and non-parametric tests (One-Way ANOVA, Kruskal-Wallis, Chi-Square Goodness-of-Fit & Independence, Welch's t-test, Mann-Whitney U) with 95% confidence intervals and effect sizes ($\eta^2$, Cohen's $w$, Cohen's $d$, Cramer's $V$).
- **Key Findings:** Proved the **"Volume vs. Value Fallacy"**—average transaction spend is statistically identical across categories ($p = 0.5803$), age groups ($p = 0.9833$), genders ($p = 0.4950$), and cities ($p = 0.5048$). Electronics' 36.43% revenue share is driven purely by its 35.40% transaction-row share (354 rows).
- **Deliverables:** `Task4_Statistical_Analysis.ipynb`, `Task4_Hypothesis_Testing_Summary.xlsx`, `Task4_Statistical_Summary.pdf`, `Task4_Final_Presentation.pptx`, 12 high-res PNG charts.
- **Links:** [Portfolio Page](Projects/Task-4-Statistical-Validation/README.md) | [Original GitHub](https://github.com/Chida-46/apex_task_4) | [LinkedIn Post](https://lnkd.in/p/dbZfft-v)

---

## 9. Technologies and Tools

- **Programming & Analytics:** Python, Pandas, NumPy, SciPy, Statsmodels, Jupyter Notebook
- **Databases & Querying:** SQL, MySQL (relational schema normalization & aggregation)
- **Business Intelligence & Spreadsheets:** Power BI Desktop, DAX, Microsoft Excel, openpyxl
- **Data Visualization & Reporting:** Matplotlib, Seaborn, ReportLab, python-docx, python-pptx
- **Version Control & Web:** Git, GitHub, HTML5, CSS3, JavaScript

---

## 10. Key Analytical Findings

| Metric / Finding | Verified Result | Analytical Interpretation |
| :--- | :--- | :--- |
| **Total Recorded Revenue** | **139,399,439.65 MU** | Across 1,000 transaction records (`5,435` units sold) from Jan 1, 2025 to Jan 1, 2026 |
| **Distinct Orders vs. Rows** | **992 Distinct Orders / 1,000 Rows** | 8 repeated original Order IDs (`ORD100050`); AOV is `140,523.63 MU` (orders) vs `139,399.44 MU` (rows) |
| **Category Leader** | **Electronics: 50,778,581.70 MU (36.43%)** | Driven by volume (`354` rows / `35.40%`), not higher basket spend (ANOVA $p = 0.5803$) |
| **Product Leaders** | **Laptop (25.44M MU) & Mobile (1,008 units)** | Laptop leads revenue; Mobile leads physical unit volume |
| **Geographic Leader** | **Patna: 19,285,966.89 MU (135 rows)** | Per-transaction spend is uniform across all 8 cities (ANOVA $p = 0.5048$) |
| **Demographic Parity** | **Age ($p = 0.9833$), Gender ($p = 0.4950$)** | Average spend is invariant across age cohorts and genders; `36–45` leads only by row count (`223`) |
| **Incomplete Final Period** | **Jan 2026: 5 rows / 809,389.99 MU (0.58%)** | Dataset ends on `2026-01-01`; must be excluded from full-month MoM comparisons |

---

## 11. Dashboard and Visualization Gallery

All visualizations below are sourced directly from the verified Task 4 analytical pipeline (`Media/Project-Visualizations/`):

| Sales Distribution & Monthly Trend | Category Revenue vs. Volume |
| :---: | :---: |
| ![Monthly Sales Trend](Media/Project-Visualizations/02_monthly_sales_trend.png) | ![Category Revenue and Volume](Media/Project-Visualizations/03_category_revenue_and_volume.png) |

| City Performance & Age-Group AOV | Hypothesis Test 1: Category 95% CIs |
| :---: | :---: |
| ![Customer Age Group Revenue and AOV](Media/Project-Visualizations/06_customer_age_group_revenue_and_aov.png) | ![Hypothesis 1 Category Sales CI](Media/Project-Visualizations/09_hypothesis1_category_sales_ci.png) |

> **Note on Excel & Power BI Dashboards:** Task 2's native 4-chart Excel dashboard is available in `ApexPlanet_Task2_Dashboard.xlsx` (original repo), and Task 3's interactive Power BI dashboard is in `apex.pbix` (requires Power BI Desktop to open; no live Power BI Service URL is published).

---

## 12. Technical Skills

A full breakdown of verified technical and analytical competencies is documented in [Documentation/Technical-Skills.md](Documentation/Technical-Skills.md).

---

## 13. Key Learnings

Technical challenges, data-quality discoveries (including the 47 Customer ID collisions and age-group boundary artifact), and analytical growth are documented in [Documentation/Key-Learnings.md](Documentation/Key-Learnings.md).

---

## 14. Final Presentation

- **Integrated Executive Deck:** [Presentation/Final-Internship-Presentation.pptx](Presentation/Final-Internship-Presentation.pptx) — 18-slide corporate presentation synthesizing Tasks 1–4, statistical validation, and the cross-project data-quality audit.

---

## 15. Reports and Documentation

- **Final Internship Report (PDF):** [Reports/Internship-Final-Report.pdf](Reports/Internship-Final-Report.pdf)
- **Final Internship Report (Editable DOCX):** [Reports/Internship-Final-Report.docx](Reports/Internship-Final-Report.docx)
- **Internship Overview:** [Documentation/Internship-Overview.md](Documentation/Internship-Overview.md)
- **Cross-Project Data Quality Audit:** [Documentation/Data-Quality-Audit.md](Documentation/Data-Quality-Audit.md)
- **Source Audit:** [Documentation/Source-Audit.md](Documentation/Source-Audit.md)
- **Final QA Report:** [Documentation/FINAL-QA-REPORT.md](Documentation/FINAL-QA-REPORT.md)
- **Portfolio Website:** [index.html](index.html)

---

## 16. LinkedIn Project Posts

- **Task 1 (Profile):** [Chidananda M — LinkedIn Profile](https://www.linkedin.com/in/chidananda-m-8a2791341/)
- **Task 2 (EDA & BI):** [LinkedIn Post — Task 2](https://www.linkedin.com/feed/update/urn:li:activity:7516518837358624769/)
- **Task 3 (Customer Segmentation & Power BI):** [LinkedIn Post — Task 3](https://www.linkedin.com/posts/chidananda-m-8a2791341_apexplanet-internship-task3-activity-7525933016863440896-9jUk)
- **Task 4 (Data Storytelling & Statistical Validation):** [LinkedIn Post — Task 4](https://lnkd.in/p/dbZfft-v)
- **Capstone Announcement Draft:** [LinkedIn/LinkedIn-Announcement.md](LinkedIn/LinkedIn-Announcement.md)

---

## 17. Contact Information

- **Name:** Chidananda M
- **GitHub:** [https://github.com/Chida-46](https://github.com/Chida-46)
- **LinkedIn:** [https://www.linkedin.com/in/chidananda-m-8a2791341/](https://www.linkedin.com/in/chidananda-m-8a2791341/)
