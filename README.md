# Medicare Inpatient Cost & Utilization Analysis (CMS IPPS)

An end-to-end healthcare data analytics project evaluating inpatient hospital utilization, Diagnosis Related Group (DRG) reimbursement patterns, hospital charge markup ratios, and urban-vs.-rural cost disparities across the United States using **SQL (SQLite)** and **Power BI**.

![Medicare Inpatient Cost & Utilization Dashboard](dashboard.png)

---

## Business Problem & Objectives
Healthcare payers, hospital networks, and analytics teams continuously monitor the gap between **submitted hospital charges** and **actual Medicare/insurer reimbursements**. Using public Centers for Medicare & Medicaid Services (CMS) data, this project answers four core operational questions:
1. **Data Integrity:** Are there missing discharge/payment values or billing anomalies where total payments exceed submitted covered charges?
2. **High-Volume Diagnosis Drivers:** Which Diagnosis Related Groups (DRGs) drive the highest inpatient volume and highest charge-to-payment markup ratios?
3. **Geographic & Urban-Rural Disparities:** How do hospital utilization and average reimbursement rates differ across U.S. states and between Urban vs. Rural/Micropolitan facilities (classified via RUCA codes)?
4. **Executive Reporting:** How can multi-dimensional SQL aggregations be translated into a clean, self-service Power BI dashboard for clinical and financial stakeholders?

---

## Tech Stack & Workflow
* **Database & Querying:** SQLite (DB Browser for SQLite) — data validation, conditional `CASE` segmentation, `GROUP BY` aggregations, and view creation (`CREATE VIEW`).
* **Data Preparation:** Power Query — header promotion, schema enforcement, and data-type normalization.
* **Business Intelligence:** Power BI Service — KPI cards, Azure geospatial mapping, and comparative column/bar charts.
* **Data Source:** CMS *Medicare Inpatient Hospitals – by Provider and Service* (public, de-identified provider-level dataset; zero PHI/HIPAA risk).

---

## Key Analytical Findings
* **Scale Analyzed:** Validated **~3,000 participating hospitals** accounting for **~5 million total inpatient discharges** nationwide.
* **Reimbursement Baseline:** Nationwide average total payment per inpatient discharge is **$16.85K**, substantially lower than average submitted hospital charges.
* **Urban vs. Rural Cost Gap:** Urban facilities (RUCA codes 1–3) exhibit markedly higher average submitted charges (~$89K) and higher average reimbursements (~$19K) than Rural/Micropolitan hospitals (~$54K billed vs. ~$14K paid), reflecting differences in case-mix acuity and regional wage indices.
* **State-Level Volume & Markups:** High-population states (**CA, FL, TX, NY, PA**) account for the largest inpatient discharge volumes, while hospital charge-to-payment markup ratios vary significantly across state lines.

---

## Repository Structure
* `medicare_analysis.sql` — Complete SQL script containing data validation checks, top-10 DRG analysis, RUCA urban/rural segmentation, and the aggregated reporting view.
* `powerbi_medicare_summary.csv` — Cleaned, aggregated summary dataset exported from SQLite for Power BI visualization.
* `dashboard.png` — Final executive dashboard built in Power BI.

---

## SQL Highlights (`medicare_analysis.sql`)
* **Data Validation:** Used conditional `SUM(CASE WHEN ...)` statements to verify completeness across provider CCNs and DRG codes and flag records where `Avg_Tot_Pymt_Amt > Avg_Submtd_Cvrd_Chrg`.
* **RUCA Segmentation:** Categorized facilities into `Urban` (`RUCA <= 3`) and `Rural / Micropolitan` (`RUCA > 3`) to benchmark reimbursement equity.
* **Markup Ratio Engineering:** Computed `ROUND(AVG(Avg_Submtd_Cvrd_Chrg) / AVG(Avg_Tot_Pymt_Amt), 2)` to standardize billing-to-reimbursement comparisons across states.
