# Cross-Project Data Quality Audit

**Prepared by:** Chidananda M  
**Scope:** Full reconciliation across Tasks 1, 2, 3, and 4 (`1,000` transaction records, `2025-01-01` to `2026-01-01`).

---

## 1. Purpose of the Audit

During the four-stage internship, subtle numerical differences emerged between SQL queries, Excel pivots, Power BI DAX measures, and Python scripts. Rather than forcing numbers to match artificially, Task 4 conducted a formal root-cause audit—preserved here in full.

---

## 2. Six Documented Discrepancies & Resolutions

### 2.1 Transaction Records (1,000) vs. Distinct Order IDs (992)
- **Observation:** Task 1 appended `_FIX01` through `_FIX08` to repeated Order IDs, creating `1,000` unique IDs while preserving `Original_Order_ID`. Tasks 2, 3, and 4 retained the `992` distinct original Order IDs.
- **Root Cause:** `ORD100050` appears `9` times across different dates, customer IDs, and products in the raw Excel file.
- **Impact:**
  - `AOV (per 992 distinct orders)` = `139,399,439.65 / 992` = **`140,523.63 MU`**
  - `AOV (per 1,000 transaction rows)` = `139,399,439.65 / 1,000` = **`139,399.44 MU`**
  - Both metrics are valid at their respective levels of granularity (order-level vs. line-item level).

### 2.2 Electronics Share: Revenue Share (36.43%) vs. Row Share (35.40%)
- **Observation:** Earlier summaries cited both `36.4%` and `35.4%` for Electronics.
- **Resolution:**
  - **Revenue Share:** `50,778,581.70 / 139,399,439.65` = **`36.43%`**
  - **Transaction-Row Share:** `354 / 1,000` = **`35.40%`** (and `353 / 992` = `35.58%` of distinct orders)
  - Because Electronics' average spend (`143,442.32 MU`) is statistically indistinguishable from other categories (`p = 0.5803`), its revenue dominance is driven by transaction volume.

### 2.3 Age-Group Boundary Discrepancy (`35–44` vs. `36–45`)
- **Observation:** Task 2 SQL reported `35–44` as the leading age cohort, whereas Task 3 Power BI and Task 4 Pandas reported `36–45` (`31,533,245.71 MU`, `223` rows).
- **Root Cause:** Boundary syntax difference—Task 2 SQL used closed intervals (`Age BETWEEN 35 AND 44`), whereas Pandas `pd.cut` / Task 3 used half-open intervals (`(35, 45]`, excluding 35 and including 45).
- **Impact:** Purely a binning artifact; One-Way ANOVA confirms mean spend does not differ across age groups (`F = 0.0974, p = 0.9833`).

### 2.4 Customer ID Collisions (47 Overlapping IDs)
- **Observation:** Task 3 flagged `47` `Customer_ID` values appearing in multiple `Customer_Age_Group` segments.
- **Root Cause:** In the raw ledger, `47` Customer IDs map to conflicting `Customer_Name`, `Age`, and `City` values (e.g., `CUST1463` appears as different individuals in different cities/ages). Task 2's SQL script also detected this via `HAVING COUNT(DISTINCT Customer_Name) > 1` and resolved it before joining `customers` to `sales`.
- **Impact:** Total distinct `Customer_ID`s = `947`, but segment-level customer counts overlap and cannot be summed. Composite primary keys (`Customer_ID` + Email/Phone) are required in production CRM systems.

### 2.5 Incomplete January 2026 Reporting Period
- **Observation:** Monthly trend charts show a sharp drop in `2026-01` (`809,389.99 MU`).
- **Root Cause:** The dataset ends on `2026-01-01` and contains only **`5` transactions** (`0.58%` of total revenue) from a single day, compared to `995` transactions (`138,590,049.66 MU`) across full-year 2025.
- **Resolution:** `2026-01` is an unclosed partial period and must be excluded from month-over-month performance comparisons.

### 2.6 Currency Notation (`MU` vs. `INR`)
- **Observation:** Operating cities are Indian commercial hubs (`Patna`, `Kolkata`, `Bengaluru`, `Mumbai`, `Hyderabad`, `Delhi`, `Pune`, `Gaya`), suggesting Indian Rupees (`INR`).
- **Resolution:** Inspection of raw Excel cell formatting confirms **zero currency symbols or ISO codes**. To avoid unverified assumptions, all values are formally reported in **Monetary Units (MU)** pending ERP confirmation.

---

## 3. Summary Audit Table

| Audit Dimension | Verified Truth | Governance Action Recommended |
| :--- | :--- | :--- |
| Row vs. Order Count | `1,000` rows / `992` distinct original Order IDs | Clarify line-item vs. order-level grain in ERP |
| Currency | `139,399,439.65 MU` (no symbol in raw source) | Confirm ISO currency code in source ERP |
| Customer IDs | `947` distinct IDs (`47` multi-person collisions) | Enforce composite CRM primary keys |
| Unknown Cities | `13` rows (`1,540,617.54 MU`) | Backfill missing city master data |
| Final Month | `2026-01` has `5` rows on `2026-01-01` only | Filter to closed calendar months for MoM KPIs |
