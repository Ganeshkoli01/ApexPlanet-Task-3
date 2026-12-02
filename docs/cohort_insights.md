# Day 6 — Customer Cohort & Retention Insights

## 1. Methodology
- **Customer Key:** `Customer_ID` (`947` unique customers). `Customer_Name` was excluded due to many-to-many collisions.
- **Acquisition Cohort (`Cohort_Month`):** Month of each customer's earliest `Order_Date`.
- **Cohort Index:** Months elapsed since acquisition (`0 = Acquisition Month`, `1 = +1 Month`, ..., `11 = +11 Months`).
- **Unobserved Future Months:** Properly masked as `NaN` (rather than `0%`) so late-2025 cohorts aren't misread as zero-retention in future months.

---

## 2. Key Retention Patterns Observed
1. **Severe Post-Acquisition Drop-Off:**
   - Every cohort starts at `100.0%` in `Month 0`, followed by `0.00%` to `2.63%` active retention in `Month 1` (highest Month-1 retention occurred in **October 2025** at `2.63%`, followed by **January 2025** at `1.32%` and **May 2025** at `1.20%`).
2. **Delayed / Episodic Repeat Behavior:**
   - Repeat orders do not cluster purely in Month 1; instead, small pockets appear 3–9 months later:
     - **March 2025 cohort** reached **4.49%** retention in `Month 9` (December 2025 festive peak) and `2.25%` in `Month 7`.
     - **January 2025 cohort** recorded `2.63%` in `Month 5`, `Month 10`, and `Month 11`.
     - **April 2025** (`2.60%` in `Month 5`), **June 2025** (`2.53%` in `Month 4`), and **July 2025** (`2.50%` in `Month 2`) also show multi-month lag before second purchases.
3. **Gross Customer Lifetime Value (Observed Window):**
   - Because repeat purchasing is limited to `52` customers (`5.49%`), average cumulative gross revenue per customer by cohort closely tracks single-order AOV (~`₹116K–₹164K`), with early cohorts (Q1 2025) accumulating slightly more repeat orders over a longer observation horizon.

---

## 3. Strategic Takeaways
- **Lack of Lifecycle Onboarding:** With 97%+ of each monthly cohort inactive by Month 1, the business lacks automated post-purchase engagement (e.g., 30-day replenishment reminders, cross-category coupons).
- **Festive Re-Activation Works:** The March 2025 cohort's `4.49%` spike in Month 9 (`December 2025`) proves dormant buyers can be reactivated during seasonal campaigns.

*(Deliverables: [cohort_retention.csv](file:///d:/ApexPlanet-Task-3/data/exports/cohort_retention.csv), [cohort_heatmap.html](file:///d:/ApexPlanet-Task-3/visualizations/cohort_heatmap.html))*
