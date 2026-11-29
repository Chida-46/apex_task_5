# Technical Skills — Verified Internship Competencies

Every skill listed below is directly evidenced by code, queries, models, reports, or visualizations in Chidananda M's four ApexPlanet internship repositories.

---

## 1. Data Analytics
- **Data Exploration:** Profiling dataset dimensions, schemas, data types, unique counts, and descriptive statistics (`apex_1_tsk.ipynb`, `ApexPlanet_Task2_EDA.ipynb`).
- **Data Cleaning:** Median imputation for numerical nulls (`Age`), categorical fallback tagging (`City = 'Unknown'`), datetime standardization, and Order ID disambiguation (`apex_task_1`).
- **Data Validation:** Arithmetic integrity checks (`Total_Sales == Quantity * Unit_Price`), SQL join revenue reconciliation (`Original_Revenue == Joined_Revenue`), and cross-task data-quality auditing (`apex_task_4`).
- **Exploratory Analysis:** Multi-dimensional revenue, unit volume, product, category, city, gender, age-group, and monthly trend analysis.

## 2. Programming
- **Python:** Scripting reproducible data cleaning, EDA, statistical testing, and automated chart/report generation workflows.
- **Pandas:** DataFrame filtering, `groupby` aggregations, `pd.cut` binning, missing-value handling, and Excel/CSV I/O.
- **NumPy:** Numerical operations, skewness/variance calculations, and confidence-interval computations.

## 3. Databases
- **SQL & MySQL:** Database creation (`apexplanet_eda`), normalized table design (`sales`, `customers`, `products`), `CASE` segmentation, `DATE_FORMAT` monthly aggregation, `HAVING` collision detection, and `JOIN` revenue verification (`ApexPlanet_Task2.sql`).

## 4. Visualization & Business Intelligence
- **Microsoft Excel:** Multi-sheet BI workbooks, summary tables, `openpyxl` integration, and native 4-chart dashboards (`ApexPlanet_Task2_Dashboard.xlsx`, `Task4_Hypothesis_Testing_Summary.xlsx`).
- **Power BI:** Power Query (`Transform Data`), type enforcement, Date table modeling with numeric Year-Month sort keys, and interactive slicer design (`apex.pbix`).
- **DAX:** Authoring KPI measures (`SUM`, `DISTINCTCOUNT`, `DIVIDE`) for Total Revenue, Total Orders, Average Order Value, Total Customers, and Revenue per Customer.
- **Matplotlib & Seaborn:** Producing publication-grade 300 DPI analytical charts, confidence-interval plots, heatmaps, and distribution visuals (`Task4_Visualizations/`).

## 5. Statistical Analysis
- **Hypothesis Testing:** One-Way ANOVA, Kruskal-Wallis H-test, Chi-Square Goodness-of-Fit, Chi-Square Test of Independence, Welch's t-test, Mann-Whitney U, Shapiro-Wilk normality test, and Levene's variance test ($\alpha = 0.05$).
- **Statistical Significance & Guardrails:** Distinguishing statistical significance from practical significance and avoiding causal over-interpretation of Goodness-of-Fit tests.
- **Confidence Intervals:** 95% confidence intervals for category, demographic, and regional mean spend.
- **Effect Size Interpretation:** Calculating and interpreting $\eta^2$, Cohen's $w$, Cohen's $d$, and Cramer's $V$.

## 6. Professional Skills
- **Analytical Thinking:** Challenging descriptive "optical illusions" (the Volume vs. Value Fallacy) with inferential testing.
- **Problem-Solving:** Resolving SQL join fan-out caused by colliding `Customer_ID`s and reconciling cross-task discrepancies.
- **Business Reporting:** Authoring structured Word (`ApexPlanet_Task3_Deep_Dive_Report.docx`), PDF (`Task4_Statistical_Summary.pdf`), and multi-tab Excel deliverables.
- **Data Storytelling & Documentation:** Translating statistical outputs into executive PowerPoint decks and recruiter-ready GitHub documentation.
