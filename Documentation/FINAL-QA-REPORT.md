# Final Quality Assurance Report

**Portfolio Repository:** `Chidananda-M-DataAnalyst-Internship-Portfolio`  
**Owner:** Chidananda M  
**Organization:** ApexPlanet Software Pvt Ltd  

---

## 1. Completed Checks

| Category | Check Description | Result |
| :--- | :--- | :--- |
| **GitHub Structure** | Root `README.md`, `LICENSE`, `.gitignore`, `.nojekyll`, `Projects/`, `Documentation/`, `Reports/`, `Presentation/`, `Media/`, `LinkedIn/`, `assets/` | **PASS** |
| **Relative Links** | All internal relative links in `README.md` and `index.html` verified against disk targets | **PASS** |
| **Dataset Hygiene** | Zero large raw/cleaned `.csv`, `.xlsx`, or `.pbix` files duplicated in master repo; linked to original repos | **PASS** |
| **Security & Privacy** | Zero exposed credentials, tokens, or local Windows user paths in documentation | **PASS** |
| **Final Report (PDF)** | `Reports/Internship-Final-Report.pdf` generated with valid `%PDF-` header, 12 chapters, tables, and embedded charts | **PASS** |
| **Final Report (DOCX)** | `Reports/Internship-Final-Report.docx` generated (70 paragraphs, 4 tables, embedded charts) | **PASS** |
| **Presentation (PPTX)** | `Presentation/Final-Internship-Presentation.pptx` generated and verified (18 widescreen slides) | **PASS** |
| **Visualizations** | 12 high-resolution (300 DPI) PNGs verified in `Media/Project-Visualizations/` | **PASS** |
| **Website Assets** | `index.html`, `assets/css/style.css`, `assets/js/main.js` verified for responsive layout, filter logic, and lightbox | **PASS** |
| **Content Accuracy** | All KPIs (`139,399,439.65 MU`, `1,000` rows, `992` distinct orders, `947` customers) and hypothesis p-values match verified data | **PASS** |

---

## 2. Issues Identified & Resolved During QA

1. **Task 3 Template Placeholders:** Replaced `[insert verified row count]`, `[insert start date – end date]`, and `[confirm currency]` in `Projects/Task-3-Customer-Segmentation/README.md` with verified values (`1,000` rows, `2025-01-01` to `2026-01-01`, `Monetary Units (MU)`).
2. **Task 1 Notebook Name:** Documented that the original repo's notebook is `apex_1_tsk.ipynb` (while its original README mentioned `ApexPlanet_Data_Cleaning.ipynb`).
3. **Power BI Live Link Honesty:** No published Power BI Service URL exists; documentation explicitly states `apex.pbix` requires Power BI Desktop.

---

## 3. Remaining Limitations (External / Requires User Action)

- **Power BI & Excel Native Screenshots:** `.pbix` and `.xlsx` native dashboard sheets cannot be rendered headlessly without Power BI Desktop / Microsoft Excel; high-resolution Python visualizations from Task 4 are used in the gallery, and original files remain linked.
- **GitHub & LinkedIn Publishing:** Per safety rules, nothing has been pushed to GitHub, deployed to GitHub Pages, or published to LinkedIn.

---

## 4. Deployment Readiness

- **Local Git Repository:** Ready to push to `https://github.com/Chida-46/Chidananda-M-DataAnalyst-Internship-Portfolio` upon user approval.
- **GitHub Pages:** Ready to enable from the `main` branch root (`/`) once pushed.
