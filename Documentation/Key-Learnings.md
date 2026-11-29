# Key Learnings & Analytical Growth

**Intern:** Chidananda M  
**Organization:** ApexPlanet Software Pvt Ltd

---

## 1. Technical Challenges & Solutions Implemented

1. **Colliding Customer IDs in Relational Joins (Task 2 & Task 3):**
   - *Challenge:* Running `SELECT DISTINCT` on customer attributes in MySQL produced multiple rows per `Customer_ID` because 47 IDs mapped to different names, ages, and cities. Joining `sales` to that table would have inflated total revenue.
   - *Solution:* Audited collisions using `HAVING COUNT(DISTINCT Customer_Name) > 1`, aggregated `customers` strictly by `Customer_ID` (`GROUP BY Customer_ID`), and verified `Original_Revenue == Joined_Revenue` (`139,399,439.65 MU`).

2. **Repeated Order IDs & Granularity (Task 1 vs. Tasks 2–4):**
   - *Challenge:* `ORD100050` appeared 9 times in the raw dataset. Task 1 disambiguated rows with `_FIX01`–`_FIX08` suffixes (`1,000` unique IDs), while Tasks 2–4 kept `992` distinct original IDs.
   - *Solution:* Preserved `Original_Order_ID` for full traceability and explicitly documented both `AOV per Order` (`140,523.63 MU`) and `AOV per Transaction Row` (`139,399.44 MU`) in Task 4.

3. **Right-Skewed Revenue Distributions (Task 4):**
   - *Challenge:* `Total_Sales` exhibited positive skewness (`+0.988`, Shapiro-Wilk $W = 0.9064, p < 0.001$).
   - *Solution:* Verified variance homogeneity with Levene's test ($p = 0.4182$) and systematically paired every parametric test (ANOVA, Welch's t-test) with its non-parametric counterpart (Kruskal-Wallis, Mann-Whitney U).

---

## 2. Important Analytical Discoveries

- **The Volume vs. Value Fallacy:** Descriptive charts made Electronics (`50.78M MU`), Patna (`19.29M MU`), and the `36–45` cohort (`31.53M MU`) look like higher-spending segments. Hypothesis testing proved average transaction spend is statistically identical across categories ($p = 0.5803$), ages ($p = 0.9833$), genders ($p = 0.4950$), and cities ($p = 0.5048$). Revenue leads are 100% driven by transaction count.
- **Binning Syntax Matters:** A `1`-year boundary difference between SQL (`BETWEEN 35 AND 44`) and Pandas `(35, 45]` shifted the apparent top age group between Tasks 2 and 3—reinforcing the need for standardized metric definitions across teams.
- **Unclosed Reporting Periods Can Mislead:** January 2026 appeared to show a 93% revenue crash until inspection revealed only `5` transactions recorded on `2026-01-01`.

---

## 3. Professional Development

- Transitioned from **descriptive reporting** ("what happened") to **inferential validation** ("is the difference real or noise?").
- Learned to document **limitations and assumptions** transparently (e.g., maintaining Monetary Units `MU` instead of assuming `INR` without ERP proof, and stating Chi-Square Goodness-of-Fit guardrails).
- Developed end-to-end **stakeholder communication** skills across SQL, Excel, Power BI, Jupyter, Word, PDF, and executive PowerPoint presentations.
