# ApexPlanet Task 3 — Deep-Dive Retail Sales Analysis & Interactive BI Dashboard

## 1. Project Overview
This repository presents the complete end-to-end **Task 3 Capstone Project** for the **Data Analytics Internship at ApexPlanet Software Pvt. Ltd.** Following a structured 12-day analytics workflow, the project transforms raw transaction data (`ApexPlanet_DataAnalytics_Dataset (4).xlsx`) into a validated analytical pipeline, executed Jupyter notebooks, strategic executive reports, and a **7-page Power BI–inspired interactive Streamlit & Plotly Business Intelligence dashboard**.

---

## 2. Business Problem
An initial audit of `1,000` retail orders (`₹139,399,439.65` gross revenue across `947` unique customers) revealed four critical operational challenges:
1. **Severe Retention Leakage:** Only `52` of `947` customers (`5.49%`) placed repeat orders, leaving `94.51%` as single-transaction buyers.
2. **Category Concentration:** `Electronics` accounts for `36.43%` of total revenue (`₹50.78M`), while `Fashion` trails at `14.23%` (`₹19.84M`).
3. **Geographic & Seasonal Volatility:** Revenue dips sharply in Q3 (`August–September`, `₹9.18M`) before rebounding `+36.18%` in October, while Tier-2 `Patna` (`₹19.29M`) outperforms all metro cities and `Gaya` lags by `₹4.91M`.
4. **Transaction Data Integrity Risks:** Non-unique `Order_ID` (`ORD100050` reused across `9` different orders), missing `Age` (`20` rows), missing `City` (`13` rows), and many-to-many `Customer_Name` collisions.

---

## 3. Objectives
1. Audit, clean, and validate the source dataset while preserving 100% of legitimate revenue.
2. Define and verify 5 core dataset-supported KPIs without fabricating unsupported metrics.
3. Perform Exploratory Data Analysis (EDA), Monthly Cohort Retention Analysis, and RFM + K-Means Customer Segmentation.
4. Conduct statistical hypothesis testing and Pareto concentration analysis.
5. Build a responsive, multi-page Power BI–style Streamlit + Plotly dashboard with global filters, drill-downs, and CSV/Excel exports.
6. Deliver executive documentation, automated validation tests, and a LinkedIn demonstration script.

---

## 4. Technologies Used
- **Python 3.12** — Core programming & modular analytics (`src/`)
- **Pandas & NumPy** — Data cleaning, aggregation, cohort matrices, RFM scoring
- **SciPy & Scikit-Learn** — Kruskal-Wallis, Mann-Whitney U, Pearson tests, K-Means clustering (`Silhouette = 0.4336`)
- **Matplotlib & Seaborn** — Static publication-ready EDA & statistical charts
- **Plotly** — Interactive BI charts, treemaps, dual-axis trends, and cohort heatmaps
- **Streamlit** — Multi-page Power BI–style interactive dashboard (`app.py` + `pages/`)
- **Jupyter Notebooks** — Step-by-step reproducible analysis (`01`–`07`)
- **OpenPyXL & Git/GitHub** — Excel ingestion/export & version control

---

## 5. Dataset Description
- **Source File:** `ApexPlanet_DataAnalytics_Dataset (4).xlsx` (Sheet: `Sales_Dataset`)
- **Raw Dimensions:** `1,000` rows × `12` columns (`0` exact duplicate rows)
- **Date Range:** `2025-01-01` to `2026-01-01` (`995` orders in 2025 + `5` orders on `2026-01-01`)
- **Columns:** `Order_ID`, `Order_Date`, `Customer_ID`, `Customer_Name`, `Age`, `Gender`, `City`, `Product`, `Category`, `Quantity`, `Unit_Price`, `Total_Sales`
- **Product Hierarchy:** `Electronics` (`Mobile`, `Laptop`), `Education` (`Book`), `Furniture` (`Chair`), `Fashion` (`Shoes`), `Grocery` (`Rice`)
- **Cities (`8`):** `Patna`, `Kolkata`, `Mumbai`, `Hyderabad`, `Delhi`, `Bengaluru`, `Gaya`, `Pune` (+ `13` missing)

---

## 6. Data Cleaning Process
Implemented in [src/data_cleaning.py](src/data_cleaning.py) and documented in [docs/cleaning_summary.md](docs/cleaning_summary.md):
- **Missing Value Imputation:** Imputed `20` missing `Age` records with median (`41`) and `13` missing `City` records with `"Unknown"`, preserving audit flags (`Age_Was_Missing`, `City_Was_Missing`).
- **Reused `Order_ID` Resolution:** Resolved `9` colliding `ORD100050` rows into unique `Order_ID` suffixes (`ORD100050_1`–`ORD100050_9`) and sequential `Transaction_ID` (`TXN_0001`–`TXN_1000`), preserving `Original_Order_ID` and `Is_Reused_Order_ID`.
- **Type Parsing & Financial Validation:** Converted `Order_Date` to `datetime64[ns]`, `Age` to `int64`, and verified `Total_Sales == Quantity × Unit_Price` across all 1,000 rows (`0` discrepancies).
- **Outlier Flagging (IQR):** Flagged `19` valid high-ticket orders (`> ₹438,707.26`) via `Is_Outlier_Sales` without dropping legitimate revenue (`₹139,399,439.65` raw = `₹139,399,439.65` clean).
- **Feature Engineering:** Added `Year`, `Month`, `Month_Name`, `Year_Month`, `Quarter`, `Day_of_Week`, `Is_Weekend`, `Age_Group`, `City_Tier`, and `Sales_Tier` (`28` total columns).

---

## 7. KPI Definitions & Formulas
Implemented in [src/kpi_calculations.py](src/kpi_calculations.py) and [docs/kpi_definitions.md](docs/kpi_definitions.md):

| KPI | Mathematical Formula | Observed Value |
| :--- | :--- | :---: |
| **Total Revenue** | $\sum \text{Total\_Sales}$ | **₹139,399,439.65** |
| **Average Order Value (AOV)** | $\text{Total Revenue} / \text{Count Distinct}(\text{Order\_ID})$ | **₹139,399.44** |
| **Repeat Customer Rate** | $(\text{Customers with Orders} \ge 2 / \text{Unique Customers}) \times 100$ | **5.49%** (`52 / 947`) |
| **Average Revenue Per Customer (ARPC)** | $\text{Total Revenue} / \text{Count Distinct}(\text{Customer\_ID})$ | **₹147,201.10** |
| **Average Basket Size** | $\sum \text{Quantity} / \text{Count Distinct}(\text{Order\_ID})$ | **5.43 units/order** |

*(Note: Conversion Rate and Profit Margin are excluded because web traffic and unit cost/COGS fields are absent from the source dataset.)*

---

## 8. Deep-Dive Analysis
- **Exploratory Data Analysis (`notebooks/03_eda.ipynb`):** 10 charts covering monthly seasonality, category/product mix, city tiers, age/gender splits, weekday volume, and correlations.
- **Cohort Retention (`notebooks/05_cohort_analysis.ipynb`):** Triangular monthly retention matrix masking future unobserved periods (`NaN`), revealing `0%–4.49%` post-Month-0 retention with a December 2025 festive reactivation spike in the March 2025 cohort.
- **RFM + K-Means Segmentation (`notebooks/06_customer_segmentation.ipynb`):** Segmenting `947` customers into 6 actionable RFM tiers (`At-Risk / Dormant`, `Promising / Regular`, `Big-Ticket Recent`, `High-Value Champions`, `Low-Spend Inactive`, `Loyal / Repeat Buyers`) validated via 4-cluster K-Means (`Silhouette = 0.4336`).
- **Statistical & Pareto Analysis (`notebooks/07_deep_dive_analysis.ipynb`):** Non-parametric tests proving uniform per-order ticket size across categories (`p = 0.7345`), cities (`p = 0.5479`), gender (`p = 0.6496`), and age (`p = 0.9674`).

---

## 9. Dashboard Screenshots & Visual Previews
The previews below are generated directly from the cleaned dataset and analytical modules (`assets/screenshots/`). To capture live browser screenshots of the interactive Streamlit UI, run `streamlit run app.py` locally.

![Executive Overview Preview](assets/screenshots/01_executive_overview_preview.png)
![Cohort Analysis Preview](assets/screenshots/02_cohort_analysis_preview.png)
![RFM Segmentation Preview](assets/screenshots/03_rfm_segmentation_preview.png)

Additional static & interactive visualizations:
- `visualizations/` (EDA charts & interactive `cohort_heatmap.html`)
- `segmentation_visualizations/` (RFM & K-Means cluster charts)
- `advanced_visualizations/` (Pareto curve, City × Category heatmap, Quarterly trends)

---

## 10. Key Business Insights
1. **Retention Deficit:** `94.51%` of customers purchase only once, keeping ARPC (`₹147.2K`) nearly flat against AOV (`₹139.4K`).
2. **Dormant Revenue Pool:** `At-Risk / Dormant` (`218` customers) hold **32.20% (`₹44.89M`)** of historical spend, while `Big-Ticket Recent` (`135` customers) hold **24.48% (`₹34.13M`)**.
3. **Volume Over Price:** `Electronics` leads (`36.43%`) because it carries 2 SKUs (`Laptop`, `Mobile`), whereas lagging categories carry 1 SKU each.
4. **Tier-2 Strength:** `Patna` (`₹19.29M`) leads all cities in revenue, while `Bengaluru` leads in AOV (`₹153.88K`) and `Pune` shows untapped high-AOV volume (`99` orders).

---

## 11. Business Recommendations
1. **Launch a 30-Day Second-Order Trigger** for `Big-Ticket Recent` (`135` buyers) to lift repeat purchases (`~₹3.8M–₹6.8M` upside at 20% conversion).
2. **Deploy Win-Back Vouchers** for `At-Risk / Dormant` high spenders (`218` accounts; 10% reactivation yields `~₹4.5M`).
3. **Protect High-Value Champions (`36` accounts, `₹351.2K` avg LTV)** with a VIP retention tier.
4. **Expand Gaya & Pune Acquisition** and add complementary SKUs in `Fashion` and `Furniture`.
5. **Enforce Unique `Order_ID` & Mandatory `City` Validation** in the checkout pipeline.

---

## 12. Project Folder Structure
```text
ApexPlanet-Task-3/
├── app.py                              # Main Streamlit BI dashboard entry point
├── config.py                           # Central paths, theme palette & constants
├── requirements.txt                    # Python package dependencies
├── README.md                           # Project documentation
├── ApexPlanet_DataAnalytics_Dataset (4).xlsx  # Original source dataset (untouched)
│
├── .streamlit/config.toml              # Power BI-inspired light theme defaults
├── data/
│   ├── processed/
│   │   ├── data_quality_report.csv
│   │   └── cleaned_dataset.csv
│   └── exports/
│       ├── kpi_results.csv
│       ├── cohort_counts.csv
│       ├── cohort_retention.csv
│       └── customer_segments.csv
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_kpi_analysis.ipynb
│   ├── 05_cohort_analysis.ipynb
│   ├── 06_customer_segmentation.ipynb
│   └── 07_deep_dive_analysis.ipynb
│
├── pages/
│   ├── 1_Executive_Overview.py
│   ├── 2_KPI_Analysis.py
│   ├── 3_Business_Performance.py
│   ├── 4_Cohort_Analysis.py
│   ├── 5_Customer_Segmentation.py
│   ├── 6_Deep_Dive_Insights.py
│   └── 7_Data_Explorer.py
│
├── src/
│   ├── data_loader.py
│   ├── data_cleaning.py
│   ├── kpi_calculations.py
│   ├── cohort_analysis.py
│   ├── customer_segmentation.py
│   ├── visualizations.py
│   └── dashboard_ui.py
│
├── docs/                               # Day 1–8 & deployment documentation
├── reports/                            # Final deep-dive report, recommendations & LinkedIn script
├── tests/                              # Automated KPI, cohort, RFM & Streamlit AppTest suite
├── visualizations/                     # EDA & Cohort charts
├── segmentation_visualizations/        # RFM & K-Means charts
├── advanced_visualizations/            # Pareto & statistical charts
└── assets/screenshots/                 # Dashboard screenshots / previews
```

---

## 13. Installation Instructions
```bash
git clone <your-repo-url>
cd ApexPlanet-Task-3
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

---

## 14. How to Run the Dashboard & Tests
```bash
# Run automated data, KPI & Streamlit page validation tests
python tests/test_analytics_and_dashboard.py

# Launch the interactive Power BI-style Streamlit dashboard
streamlit run app.py
```

---

## 15. Future Improvements
- Integrate unit cost (`COGS`), discount, and shipping columns to enable **Gross Margin** and **Net Profit** tracking.
- Connect web session/funnel events to measure **Conversion Rate** and **Cart Abandonment**.
- Automate scheduled daily ingestion from a MySQL / cloud warehouse backend with email KPI alerts.
- Add predictive **Customer Churn Probability** scoring once multi-period purchase histories grow.
