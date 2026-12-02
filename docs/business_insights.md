# Day 8 — Business Performance & Deep-Dive Strategic Insights

## 1. Category & Product Hierarchy Insights
- **Top-Performing Category:** `Electronics` (`₹50,778,581.70`, `36.43%` of revenue, `354` orders, `1,978` units), powered by two balanced flagship products: `Laptop` (`₹25.44M`, highest AOV `₹149,664.76`) and `Mobile` (`₹25.34M`, highest order volume `184` orders).
- **Lowest-Performing Category:** `Fashion` (`Shoes`) generated `₹19,835,895.79` (`14.23%` of revenue, `156` orders, `799` units, lowest AOV `₹127,153.18`).
- **Second-Best Category:** `Education` (`Book`) delivered `₹25,031,689.40` (`17.96%`, `178` orders), outperforming `Grocery` (`₹22.23M`), `Furniture` (`₹21.52M`), and `Fashion` (`₹19.84M`).

---

## 2. Geographic & Tier Performance
- **Tier-2 Outperformance in Patna:** `Patna` leads all 8 cities in revenue (**₹19,285,966.89**, `135` orders, AOV `₹142,859.01`), proving strong Tier-2 demand.
- **Tier-2 Lag in Gaya:** `Gaya` ranks lowest among known cities (`₹14,380,859.39`, `117` orders, AOV `₹122,913.33`) — a **₹4.91M gap** vs. Patna despite geographic proximity, indicating distribution or marketing penetration gaps.
- **High-AOV Metro Hub:** `Bengaluru` records the highest AOV (`₹153,881.76`, `₹18.77M` across `122` orders), while `Pune` combines strong AOV (`₹146,597.74`) with low volume (`99` orders), marking Pune as an under-penetrated high-spending market.
- **Data Governance Action:** `13` orders (`₹1.54M`) lack city metadata (`Unknown`), requiring mandatory address validation at checkout.

---

## 3. Statistical Hypothesis Validation
Non-parametric tests across `1,000` transactions confirm:
- **Category vs. Order Value:** Kruskal-Wallis `H = 2.0066, p = 0.7345` (Not significant)
- **City vs. Order Value:** Kruskal-Wallis `H = 5.9301, p = 0.5479` (Not significant)
- **Gender vs. Order Value:** Mann-Whitney `U = 127,014.0, p = 0.6496` (Not significant)
- **Age vs. Order Value:** Pearson `r = 0.0013, p = 0.9674` (Not significant)

**Critical Analytical Implication:** Order ticket size (`Total_Sales`) does **not** vary meaningfully by age, gender, city, or category. Therefore, revenue growth levers are **order volume, SKU expansion, and customer repeat frequency** rather than demographic price discrimination.

---

## 4. Revenue Opportunities & Recommendations
1. **Launch 30-Day Second-Order Conversion Program (Target: `Big-Ticket Recent` — 135 customers):** Offer a time-bound cross-sell incentive (e.g., `Laptop`/`Mobile` buyers nudged toward `Education`/`Furniture`/`Fashion`) within 30–60 days of first purchase.
2. **Execute Win-Back Campaign for `At-Risk / Dormant` (`218` customers | `₹44.89M` historical spend):** Reactivating even 10% (`~22` customers) at their historical AOV (`₹205.9K`) yields **~₹4.5M** in recovered revenue.
3. **Scale Pune & Gaya Acquisition:** Replicate Patna's volume playbook in Gaya and capitalize on Pune's high AOV (`₹146.6K`) via targeted regional campaigns.
4. **Smooth Q3 Seasonality Slump (`Aug–Sep`):** Introduce mid-year Q3 promotions to counter the August (`₹9.45M`) and September (`₹9.18M`) revenue trough ahead of the Q4 festive rebound (`+36.18%` in October, peak `98` orders in December).
5. **Expand SKU Depth in Fashion & Furniture:** `Electronics` leads primarily because it offers 2 SKUs (`Mobile`, `Laptop`) instead of 1; adding complementary SKUs in `Fashion` (`Shoes` → Apparel/Accessories) and `Furniture` (`Chair` → Desks/Storage) can unlock multi-item baskets.

*(Deliverables: [07_deep_dive_analysis.ipynb](file:///d:/ApexPlanet-Task-3/notebooks/07_deep_dive_analysis.ipynb), [advanced_visualizations](file:///d:/ApexPlanet-Task-3/advanced_visualizations))*
