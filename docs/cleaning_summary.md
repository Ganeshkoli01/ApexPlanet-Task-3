# Day 3 — Data Cleaning & Preprocessing Summary

## 1. Objective
Transform the raw `Sales_Dataset` worksheet (`1,000` rows × `12` columns) into a validated, analysis-ready dataset (`data/processed/cleaned_dataset.csv`) while preserving 100% of legitimate revenue and maintaining full auditability via boolean flags.

---

## 2. Cleaning Actions & Observed Counts

| Step | Issue Identified | Action Taken | Records Affected | Justification |
| :--- | :--- | :--- | :---: | :--- |
| **1. Exact Duplicate Check** | Checked for identical full-row duplicates | Ran `df.duplicated()` check | **0** | No exact duplicate transactions existed in raw data. |
| **2. String Standardization** | Potential leading/trailing spaces or inconsistent casing | Stripped whitespace and applied Title Case to `Gender`, `City`, `Product`, `Category` | All 1,000 | Prevents silent category splits during grouping/filtering. |
| **3. Date Type Conversion** | `Order_Date` stored as `object` (text) | Parsed with `pd.to_datetime()` (`errors='coerce'`) | 1,000 (`0` invalid) | Enables time-series trends, cohort indexing, and RFM recency. |
| **4. Missing `Age` Imputation** | `Age` had `20` NaNs (`2.0%`), forcing `float64` dtype | Created `Age_Was_Missing` flag; imputed with median (`41`); cast to `int64` | **20** | Median resists skew; preserving flag keeps imputation transparent. |
| **5. Missing `City` Handling** | `City` had `13` NaNs (`1.3%`) | Created `City_Was_Missing` flag; imputed as `"Unknown"` | **13** | Avoids dropping ₹1.7M+ of valid orders while isolating unknown city impact. |
| **6. Reused `Order_ID` Resolution** | `ORD100050` appeared `9` times across 9 distinct customers, cities, and dates | Preserved `Original_Order_ID`, added `Is_Reused_Order_ID`, generated unique `Order_ID` suffixes (`ORD100050_1`–`ORD100050_9`) and sequential `Transaction_ID` (`TXN_0001`–`TXN_1000`) | **9** | Dropping or collapsing these 9 rows would erase valid orders from 9 different customers. |
| **7. Financial Integrity Validation** | Verified `Quantity > 0`, `Unit_Price > 0`, and `Total_Sales == Quantity × Unit_Price` | Checked bounds and arithmetic equality (`tol = 0.01`) | **0** discrepancies | Confirmed raw financial totals are 100% consistent. |
| **8. Outlier Detection (IQR)** | Right-skewed `Total_Sales` up to ₹493,677.50 | Computed 1.5 × IQR upper bound (**₹438,707.26**); flagged via `Is_Outlier_Sales` | **19** flagged | High-ticket Electronics/Furniture orders (e.g., 9–10 units at ₹45K+) are valid purchases, not data errors, so they are flagged rather than removed. |
| **9. Feature Engineering** | Needed calendar & segment dimensions for BI | Added `Year`, `Month`, `Month_Name`, `Year_Month`, `Quarter`, `Day_of_Week`, `Is_Weekend`, `Age_Group`, `City_Tier`, `Sales_Tier` | 1,000 (16 new cols) | Powers time trends, tier comparisons, and dashboard filters. |

---

## 3. Before vs. After Validation Summary
- **Rows:** `1,000` → `1,000` (`100%` preserved)
- **Columns:** `12` → `28`
- **Total Missing Values:** `33` (`20` Age + `13` City) → `0`
- **Unique `Order_ID` Count:** `992` → `1,000`
- **Total Revenue:** `₹139,399,439.65` → `₹139,399,439.65` (`₹0.00` variance)
- **Output Artifact:** [cleaned_dataset.csv](file:///d:/ApexPlanet-Task-3/data/processed/cleaned_dataset.csv)
