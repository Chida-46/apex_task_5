# Task 4 — Data Storytelling & Statistical Validation

**Internship:** ApexPlanet Software Pvt Ltd — Data Analyst Internship  
**Author:** Chidananda M  
**Original Repository:** [https://github.com/Chida-46/apex_task_4](https://github.com/Chida-46/apex_task_4)  
**LinkedIn Post:** [View Task 4 Presentation Post](https://lnkd.in/p/dbZfft-v)

---

## 1. Project Overview
Task 4 elevates the internship from descriptive reporting to **inferential statistical validation** and **executive data storytelling**. It tests five formal business hypotheses ($\alpha = 0.05$) and conducts a cross-task data-quality audit reconciling all findings from Tasks 1–3.

## 2. Business Problem
Descriptive aggregates in Tasks 2 and 3 showed Electronics, Patna, and the 36–45 age cohort leading total revenue. Without inferential testing, leadership risked conflating **transaction volume** with **customer purchasing power (basket value)** and misinterpreting cross-task discrepancies.

## 3. Objectives
- Test five business hypotheses using paired parametric and non-parametric methods ($\alpha = 0.05$).
- Compute exact test statistics, p-values, 95% confidence intervals, and effect sizes ($\eta^2$, Cohen's $w$, Cohen's $d$, Cramer's $V$).
- Reconcile cross-task discrepancies (Order IDs, age-group boundaries, Customer ID collisions, incomplete Jan 2026, currency notation).
- Deliver an executive Jupyter Notebook, multi-tab Excel model, 15-slide PowerPoint deck, executive PDF report, and 12 high-resolution (300 DPI) visualizations.

## 4. Dataset Description
- **Primary File:** `data/apexplanet_cleaned_sales.xlsx` (`1,000` transaction records, `992` distinct original Order IDs, `947` distinct Customer IDs).
- **Period:** `2025-01-01` to `2026-01-01` | **Total Revenue:** `139,399,439.65 MU` | **Units Sold:** `5,435`.

## 5. Tools and Technologies
- Python 3, Pandas, NumPy
- SciPy (`scipy.stats`), Statsmodels
- Matplotlib & Seaborn (300 DPI visualizations)
- Jupyter Notebook, Microsoft Excel (`openpyxl`), PowerPoint (`python-pptx`), PDF (`reportlab`)

## 6. Methodology
1. **Distribution & Assumption Checks:** Shapiro-Wilk confirmed right-skewness in `Total_Sales` ($W = 0.9064, p < 0.001$; Skewness $= +0.988$), while Levene's test confirmed equal variances ($p = 0.4182$). Consequently, every parametric test was paired with its non-parametric equivalent.
2. **Five Hypothesis Tests ($\alpha = 0.05$):**
   - **H1 (Category Spend Parity):** One-Way ANOVA & Kruskal-Wallis
   - **H2 (Category Frequency Skew):** Chi-Square Goodness-of-Fit ($E_i = 200$)
   - **H3 (Age-Group Spend Parity):** One-Way ANOVA & Kruskal-Wallis
   - **H4A/H4B (Gender Spend & Category Choice):** Welch's t-test, Mann-Whitney U, & Chi-Square Independence
   - **H5 (Regional Sales Parity):** One-Way ANOVA & Kruskal-Wallis
3. **Cross-Task Audit:** Audited raw vs. cleaned records across Tasks 1–3.

## 7. Data Preparation
All notebook paths were standardized to relative paths (`data/apexplanet_cleaned_sales.xlsx`) with zero local machine path leakage.

## 8. Analysis and Implementation
- `Task4_Statistical_Analysis.ipynb`: Full executed statistical pipeline.
- `Task4_Hypothesis_Testing_Summary.xlsx`: 3-tab workbook (`Hypothesis_Testing_Summary`, `Descriptive_Statistics`, `Data_Quality_Reconciliation`).
- `Task4_Statistical_Summary.pdf` & `Task4_Final_Presentation.pptx`: Executive deliverables.

## 9. Key Findings
| Hypothesis | Test Statistic | P-Value | Effect Size | Decision |
| :--- | :---: | :---: | :---: | :--- |
| **H1: Category Spend Parity** | $F = 0.7171$ / $H = 2.0066$ | $0.5803$ (KW: $0.7345$) | $\eta^2 = 0.00288$ | Fail to Reject $H_0$ |
| **H2: Category Frequency** | $\chi^2 = 150.1300$ (df=4) | $1.91 \times 10^{-31}$ | Cohen's $w = 0.3875$ | **Reject $H_0$** |
| **H3: Age-Group Spend** | $F = 0.0974$ / $H = 1.4435$ | $0.9833$ (KW: $0.8366$) | $\eta^2 = 0.00039$ | Fail to Reject $H_0$ |
| **H4A: Gender Spend** | $t = 0.6826$ / $U = 127,014$ | $0.4950$ (MWU: $0.6496$) | Cohen's $d = 0.0431$ | Fail to Reject $H_0$ |
| **H4B: Gender × Category** | $\chi^2 = 9.0936$ (df=4) | $0.0588$ | Cramer's $V = 0.0954$ | Fail to Reject $H_0$ |
| **H5: City Spend Parity** | $F = 0.9010$ / $H = 5.9301$ | $0.5048$ (KW: $0.5479$) | $\eta^2 = 0.00640$ | Fail to Reject $H_0$ |

- **The Volume vs. Value Fallacy:** Electronics generates `36.43%` of revenue (`50.78M MU`) solely because it accounts for `35.40%` of transaction rows (`354` rows), not because customers spend more per order.
- **Guardrail on H2:** Rejecting equal category frequency ($\chi^2 = 150.13, p < 0.001$) proves row counts differ from 200/category, **not** organic consumer preference (catalog mix/stocking may drive volume).

## 10. Business Recommendations
- **Cross-Category Merchandising:** Bundle non-electronic items (Chair, Book) into Mobile/Laptop checkout flows to lift AOV above `140k MU`.
- **Behavioral RFM Segmentation:** Replace age-tiered pricing/targeting with RFM segmentation.
- **Inventory & Governance:** Prioritize Mobile/Laptop safety stock in Patna, Kolkata, and Bengaluru; enforce composite CRM keys to eliminate the `47` Customer ID collisions.

## 11. Challenges and Limitations
- `47` Customer ID collisions and `8` repeated Order IDs limit customer-level longitudinal tracking without upstream ERP/CRM fixes.
- Currency is maintained as **Monetary Units (MU)** due to absence of ISO codes in the raw Excel source.

## 12. Deliverables
- `Task4_Statistical_Analysis.ipynb`
- `Task4_Hypothesis_Testing_Summary.xlsx`
- `Task4_Statistical_Summary.pdf`
- `Task4_Final_Presentation.pptx`
- `Task4_Visualizations/` (12 high-resolution PNG charts)

## 13. How to Access or Reproduce the Project
1. Clone: `git clone https://github.com/Chida-46/apex_task_4.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run `Task4_Statistical_Analysis.ipynb`.

## 14. Original Repository Link
[https://github.com/Chida-46/apex_task_4](https://github.com/Chida-46/apex_task_4)
