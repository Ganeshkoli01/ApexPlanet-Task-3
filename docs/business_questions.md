# Business Problems & Analytical Questions

## 1. Core Business Problems Identified
Based on the initial audit of `Sales_Dataset` (1,000 transactions from January 2025 to January 2026), the business faces five key challenges:

1. **Retention Deficit:** Out of 947 unique `Customer_ID`s, 895 placed only a single order and only 52 placed repeat orders (51 with 2 orders, 1 with 3 orders). Understanding *who* repeats, *when* they return, and *which categories* drive repeat purchases is essential.
2. **Revenue & Category Concentration Risk:** `Electronics` accounts for 354 of 1,000 orders (`Mobile` = 184, `Laptop` = 170), while `Grocery`, `Fashion`, `Furniture`, and `Education` each represent 153–178 orders. We need to quantify how dependent total revenue is on Electronics versus other categories.
3. **Geographic Performance Disparities:** Sales span 8 cities (`Patna`, `Kolkata`, `Mumbai`, `Hyderabad`, `Delhi`, `Bengaluru`, `Gaya`, `Pune`), including both Tier-1 metros and Tier-2 cities like Patna and Gaya, plus 13 transactions with missing city values. Identifying high-AOV vs. high-volume cities will guide regional marketing.
4. **Seasonality & Demand Volatility:** Monthly order volume ranges from 75 orders (August 2025) to 98 orders (December 2025), with 5 orders on `2026-01-01`. Identifying revenue peaks, troughs, and day-of-week patterns supports inventory and campaign planning.
5. **Transaction Data Quality Gaps:** Reused `Order_ID` (`ORD100050` appearing 9 times), missing `Age` (20 rows), missing `City` (13 rows), and non-unique `Customer_Name` labels (`425` names across `947` IDs) can distort KPIs if not systematically cleaned before reporting.

---

## 2. Primary Business Questions (By Analytical Pillar)

### Pillar A — Revenue & Overall Performance
1. What is the total gross revenue, total units sold, Average Order Value (AOV), and average revenue per customer across the full period?
2. Which months, quarters, and days of the week generate the highest revenue and order volume?
3. Does the `2026-01-01` partial-month tail (5 orders) distort monthly trend comparisons if not separated or flagged?

### Pillar B — Category & Product Performance
4. How do `Electronics`, `Education`, `Furniture`, `Fashion`, and `Grocery` compare in total revenue, order share, units sold, and AOV?
5. Within `Electronics`, how does `Mobile` compare against `Laptop` in volume, unit price distribution, and revenue contribution?
6. Are there unusually high unit prices in traditionally lower-ticket categories (e.g., `Book` or `Rice` reaching ₹25,000–₹45,000+ per unit in raw records) indicating bulk/B2B pricing or synthetic pricing spread?

### Pillar C — Geographic & Demographic Insights
7. Which cities drive the highest total revenue vs. highest AOV, and how do Tier-1 cities (`Mumbai`, `Delhi`, `Bengaluru`, `Hyderabad`, `Kolkata`, `Pune`) compare with Tier-2 cities (`Patna`, `Gaya`)?
8. How do purchasing behavior, AOV, and category preferences differ across `Gender` (`Male` vs. `Female`) and `Age` brackets (e.g., 18–25, 26–35, 36–45, 46–55, 56–65)?

### Pillar D — Customer Retention, Cohorts & RFM Segmentation
9. For customers who first purchased in each month of 2025, what is the month-over-month retention rate, and why is overall repeat purchasing limited to ~5.49%?
10. Using RFM (Recency, Frequency, Monetary) scoring on `Customer_ID`, which customer segments represent the highest revenue concentration (e.g., Champions / High-Value vs. One-Time Low-Spend vs. At-Risk)?

---

## 3. Scope Boundaries & Data Limitations
To maintain analytical integrity (no fabricated assumptions):
- **No Profit / Margin / Discount Columns:** The dataset only provides `Quantity`, `Unit_Price`, and `Total_Sales` (`Quantity * Unit_Price`). Profitability, COGS, and discount elasticity **cannot** be calculated.
- **No Funnel / Web Traffic Data:** Conversion rate and cart abandonment **cannot** be computed.
- **Customer Name Ambiguity:** `Customer_Name` maps many-to-many with `Customer_ID` (up to 8 `Customer_ID`s per name and up to 3 names per `Customer_ID`); therefore, all customer-level metrics (RFM, Cohorts, Repeat Rate) will strictly use `Customer_ID`.
