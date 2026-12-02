# Project Overview — ApexPlanet Task 3: Deep-Dive Retail Sales Analysis & Interactive BI Dashboard

## 1. Project Identity
- **Internship Organization:** ApexPlanet Software Pvt. Ltd.
- **Task:** Task 3 — Deep-Dive Analysis & Interactive Dashboarding
- **Source Dataset:** `ApexPlanet_DataAnalytics_Dataset (4).xlsx` (Sheet: `Sales_Dataset`)
- **Domain:** Multi-Category Indian E-Commerce / Retail Sales

---

## 2. Business Context
The dataset captures **1,000 retail sales transactions** across **8 Indian cities** (`Patna`, `Kolkata`, `Mumbai`, `Hyderabad`, `Delhi`, `Bengaluru`, `Gaya`, `Pune`), **5 product categories** (`Electronics`, `Education`, `Furniture`, `Fashion`, `Grocery`), and **6 core products** (`Mobile`, `Book`, `Laptop`, `Chair`, `Shoes`, `Rice`) from **January 1, 2025 to January 1, 2026**.

Total gross sales across the observed period equal **₹139,399,439.65** (~₹13.94 Crore) across **947 unique customer IDs**. However, preliminary inspection reveals critical operational and data quality patterns:
1. **Low Repeat Purchase Rate:** Only 52 of 947 `Customer_ID`s placed more than one order (~5.49% repeat customer rate), signaling a major customer retention opportunity.
2. **Data Integrity Anomalies:** `Order_ID` is not strictly unique (`ORD100050` appears 9 times across distinct customers and dates), `Age` has 20 missing values, `City` has 13 missing values, and `Order_Date` is stored as text rather than a native datetime type.
3. **High-Ticket Concentration:** `Total_Sales` ranges from ₹437.34 to ₹493,677.50, with `Electronics` representing 35.4% of order volume (354/1,000 orders) and potentially an even larger share of revenue.

---

## 3. Project Objectives
1. **Data Quality & Governance:** Audit, clean, validate, and standardize the raw transaction dataset without discarding valid orders or fabricating missing business fields.
2. **Core KPI Framework:** Define and compute mathematically verified, dataset-supported KPIs (Total Revenue, Average Order Value, Repeat Customer Rate, Revenue per Customer, Average Basket Size / Units per Order) while explicitly documenting unsupported metrics (e.g., Profit Margin, Conversion Rate).
3. **Customer & Cohort Deep Dive:** Analyze acquisition cohorts, repeat purchase behavior, and RFM (Recency, Frequency, Monetary) customer segments to identify high-value and at-risk buyers.
4. **Category, Product & Regional Intelligence:** Uncover revenue drivers, seasonal peaks (such as December 2025's 98 orders), demographic purchasing patterns (`Age`, `Gender`), and city-level disparities.
5. **Interactive Power BI–Style Dashboard:** Build a multi-page Streamlit + Plotly BI application featuring dynamic KPI cards, global filters, drill-downs, and CSV export capabilities.
6. **Executive Reporting & Delivery:** Produce a complete GitHub-ready repository, business recommendations report, and a 5–7 minute demonstration script.

---

## 4. Technology Stack
- **Language & Data Processing:** Python, Pandas, NumPy, OpenPyXL
- **Visualization:** Plotly, Matplotlib, Seaborn
- **Interactive Dashboard:** Streamlit (multi-page Power BI–inspired layout)
- **Notebooks & Reporting:** Jupyter Notebooks (`.ipynb`), Markdown, CSV/Excel exports
- **Version Control:** Git & GitHub

---

## 5. Planned 12-Day Execution Roadmap
| Day | Phase | Key Deliverables |
| :--- | :--- | :--- |
| **Day 1** | Project Understanding & Business Requirements | `docs/project_overview.md`, `docs/business_questions.md`, `docs/dataset_information.md` |
| **Day 2** | Data Collection & Data Understanding | `notebooks/01_data_understanding.ipynb`, `data/processed/data_quality_report.csv` |
| **Day 3** | Data Cleaning & Preprocessing | `src/data_cleaning.py`, `notebooks/02_data_cleaning.ipynb`, `data/processed/cleaned_dataset.csv`, `docs/cleaning_summary.md` |
| **Day 4** | Exploratory Data Analysis (8+ Visuals) | `notebooks/03_eda.ipynb`, `visualizations/`, `docs/eda_findings.md` |
| **Day 5** | Core Business KPIs | `src/kpi_calculations.py`, `notebooks/04_kpi_analysis.ipynb`, `docs/kpi_definitions.md`, `data/exports/kpi_results.csv` |
| **Day 6** | Customer Cohort Analysis | `src/cohort_analysis.py`, `notebooks/05_cohort_analysis.ipynb`, `data/exports/cohort_retention.csv`, `visualizations/cohort_heatmap.html`, `docs/cohort_insights.md` |
| **Day 7** | Customer Segmentation (RFM) | `src/customer_segmentation.py`, `notebooks/06_customer_segmentation.ipynb`, `data/exports/customer_segments.csv`, `segmentation_visualizations/`, `docs/segmentation_insights.md` |
| **Day 8** | Business Performance & Advanced Analysis | `notebooks/07_deep_dive_analysis.ipynb`, `docs/business_insights.md`, `advanced_visualizations/` |
| **Day 9** | Interactive Dashboard — Part 1 | `app.py`, `config.py`, `src/data_loader.py`, `src/visualizations.py`, core dashboard pages |
| **Day 10** | Interactive Dashboard — Part 2 | Cohort, Segmentation, Deep-Dive, Data Explorer pages, CSV export, caching & polish |
| **Day 11** | Testing, Validation & Documentation | Cross-validated KPIs, bug fixes, `README.md`, `requirements.txt` |
| **Day 12** | Final Deployment & Internship Submission | `reports/deep_dive_report.md`, `reports/business_recommendations.md`, `assets/screenshots/`, LinkedIn script |
