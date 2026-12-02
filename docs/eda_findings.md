# Day 4 — Exploratory Data Analysis (EDA) Findings

## 1. Overall Business Performance
- **Total Gross Revenue:** `₹139,399,439.65` (~₹13.94 Crore)
- **Total Completed Orders:** `1,000`
- **Total Units Sold:** `5,435`
- **Unique Customers:** `947` (`52` repeat buyers)
- **Average Order Value (AOV):** `₹139,399.44` (Median order value: `₹108,594.03`)
- **Order Value Spread:** `₹437.34` to `₹493,677.50` (`std = ₹114,100.05`)

---

## 2. Category & Product Performance
| Category | Products | Orders | Units Sold | Total Revenue (₹) | Revenue Share | AOV (₹) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Electronics** | Mobile, Laptop | 354 | 1,978 | 50,778,581.70 | 36.43% | 143,442.32 |
| **Education** | Book | 178 | 977 | 25,031,689.40 | 17.96% | 140,627.47 |
| **Grocery** | Rice | 153 | 826 | 22,231,711.28 | 15.95% | 145,305.30 |
| **Furniture** | Chair | 159 | 855 | 21,521,561.48 | 15.44% | 135,355.73 |
| **Fashion** | Shoes | 156 | 799 | 19,835,895.79 | 14.23% | 127,153.18 |

- **Top Product by Revenue:** `Laptop` (`₹25,443,008.51`, 170 orders, highest AOV at `₹149,664.76`), closely followed by `Mobile` (`₹25,335,573.19`, highest order volume at `184` orders).
- **Lowest Product & Category:** `Shoes` (`Fashion`) at `₹19,835,895.79` (156 orders, `799` units, lowest AOV `₹127,153.18`).
- **Pricing Observation:** All 6 products span a similar `Unit_Price` band (mean `₹24,747` to `₹26,360`), meaning `Category` revenue differences are driven primarily by **SKU breadth and order count** rather than unit price differences.

---

## 3. Geographic & Demographic Patterns
- **Top Cities by Revenue:**
  1. `Patna` (Tier-2): `₹19,285,966.89` (`135` orders, AOV `₹142,859.01`)
  2. `Kolkata` (Tier-1): `₹18,884,349.57` (`133` orders, AOV `₹141,987.59`)
  3. `Bengaluru` (Tier-1): `₹18,773,574.32` (`122` orders, **highest AOV at `₹153,881.76`**)
  4. `Mumbai` (Tier-1): `₹18,757,050.17` (`131` orders, AOV `₹143,183.59`)
- **Lowest Known-City Revenue:** `Gaya` (Tier-2) at `₹14,380,859.39` (`117` orders, lowest known AOV `₹122,913.33`), followed by `Pune` (`₹14,513,175.90`, `99` orders, AOV `₹146,597.74`).
- **Gender Split:** `Male` = `511` orders (`₹72,463,550.63`, 52.0% revenue, AOV `₹141,807.34`); `Female` = `489` orders (`₹66,935,889.02`, 48.0% revenue, AOV `₹136,883.21`).
- **Age Group Split:** `36-45` leads (`₹31.53M`, 223 orders), followed by `26-35` (`₹29.63M`, 219 orders) and `46-55` (`₹28.22M`, 202 orders).

---

## 4. Time-Based Trends & Correlations
- **Monthly Peak Revenue:** `March 2025` (`₹13,059,899.94`, 89 orders) and `June 2025` (`₹12,912,332.64`, 83 orders).
- **Monthly Peak Order Volume:** `December 2025` (`98` orders, `533` units, `₹12,299,904.44`).
- **Q3 Dip & Q4 Rebound:** Revenue dipped in `August` (`₹9.45M`) and `September 2025` (`₹9.18M`) before surging **+36.18%** in `October 2025` (`₹12.50M`) and peaking in AOV during `November 2025` (`₹163,995.07`).
- **Day of Week:** `Wednesday` generates peak revenue (`₹21.55M`, 146 orders) while `Sunday` has the highest order count (`153` orders) at lower AOV (`₹125,551.02`).
- **Correlations:** `Total_Sales` correlates strongly with `Quantity` and `Unit_Price` (its deterministic components) and shows virtually zero linear correlation with `Age` (`r = 0.0013`).

---

## 5. Generated Visualizations (`visualizations/`)
- `01_monthly_revenue_orders.png`
- `02_category_revenue.png`
- `03_product_revenue.png` & `03_product_revenue.html`
- `04_city_performance.png`
- `05_sales_unit_price_dist.png`
- `06_demographics_age_gender.png`
- `07_day_of_week_revenue.png`
- `08_correlation_heatmap.png`
- `09_price_sales_scatter.png`
- `10_customer_frequency_dist.png`
