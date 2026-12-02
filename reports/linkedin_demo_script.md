# 5–7 Minute LinkedIn Demo Video Script — ApexPlanet Task 3

**Target Duration:** ~6 minutes (~850 words at a natural 140 WPM pace)  
**Visual Setup:** Have `README.md`, `notebooks/05_cohort_analysis.ipynb` (or `06_customer_segmentation.ipynb`), and the live Streamlit dashboard (`streamlit run app.py`) open in full-screen browser tabs.

---

### [0:00 – 0:45] 1. Project Introduction
> "Hi everyone! I'm excited to share my **Task 3 capstone project** for my **Data Analytics Internship at ApexPlanet Software Pvt. Ltd.**  
>  
> In this project, I built an end-to-end retail business intelligence solution — going from raw transaction data auditing and cleaning, through KPI design, Cohort Retention, and RFM + K-Means Customer Segmentation, all the way to an **interactive, multi-page Power BI–style Streamlit & Plotly dashboard**."

---

### [0:45 – 1:35] 2. Business Problem & Dataset Overview
> *(Show `dataset_information.md` or Data Explorer / raw stats)*  
> "Let's start with the business context and dataset. We analyzed **1,000 retail transactions** spanning **January 2025 to January 2026**, totaling **₹13.94 Crore** in gross revenue across **8 Indian cities**, **5 categories**, and **947 unique customers**.  
>  
> During my Day 1–3 data audit, I uncovered three subtle data quality issues you often see in real-world pipelines:  
> 1. `Order_ID` `ORD100050` was accidentally reused across **9 completely different customers and dates** — so instead of blindly dropping duplicates and losing real revenue, I resolved them with unique transaction keys while preserving audit flags.  
> 2. We had `20` missing `Age` values and `13` missing `City` values, which I handled cleanly without losing any orders.  
> 3. `Customer_Name` collided across multiple `Customer_ID`s, so I anchored all customer analytics strictly on `Customer_ID`."

---

### [1:35 – 2:30] 3. Core Business KPIs
> *(Switch to Dashboard Page 2: KPI Analysis)*  
> "Next, I defined five strictly dataset-supported KPIs — deliberately avoiding fabricated metrics like Conversion Rate or Profit Margin since the raw dataset has no web-traffic or COGS columns:  
> - **Total Revenue:** **₹13.94 Crore** (`₹139,399,439.65`) across `1,000` orders  
> - **Average Order Value (AOV):** **₹139,399**  
> - **Repeat Customer Rate:** Only **5.49%** — just `52` out of `947` customers ordered more than once!  
> - **Average Revenue Per Customer (ARPC):** **₹147,201**, barely above AOV because 94.5% of buyers never returned  
> - **Average Basket Size:** **5.43 units per order**."

---

### [2:30 – 4:30] 4. Live Interactive Dashboard Demonstration
> *(Walk through Dashboard Pages 1 → 3 → 4 → 5 → 7)*  
> "Let's walk through the live Streamlit dashboard, designed with a clean Power BI aesthetic, light/dark mode toggle, and synchronized global filters.  
>  
> - On the **Executive Overview**, you can filter dynamically by Date Range, Category, Product, City, RFM Segment, and Gender — and every KPI card and Plotly chart updates immediately. Notice how **Electronics leads with 36.43% of revenue** (`₹50.78M`), while **Patna** — a Tier-2 city — surprisingly ranks **#1 in revenue (`₹19.29M`)**, ahead of Bengaluru and Mumbai!  
> - On **Business Performance**, we can drill down from Category to Product (`Laptop` vs. `Mobile`, `Book`, `Rice`, `Chair`, `Shoes`) and inspect weekday demand and order-value tiers.  
> - Moving to **Cohort Analysis**, our triangular retention heatmap confirms why repeat rate is `5.49%`: post-Month-0 retention sits between `0%` and `4.49%`, though the **March 2025 cohort spiked to 4.49% in Month 9** during December's festive volume peak (`98` orders).  
> - On **Customer Segmentation**, I combined rule-based **RFM scoring** with **4-cluster K-Means** (`Silhouette Score = 0.4336`). Look at the insight here: our **At-Risk / Dormant** segment (`218` customers) represents **32.2% of historical revenue (`₹44.89M`)**, and **Big-Ticket Recent** buyers (`135` customers) hold another **24.5% (`₹34.13M`)** with an average recency of just `69` days.  
> - Finally, **Data Explorer** lets stakeholders search transactions by ID, product, or city and export filtered datasets to **CSV or Excel** in one click."

---

### [4:30 – 5:35] 5. Key Insights & Business Recommendations
> *(Show Page 6: Deep-Dive Insights)*  
> "Statistical hypothesis testing (Kruskal-Wallis `p = 0.73` across categories and `p = 0.55` across cities) revealed that per-order ticket size is remarkably uniform — meaning growth comes from **order volume and repeat frequency**, not demographic pricing tweaks.  
>  
> Based on this, my top three recommendations are:  
> 1. Launch a **30-day second-order trigger** targeting the `135` **Big-Ticket Recent** customers (`₹252.8K` avg spend). Converting 20% unlocks ~₹3.8M–₹6.8M.  
> 2. Run a **win-back campaign** for the `218` **At-Risk / Dormant** high-spenders (`₹44.89M` historical revenue).  
> 3. Replicate Patna's Tier-2 success in **Gaya** and scale high-AOV **Pune**, while expanding SKU breadth beyond Electronics."

---

### [5:35 – 6:05] 6. Conclusion & Call to Action
> "This project taught me how rigorous data validation, honest KPI governance, cohort/RFM modeling, and executive BI design turn raw spreadsheets into clear revenue decisions.  
>  
> All notebooks, modular Python scripts, automated tests, and the Streamlit dashboard are available on my GitHub repository — linked in the post below. Thanks for watching, and I'd love your feedback!"
