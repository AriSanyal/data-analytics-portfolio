# MOS Wave 28 Survey Analysis — COVID-19 Health, Habits & Economic Impact (Power BI)

A three-page, survey-weighted Power BI reporting suite analyzing **MOS Wave 28** survey data across clinical/health indicators, daily habits and mental health, and employment, health insurance, and government financial assistance transitions during the COVID-19 pandemic.

---

## Project Overview

This repository documents the data preparation, DAX modeling, performance optimization, and visual design choices used to build a clean, descriptive, and responsive Power BI portfolio. The report follows strict design principles:
* **Survey-Weighted Accuracy:** All counts and shares incorporate respondent weights (`Weights`) rather than unweighted raw tallies.
* **No Auto-Abbreviation:** Counts and percentages are formatted explicitly (e.g., full comma-separated integers and exact decimal percentages rather than abbreviated `K`/`M` units).
* **Readability & Visual Variety:** Horizontal bar layouts prevent truncation on multi-word survey labels, while chart types are tailored to each analytical question.
* **VertiPaq Memory Efficiency:** Reference tables are stripped strictly to required columns (`Remove Other Columns`) to maintain fast report responsiveness.

---

## Report Architecture (3 Pages)

### Page 1: Health & Care Utilization
* **Focus:** Clinical diagnoses and medical help-seeking behavior.
* **Key Tables:** `Diagnosis Unpivoted`, `Medical Help Unpivoted` (unpivoted multi-punch tables filtered to active selections and stripped of unneeded columns).

### Page 2: Daily Habits & Mental Health
* **Layout:** Structured 3-column grid designed for scannability and label clarity.
* **Covered Indicators:**
  * **CV2 / CV3:** Personal and household symptoms.
  * **CV10:** Daily routine changes.
  * **CV11:** Household mental health symptoms (displayed as a horizontal clustered bar chart so full symptom descriptions remain legible without vertical truncation).
  * **CV12:** Work-life balance / difficulty indicators.
  * **CV13:** Time spent at home (formatted to display exact respondent shares rather than self-normalized 100% columns).
  * **CV14:** Out-of-home measures.
  * **CV15 / CV16:** Behavioral and activity trends.

### Page 3: Employment, Insurance & Financial Assistance
* **Employment Transitions (`CV6a`, `CV6b`, `CV6c`):**
  * Reconciles pre-pandemic employment (`CV6a`), change indicator (`CV6b`), and current employment (`CV6c`) in `CV6_Employment_Flow`, carrying forward pre-pandemic status when `CV6b = 2` (No change / `-100 Valid skip` on `CV6c`).
  * Visualized using a **Sankey Diagram** (transition flows) paired with a **Clustered Bar Chart** (pre-pandemic vs. current category shares).
* **Health Insurance Shifts & Stability (`CV8a`, `CV8b`, `CV8c`):**
  * Modeled in `CV8_Insurance_Flow` using concise category labels (`Employer / union`, `Medicare`, `Medicaid`, `ACA Marketplace`, `VA / military`, `Other insurance`, `Uninsured`) and resolving `-100 Valid skip` responses where coverage did not change.
  * Visualized using a **Connected Dot / Dumbbell Chart** (pre-pandemic vs. current share) alongside a **100% Stacked Bar Chart** (unchanged vs. changed coverage by pre-pandemic plan).
* **Government Financial Assistance (`CV9`):**
  * Modeled in `CV9_Financial_Assistance` across multi-punch benefit indicators (`CV9_1_Unemployment_benefits`, `CV9_2_COVID_enhanced`, `CV9_3_CARES`, `CV9_4_None`) and visualized as a horizontal **Clustered Bar Chart** showing `% of valid respondents` with a custom sort order placing `None of the above` at the bottom.

---

## Data Engineering & Modeling Highlights

1. **Multi-Punch Unpivoting:** Multi-select indicators (`CV9` and Page 1 health tables) are unpivoted in Power Query so each option can be evaluated cleanly while preserving weighted denominators.
2. **State Reconciliation for Conditional Skip Logic:** For `CV6` and `CV8`, respondents indicating no change (`CV6b = 2` or `CV8b = 2`) receive `-100 Valid skip` on follow-up questions (`CV6c` or `CV8c`). Power Query conditional columns map unchanged respondents back to their baseline (`CV6a` or `CV8a`) before building transition labels.
3. **Memory Footprint Reduction:** Reference tables created from `'MOS Survey'` are pruned via **Remove Other Columns** to keep only essential fields (`Weights`, relevant category/label columns, sort rank columns, and relationship keys only where active relationships are required).

---

## Key Findings 

Only one-third of respondents who took the initial vaccine (79%)  followed it up with a booster.
Vaccine uptake among children was significantly lower than adults, including where parents have had the vaccine themselves.
The majority of those diagnosed with Covid decided not to seek medical help for their condition.

Most respondents (78%) did not incorporate any changes to their daily routine.
The most common out-of-home protective measure was to wash/sanitise hands frequently.
Feeling nervous or anxious was the most prevalent mental health condition.

The majority of respondents in this wave were self-employed and the pandemic did not significantly alter their professional status.
44% availed of financial assistance from the government through the CARE Act stimulus check.

---

## Repository Contents

* `README.md` — Project documentation, data model structure, and visual design notes.
* `US Covid Response Survey.pbix` — Report file with 3 pages of visualisations - Vaccine Status, Health Status, Economic Status.
* `Screenshots.jpg` — Snapshot previews of the report pages in jpeg format.
