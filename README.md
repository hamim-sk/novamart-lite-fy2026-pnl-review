# NovaMart Lite — FY2026 P&L & Category Review

A self-directed Excel analytics case study built around a simulated Finance Director brief covering **FY2026 (Oct 2025 – Sep 2026)** profitability, category performance, return exposure, and discount effectiveness.

> **Scope:** Focused strictly on **Task 1** (Fiscal Quarterly & Monthly P&L) and **Task 2** (Category Margin, Returns & Discount Band Effectiveness).

---

## Repository Files

| File | Description |
| :--- | :--- |
| [`novamart_lite_fy2026_report.xlsx`](novamart_lite_fy2026_report.xlsx) | Full Excel workbook with Power Query cleaning steps, 11-table Power Pivot model, DAX measures, and PivotTable reports |
| [`findings_and_recommendations.pdf`](findings_and_recommendations.pdf) | 1-page executive summary memo answering the Finance Director brief |
| [`novamart_lite_tables.pdf`](novamart_lite_tables.pdf) | Browser-friendly 3-page PDF export of the P&L, Category, and Discount Band sheets |
| [`data_model.png`](data_model.png) | Power Pivot relational data model diagram |

---

## FY2026 Headline P&L

| Metric | FY2026 Actual (INR) | Margin / % of Net Revenue |
| :--- | ---: | ---: |
| **Gross Sales** | ₹64.66M | — |
| **Net Revenue** | ₹55.72M | 100.00% |
| **Gross Profit** | ₹12.81M | 23.00% |
| **Operating Expenses (Opex)** | ₹8.11M | 14.56% |
| **EBITDA** | ₹4.70M | 8.44% |
| **EBIT** | ₹3.81M | 6.84% |
| **Profit Before Tax (PBT)** | ₹3.18M | 5.70% |

---

## Key Findings

### 1. Q4 Profit Squeeze Driven by Returns & Opex
* **Q3 → Q4 drop:** Net Revenue held nearly flat (`₹12.78M` to `₹12.57M`), yet **EBITDA Margin fell from 9.49% to 5.98%** as Returns jumped **~64%** (`₹0.36M` to `₹0.59M`) and Opex rose from `₹1.91M` (`14.93%`) to `₹2.10M` (`16.73%`).
* **Fixed Opex drag across the year:** From Q1 to Q4, Net Revenue fell from `₹19.63M` to `₹12.57M`, while Opex declined far less (`₹2.47M` to `₹2.10M`), pushing Opex % from `12.56%` to `16.73%`.

### 2. Category Trade-Off: Rupee Profit vs. Margin & Returns
* **Electronics** generated the highest Gross Profit (**₹7.62M**) despite a below-average Gross Margin (**19.51%** vs. 22.99% category total) and accounted for **₹1.35M (~69%)** of total rupee returns.
* **Fashion** absorbed the highest average discount (**27.50%**) and return rate (**6.84%**) yet still delivered the highest Gross Margin (**43.34%**) thanks to low COGS (`56.66%`).
* **Appliances** stayed balanced (**₹2.17M** Gross Profit, **26.06%** Gross Margin, **10.45%** avg. discount, **1.80%** return rate).
* **Grocery** had minimal discounts (**3.58%**) and returns (**0.65%**) but remained constrained by **82.81%** COGS (**17.19%** Gross Margin).

### 3. Deeper Discounts Surrendered Margin Without Lifting Basket Size
* Across **Appliances** (`0% → 20%+`), **Electronics** (`0% → 10–20%`), and **Grocery** (`0% → 01–10%`), deeper discounts lowered pre-return margin while **average units per order line stayed flat** (`1.05→1.08`, `1.20→1.20`, and `2.71→2.70`).
* Only **Fashion** showed a unit lift (`1.31 → 1.60` units/line from `0%` to `20%+`), with **50.32%** of Fashion Net Sales coming from `20%+` discounts—requiring post-return evaluation given Fashion's **6.84%** return rate.
* *Analytical caveats:* Discount-band Margin % is calculated before returns (returns are not linked to discount bands in this schema). Tiny-volume bands are excluded from trend claims: Electronics `20%+` (`16` units) and Grocery `10–20%` (`54` units).

---

## Recommendations

1. **Rethink Discount Strategy:** Cap or A/B test reducing discounts above `10%` in Electronics and Appliances where markdowns erode margin without unit lift. In Fashion, test trimming `20%+` discounts and measure performance on post-return profit rather than units alone.
2. **Audit Q4 Returns & Opex:** Investigate the root cause of the Q3→Q4 returns spike (`₹0.36M → ₹0.59M`) and Opex increase (`₹2.10M`) on flat revenue, prioritizing return audits in **Electronics** (`₹1.35M` rupee leak) and **Fashion** (`6.84%` return rate).

---

## Data Model & Cleaning Decisions

![Power Pivot Data Model](data_model.png)

* **11-Table Power Pivot Schema:** 4 fact tables (`sales`, `returns`, `gl_expenses`, `targets_wide`) connected to 7 shared dimensions (`dim_customer`, `dim_product`, `dim_store`, `dim_date`, `dim_month`, `dim_region`, `dim_category`).
* **Clean Revenue Logic:** Excluded cancelled orders and duplicate records (`40` in sales, `3` in returns) so revenue reflects retained sales.
* **Unmapped SKU Reconciliation:** Identified `3` unmapped SKUs worth **₹2,757** in Net Revenue (`0.004%` of Gross Sales) with missing unit cost; kept them in the Total P&L with a documented variance note rather than deleting them blindly.
* **Source Standardization:** Reconciled mixed date formats (`dd/mm/yyyy` in sales/returns vs. `mm/dd/yyyy` in GL exports) and preserved raw `quantity` alongside `quantity_clean` for auditability.
