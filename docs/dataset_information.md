# Dataset Information — `ApexPlanet_DataAnalytics_Dataset (4).xlsx`

## 1. File Overview
- **File Name:** `ApexPlanet_DataAnalytics_Dataset (4).xlsx`
- **Worksheet Name:** `Sales_Dataset` (single sheet)
- **Dimensions:** `1,000` rows × `12` columns
- **Exact Duplicate Rows:** `0`
- **Date Coverage:** `2025-01-01` to `2026-01-01` (all 12 months of 2025: 995 rows; `2026-01-01`: 5 rows)

---

## 2. Data Dictionary (Schema & Observed Profile)

| # | Column Name | Raw Dtype | Recommended Dtype | Non-Null | Missing | Unique Values | Description & Observed Range / Values |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :--- |
| 1 | `Order_ID` | `object` | `string` (with composite/unique surrogate check) | 1,000 | 0 | 992 | Order identifier (`ORD100002`, `ORD100003`, ...). **Anomaly:** `ORD100050` appears 9 times across distinct customers, dates, and products. |
| 2 | `Order_Date` | `object` | `datetime64[ns]` | 1,000 | 0 | 342 | Transaction date stored as ISO text (`YYYY-MM-DD`), spanning `2025-01-01` to `2026-01-01`. `0` unparseable values. |
| 3 | `Customer_ID` | `object` | `string` | 1,000 | 0 | 947 | Primary customer identifier (`CUST5529`, `CUST3127`, ...). 895 customers have 1 order; 51 have 2 orders; 1 has 3 orders. |
| 4 | `Customer_Name` | `object` | `string` | 1,000 | 0 | 425 | Anonymized customer label (`Customer_1`–`Customer_500` pattern). Maps many-to-many with `Customer_ID` (non-unique). |
| 5 | `Age` | `float64` | `Int64` (nullable int) or `int64` post-imputation | 980 | **20** | 48 | Customer age in years; observed range `18.0` to `65.0`, mean `41.36`, median `41.0`. |
| 6 | `Gender` | `object` | `category` / `string` | 1,000 | 0 | 2 | Customer gender: `Male` (511), `Female` (489). |
| 7 | `City` | `object` | `category` / `string` | 987 | **13** | 8 | Indian city of order: `Patna` (135), `Kolkata` (133), `Mumbai` (131), `Hyderabad` (125), `Delhi` (125), `Bengaluru` (122), `Gaya` (117), `Pune` (99), `NaN` (13). |
| 8 | `Product` | `object` | `category` / `string` | 1,000 | 0 | 6 | Product name: `Mobile` (184), `Book` (178), `Laptop` (170), `Chair` (159), `Shoes` (156), `Rice` (153). |
| 9 | `Category` | `object` | `category` / `string` | 1,000 | 0 | 5 | Product category: `Electronics` (354), `Education` (178), `Furniture` (159), `Fashion` (156), `Grocery` (153). |
| 10 | `Quantity` | `int64` | `int64` | 1,000 | 0 | 10 | Units purchased per order; integer range `1` to `10`, mean `5.435`, median `5.0`. |
| 11 | `Unit_Price` | `float64` | `float64` | 1,000 | 0 | 1,000 | Price per unit (INR scale); range `145.78` to `49,997.53`, mean `25,486.78`, median `25,398.74`. |
| 12 | `Total_Sales` | `float64` | `float64` | 1,000 | 0 | 1,000 | Line/order total; exact match to `Quantity * Unit_Price` (`max |diff| = 5.82e-11`). Range `437.34` to `493,677.50`, sum `139,399,439.65`. |

---

## 3. Column Relationships & Hierarchies
1. **Product → Category Hierarchy (Strict Many-to-One):**
   - `Electronics` → `Mobile` (184), `Laptop` (170)
   - `Education` → `Book` (178)
   - `Furniture` → `Chair` (159)
   - `Fashion` → `Shoes` (156)
   - `Grocery` → `Rice` (153)
2. **Calculated Financial Identity:**
   - `Total_Sales = Quantity × Unit_Price` holds across all 1,000 rows within floating-point precision (`< 0.01`).
3. **Entity Granularity (`Order_ID` vs. Transaction Row):**
   - Each row represents a single transaction record, with 991 unique `Order_ID`s appearing once and `ORD100050` appearing 9 times across unrelated customers (`CUST5523`, `CUST3194`, `CUST8467`, `CUST6467`, `CUST8225`, `CUST8859`, `CUST7824`, `CUST5585`, `CUST7188`) and distinct dates. Treating `ORD100050` as a multi-line single order without investigation would wrongly inflate order-level AOV; we will standardize a unique transaction key in Day 3.
4. **Customer Grain (`Customer_ID` vs. `Customer_Name`):**
   - `Customer_ID` is the canonical customer key (947 unique IDs). `Customer_Name` has a many-to-many relationship with `Customer_ID` (up to 3 names per ID, up to 8 IDs per name) and must not be used for grouping customers.

---

## 4. Initial Data Quality Flags (To Resolve in Days 2–3)
1. **Missing `Age` (20 rows / 2.0%)** — Needs statistical inspection (median/group imputation vs. flagging) and conversion from `float64`.
2. **Missing `City` (13 rows / 1.3%)** — Needs handling (e.g., `"Unknown"` category rather than dropping valid revenue rows).
3. **Non-Unique `Order_ID` (`ORD100050` × 9 rows)** — Needs careful preservation of valid transactions via a cleaned unique `Transaction_ID` / deduplicated key strategy documented in Day 3.
4. **`Order_Date` Stored as `object`** — Must be parsed to `datetime64[ns]`, with derived calendar features (`Year`, `Month`, `Month_Name`, `Quarter`, `Day_of_Week`).
