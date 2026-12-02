# Day 7 — Customer Segmentation (RFM & K-Means) Insights

## 1. RFM Methodology
- **Snapshot Date:** `2026-01-02` (`max(Order_Date) + 1 day`)
- **Recency (`R`):** Days since customer's last purchase (scored `1–5`, where `5` = most recent).
- **Frequency (`F`):** Unique orders placed (`1` order → score `1`, `2` orders → score `4`, `3+` orders → score `5` to avoid quantile collision on skewed 1-order buyers).
- **Monetary (`M`):** Cumulative spend per `Customer_ID` (quintile scored `1–5`).
- **K-Means Validation:** 4-cluster K-Means on standardized `(Recency, Frequency, log1p(Monetary))` achieved **Silhouette Score = `0.4336`** (`inertia = 733.16`), confirming clear natural separation between recent/dormant and high/low-spend buyers.

---

## 2. Segment Breakdown (Observed Results)

| RFM Segment | Customers | Customer Share | Total Revenue (₹) | Revenue Share | Avg Recency (Days) | Avg Frequency | Avg Monetary (₹) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **At-Risk / Dormant** | 218 | 23.02% | 44,885,460.60 | **32.20%** | 290.1 | 1.00 | 205,896.61 |
| **Promising / Regular** | 283 | 29.88% | 36,383,634.73 | 26.10% | 124.7 | 1.00 | 128,564.08 |
| **Big-Ticket Recent** | 135 | 14.26% | 34,129,894.83 | 24.48% | 68.9 | 1.00 | 252,814.04 |
| **High-Value Champions** | 36 | 3.80% | 12,642,185.60 | 9.07% | 78.1 | 2.03 | **351,171.82** |
| **Low-Spend Inactive** | 259 | 27.35% | 7,826,647.95 | 5.61% | 216.6 | 1.00 | 30,218.72 |
| **Loyal / Repeat Buyers** | 16 | 1.69% | 3,531,615.94 | 2.53% | 160.8 | 2.00 | 220,726.00 |

---

## 3. Business Importance & Action Plan by Segment
1. **High-Value Champions (`36` customers | `₹12.64M`):** Top `3.8%` of customers driving `9.07%` of revenue (`₹351K` avg LTV). Protect with VIP loyalty perks, priority support, and early access.
2. **At-Risk / Dormant (`218` customers | `₹44.89M`):** Highest historical revenue share (**32.20%**) from big spenders (`₹205.9K` avg) who last purchased ~9.5 months ago. **Highest-ROI win-back target** via targeted reactivation vouchers.
3. **Big-Ticket Recent (`135` customers | `₹34.13M`):** Purchased recently (`68.9` days avg) at high order values (`₹252.8K`). Converting just 20% of this cohort into repeat buyers generates `~₹6.8M` in quick incremental sales.
4. **Promising / Regular (`283` customers | `₹36.38M`):** Largest active mid-tier segment (`29.88%` of customers). Nurture via cross-category bundles (`Electronics` + `Education` / `Fashion`).
5. **Loyal / Repeat Buyers (`16` customers | `₹3.53M`):** Proven repeat buyers (`2.0` orders) with moderate spend; upsell higher-unit bundles.
6. **Low-Spend Inactive (`259` customers | `₹7.83M`):** `27.35%` of customers generating only `5.61%` of revenue (`₹30.2K` avg). Re-engage only through low-cost automated email/SMS campaigns.

*(Deliverables: [customer_segments.csv](file:///d:/ApexPlanet-Task-3/data/exports/customer_segments.csv), [segmentation_visualizations](file:///d:/ApexPlanet-Task-3/segmentation_visualizations))*
