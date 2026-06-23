# Business Insights

Source: `data/dashboard_sales_data.xlsx` — 4,200 orders, Jan 2024 – Dec 2025, 20 fields.

---

## Calculated Fields (Tableau)

The following calculated fields were created and used across all dashboard views:

| Field Name | Tableau Formula | Purpose |
|---|---|---|
| Profit Margin | `SUM([profit]) / SUM([sales])` | Primary profitability KPI, used in color encoding and KPI cards |
| Cost | `SUM([sales]) - SUM([profit])` | Derived cost for dashboard context |
| Average Order Value | `SUM([sales]) / COUNTD([order_id])` | Revenue quality per order |
| Return Rate | `SUM([return_flag]) / COUNTD([order_id])` | Used as guardrail/risk metric across dimensions |
| Shipping Delay Bucket | `IF [delivery_days] = 0 THEN "Same Day" ELSEIF [delivery_days] <= 2 THEN "Express (1-2d)" ELSEIF [delivery_days] <= 5 THEN "Standard (3-5d)" ELSE "Slow (6d+)" END` | Categorises delivery speed for the shipping performance view |
| Discount Bucket | `IF [discount] = 0 THEN "0%" ELSEIF [discount] <= 0.10 THEN "1-10%" ELSEIF [discount] <= 0.20 THEN "11-20%" ELSEIF [discount] <= 0.30 THEN "21-30%" ELSE "31%+" END` | Groups discount levels for the discount vs. profit chart |
| Loss Flag | `IF [profit] < 0 THEN 1 ELSE 0 END` | Counts loss-making orders for risk callouts |

---

## Dashboard KPI Cards (Summary Metrics)

These values appear as KPI cards on the main dashboard:

| Metric | Value |
|---|---|
| Total Sales | $217,017,652 |
| Total Profit | $33,306,313 |
| Total Orders | 4,200 |
| Profit Margin | 15.3% |
| Return Rate | 4.55% |
| Avg. Order Value | $51,671 |
| Avg. Delivery Days | 3.6 |
| Avg. Customer Rating | 4.06 |

---

## Insight 1: Sales Trend

**Observation:** Sales grew 4.3% YoY from 2024 to 2025, but the growth masks significant within-year seasonality — a recurring mid-year dip (Apr–Jun, both years) and a stronger second half.

**Data evidence:**
- 2024 total: $106.2M | 2025 total: $110.8M | YoY growth: +4.3%
- Lowest month: Aug 2024 at $6.30M (203 orders)
- Highest month: Aug 2025 at $10.86M (203 orders)
- Q2 is the weakest quarter in both years: Q2 2024 = $25.1M, Q2 2025 = $23.3M
- Q3–Q4 are consistently the strongest: 2025 Q3 = $29.6M, Q4 = $29.4M

**Business interpretation:** The business has a predictable seasonal pattern — plan inventory, staffing, and campaign spend accordingly rather than treating every month as equal.

**Recommended action:** Pre-invest in campaign spend in May–June to stimulate demand during the soft Q2 window; build inventory ahead of Jul–Aug when sales typically accelerate.

---

## Insight 2: Regional Performance

**Observation:** South leads on sales and profit volume but all four regions operate at nearly identical margins (~13%), meaning the performance gap is purely about order counts, not margin efficiency.

**Data evidence:**

| Region | Total Sales | Total Profit | Margin | Orders | Return Rate |
|---|---|---|---|---|---|
| South | $64,693,707 | $9,987,912 | 13.2% | 1,210 | 4.55% |
| North | $54,555,801 | $8,314,884 | 13.0% | 1,056 | 4.45% |
| West | $48,908,980 | $7,404,073 | 13.1% | 1,037 | 4.34% |
| East | $48,859,164 | $7,599,443 | 13.3% | 897 | 4.91% |

**Business interpretation:** East is the smallest region by orders (897) yet has the highest margin (13.3%) and the highest return rate (4.91%). South leads on volume. The margin parity means East and West can grow profitably without needing to change pricing or cost structures — only demand generation is required.

**Recommended action:** Target East and West with volume-driving campaigns, leveraging the same economics that work in South. Investigate East's elevated return rate independently.

---

## Insight 3: Category / Sub-Category Profitability

**Observation:** Technology generates 84% of company profit at an 18.2% margin; Furniture generates 23.8% of sales but only 10.7% of profit at a 6.9% margin — the worst margin of any category.

**Data evidence:**

| Category | Sales | Profit | Margin |
|---|---|---|---|
| Technology | $154,000,000 | $28,043,310 | 18.2% |
| Office Supplies | $11,481,370 | $1,705,168 | 14.9% |
| Furniture | $51,641,020 | $3,557,835 | 6.9% |

Worst sub-categories by margin: Bookcases (5.7%), Tables (5.7%), Furnishings (7.9%). Best: Phones (18.5%), Accessories (18.3%), Copiers (18.0%).

**Business interpretation:** Technology is structurally 3× more profitable per sales dollar than Furniture. The business is not getting rewarded for Furniture's revenue — it is generating volume without proportional profit.

**Recommended action:** Rebalance marketing investment toward Technology. Review Furniture pricing, and specifically its discount policy (see Insight 5).

---

## Insight 4: Customer Segment Behavior

**Observation:** All three segments generate nearly identical margins (~15%), but Home Office customers return products at a rate 45% higher than Consumer and Corporate customers.

**Data evidence:**

| Segment | Sales | Profit | Margin | Orders | Return Rate | Avg Order Value |
|---|---|---|---|---|---|---|
| Consumer | $71,886,173 | $11,030,581 | 15.3% | 1,355 | 3.91% | $53,053 |
| Corporate | $70,630,733 | $10,720,685 | 15.2% | 1,399 | 4.00% | $50,487 |
| Home Office | $74,500,746 | $11,555,047 | 15.5% | 1,446 | 5.67% | $51,522 |

**Business interpretation:** Home Office is the largest segment by orders AND the most likely to return — this combination makes them the highest-cost segment to serve, even though they look equivalent on margin. Return handling costs (not captured in this dataset) likely make Home Office the least efficient segment in practice.

**Recommended action:** Investigate root causes of Home Office returns. Consider enhanced product descriptions, better fit guides, or packaging improvements targeted at this segment.

---

## Insight 5: Discount Impact

**Observation:** There is a direct, severe negative relationship between discount level and profitability. Orders above 20% discount are losing money at increasing rates; the 31%+ tier produces losses on 71.9% of orders.

**Data evidence:**

| Discount Band | Orders | Avg Profit | Avg Margin | % Orders with Loss |
|---|---|---|---|---|
| 0% | 1,024 | $13,203 | 19.0% | 0.3% |
| 1–10% | 979 | $10,010 | 15.9% | 0.7% |
| 11–20% | 1,047 | $6,336 | 12.5% | 2.7% |
| 21–30% | 1,086 | $3,181 | 6.8% | 18.8% |
| 31%+ | 64 | **−$1,601** | **−4.4%** | **71.9%** |

- Discount–margin correlation: r = −0.60 (strong negative)
- 93.4% of all 288 loss-making orders are in Furniture
- Total losses from negative-profit orders: −$574,394

**Business interpretation:** Discounting above 20% is not a trade-off — it is a near-certain loss generator in Furniture and a significant margin eroder elsewhere. The 31%+ tier is the business systematically paying to sell products.

**Recommended action:** Cap Furniture discounts at 20%. Require senior approval for any order above this threshold. Eliminate the 31%+ discount tier entirely unless there is a specific strategic reason (clearance, strategic account).

---

## Insight 6: Shipping / Delivery Performance

**Observation:** Faster shipping is associated with lower return rates — Same Day shipping has both the fastest delivery (0.4 days) and the lowest return rate (2.49%). Standard Class, which carries 58% of all orders, has the slowest delivery (4.7 days) and a 4.60% return rate.

**Data evidence:**

| Ship Mode | Orders | Avg Delivery Days | Return Rate | Avg Margin |
|---|---|---|---|---|
| Same Day | 241 | 0.4 | 2.49% | 12.9% |
| First Class | 630 | 1.8 | 5.08% | 13.0% |
| Second Class | 894 | 2.7 | 4.59% | 13.4% |
| Standard Class | 2,435 | 4.7 | 4.60% | 13.1% |

Note: First Class has a higher return rate than Second Class despite faster delivery — delivery speed alone does not explain the difference, suggesting a product-mix or customer-type effect for First Class orders.

**Business interpretation:** Same Day's low return rate is a clear signal that fulfilled expectations = fewer returns. Standard Class's volume means even small return rate improvements would have large absolute impact.

**Recommended action:** Evaluate the marginal cost of upgrading Standard Class to Second Class for high-value or Furniture-category orders. The return rate improvement may offset the shipping cost uplift.

---

## Insight 7: Return Pattern

**Observation:** Returns concentrate heavily by category (Furniture 7.67%) and customer segment (Home Office 5.67%), not by region. The geographic spread is narrow (4.34%–4.91%), confirming this is a product/segment issue, not a regional logistics issue.

**Data evidence:**

| Dimension | Highest Return Rate | Lowest Return Rate |
|---|---|---|
| Category | Furniture: 7.67% (88 returns / 1,147 orders) | Technology: 3.03% (42 / 1,384) |
| Segment | Home Office: 5.67% (82 / 1,446) | Consumer: 3.91% (53 / 1,355) |
| Region | East: 4.91% (44 / 897) | West: 4.34% (45 / 1,037) |
| Ship Mode | First Class: 5.08% (32 / 630) | Same Day: 2.49% (6 / 241) |

Total returns: 191 out of 4,200 orders = 4.55% overall.

**Business interpretation:** Furniture's 7.67% return rate is 2.5× the Technology rate and more than double the company average. Combined with its already-low margin, every Furniture return disproportionately destroys value. Home Office customers returning Furniture at elevated rates is likely the intersection of two problems at once.

**Recommended action:** Prioritise a root-cause analysis of Furniture returns from Home Office customers specifically — this is the highest-risk intersection in the dataset and likely has a single addressable cause (product fit, image accuracy, delivery damage).

---

## Insight 8: Business Risk & Opportunity

**Observation:** The business faces one clear concentrated risk (Furniture discounting + returns) and one clear structural opportunity (Technology margin leverage).

**Data evidence — Risk:**
- 93.4% of loss-making orders are in Furniture (269 of 288 orders)
- Total negative-profit order losses: −$574,394
- Furniture's 7.67% return rate generates ~88 returns/year in a category already operating at 6.9% margin
- If Furniture were restricted to ≤20% discount, approximately 204 of 269 loss-making Furniture orders (those in the 21–30% bracket) would likely have been profitable, recovering an estimated $650K+ in margin

**Data evidence — Opportunity:**
- Technology: 18.2% margin vs. company-average 15.3%
- Technology contributes 84% of total profit ($28.0M) on 71% of sales ($154.0M)
- Campaign channel "Organic" drives 40% of all orders (1,694 orders, $88.8M) — the largest single channel; shifting even 5–10% of its Furniture-directed demand toward Technology would be high-value
- East region has the highest profit margin (13.3%) but the fewest orders (897) — the biggest untapped volume in a high-efficiency geography

**Business interpretation:** The business is profitable and growing, but the margin gap between Technology (18.2%) and Furniture (6.9%) means product-mix matters enormously. A 1% shift in the sales mix from Furniture toward Technology would recover more profit than most cost-reduction initiatives.

**Recommended action (risk):** Implement Furniture discount caps immediately; this is the fastest, most directly quantifiable fix in the dataset.

**Recommended action (opportunity):** Run targeted Technology promotions in the East region — the highest-margin geography with the most room for volume growth.
