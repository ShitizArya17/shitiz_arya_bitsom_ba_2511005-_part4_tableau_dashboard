# Dashboard Story

## Executive Summary

The retail business generated **$217.0M in total sales and $33.3M in total profit** across 4,200 orders from January 2024 to December 2025, at an overall profit margin of **15.3%**. Sales grew 4.3% year-over-year ($106.2M in 2024 → $110.8M in 2025), and the business is profitable across all regions, categories, and customer segments. However, two structural problems are quietly eroding a disproportionate amount of that profit: **aggressive discounting in the Furniture category** and **a persistently high return rate from Home Office customers**. Addressing these two issues represents the highest-leverage opportunity visible in this dataset.

---

## What Is Performing Well

**Technology is the engine of this business.** It contributes just 71% of total sales but generates 84% of total profit ($28.0M of $33.3M) at an 18.2% average margin — the highest of any category. Within Technology, all four sub-categories (Copiers, Accessories, Phones, Machines) perform consistently well, with margins ranging from 18.0% to 18.5%. Even at a 20–30% discount, Technology orders still average a 12.1% margin, which means the category can sustain moderate discounting without turning loss-making.

**South is the top-performing region** with $64.7M in sales and $10.0M in profit, and the margin gap between regions is narrow (~13% across all four), which means the performance hierarchy is driven by order volume, not structural cost differences. This is encouraging — it implies the lower-volume regions (East, $48.9M; West, $48.9M) could reach South's level through market penetration rather than requiring margin engineering.

**Same Day shipping has the highest customer quality profile** — the lowest return rate of any ship mode (2.49%) and broadly comparable margins to other modes. While it handles only 241 orders (5.7% of total volume), its return rate is less than half the company average (4.55%), suggesting that customers who pay for speed are both more satisfied and more committed.

**YoY growth is broadening.** Furniture grew 14.2% year-over-year (the fastest of any category), Office Supplies grew 9.1%, and even Technology — already the dominant category — grew 0.8%. All three categories expanded, meaning the 4.3% overall growth is not top-heavy.

---

## What Is Underperforming

**Furniture is the weak link.** It accounts for 23.8% of total sales ($51.6M) but only 10.7% of total profit ($3.6M), at a margin of just 6.9%. Bookcases (5.7% margin) and Tables (5.7% margin) are the weakest sub-categories in the entire business. This alone would be a concern — but Furniture is also the category with the highest return rate (7.67%, more than double the company average of 4.55%) and the heaviest concentration of loss-making orders.

**The discount strategy is deeply damaging, almost entirely in Furniture.** Of 288 loss-making orders in the entire dataset, **269 are Furniture** (93.4%). The pattern by discount level is stark: at 21–30% discount, 18.8% of Furniture orders lose money and the average margin collapses to –0.5%. At 31%+ discount, the average Furniture order is a loss of $1,601 and 71.9% of those orders are unprofitable. Total losses from negative-profit orders across the full dataset are –$574,394 — almost entirely avoidable if discounts above 20% in Furniture were restricted.

**Home Office customers return products at a 5.67% rate** — 45% above the company average and noticeably above Consumer (3.91%) and Corporate (4.00%) customers. Returns generate handling costs, reverse logistics expense, and re-inventory or write-off costs that are not captured in the profit figure visible in this dataset — meaning the true cost of the Home Office return problem is likely larger than the numbers alone suggest.

---

## What Risks Are Visible

**Discount governance is the most immediate risk.** The 31%+ discount tier is effectively a guarantee of loss on the average order, and it produced 64 such orders in this dataset. Without active controls (e.g., manager approval for >20% discount, cap at 30%), the revenue from these orders actually increases reported sales while destroying profitability — a metric that can look positive at the sales level while the margin deteriorates underneath.

**Furniture is simultaneously the highest-growth and highest-risk category.** Its 14.2% YoY growth is encouraging, but if that growth is coming partly from increased discounting (which drives volume at the cost of margin), the business may be scaling into losses in its second-largest category by revenue. A YoY comparison of discount levels in Furniture (2024 vs. 2025) would clarify whether this is happening.

**Standard Class is carrying too much weight at too low a quality.** It handles 2,435 orders (58% of all orders) at an average delivery of 4.7 days — the slowest mode. Its return rate (4.60%) is in line with the company average, but at this scale, even a modest improvement in return rate (say, shifting 1 percentage point toward Standard Class's Second Class equivalent) would eliminate ~24 returns per year. Given that returns cluster in Standard Class by volume, this is the ship mode where return-reduction initiatives would have the largest absolute impact.

---

## What Opportunities Are Visible

**Reallocation of marketing/campaign spend toward Technology** — the highest-margin category at 18.2% — would improve the profit mix even without growing total sales volume. Organic channel is already the dominant source ($88.8M sales, 1,694 orders), but its Technology share relative to Furniture could be examined to see if promotional messaging is inadvertently driving lower-margin category demand.

**Winning Home Office customers back through a better returns experience** could reduce churn and improve per-customer profitability. If the 5.67% return rate is driven by product-fit issues or delivery damage rather than purchase regret, targeted interventions (better product descriptions, protective packaging) might have a fast ROI.

**East and West regions have the same margin as South (~13%) but significantly fewer orders** (897 and 1,037 vs. 1,210 for South). The margin economics are already right — the opportunity is purely about volume. A targeted regional campaign in East or West could generate incremental sales at the same profitability as the current South business.

---

## Recommended Business Actions

1. **Cap or require manager approval for Furniture discounts above 20%.** This single action would eliminate the majority of the 288 loss-making orders and recover most of the $574K in losses, with minimal impact on Technology or Office Supplies (which remain profitable even at higher discount levels).

2. **Investigate and address Home Office return drivers.** Commission a qualitative review of the most common Home Office return reasons — whether it is product mismatch, delivery damage, or expectation gaps — and implement the most cost-effective fix.

3. **Run a targeted volume-growth campaign in East and West regions.** Both regions already operate at company-average margins; the gap vs. South is purely about order count. A well-targeted campaign replicating what works in South could close the gap without requiring any pricing or margin compromise.

4. **Shift a portion of Standard Class volume toward Second Class.** The marginal cost difference may be partially recovered through reduced return-handling costs, given that Standard Class handles the largest absolute number of returns.

---

## Limitations of the Dashboard

- **Cost data is derived** (`Cost = Sales − Profit`) — it does not reflect actual operational costs such as logistics, labour, returns handling, or overhead. The profit figure in this dataset is a gross margin proxy, not net operating profit.
- **Campaign channel is missing for 24 orders** (flagged as Unknown/null in the data). This limits the completeness of campaign-channel analysis, particularly for channels with smaller order volumes like Referral (392 orders).
- **Customer rating is missing for 32 orders** (0.76% of dataset) — this was not imputed, so averages shown are based on the non-null subset.
- **The return_flag is binary (0/1)** — it does not capture partial returns, the time lag between purchase and return, or the financial value of individual returned orders. The return rate therefore understates the financial impact of returns in high-value categories (Technology).
- **No cost-of-customer-acquisition data is available** — the campaign channel analysis shows which channels generate the most orders and sales, but cannot determine which channels have the best ROI after acquisition costs are factored in.

---

## Suggested Next Analysis

1. **Discount policy A/B test for Furniture:** Restrict heavy discounts for a sample of stores/periods and measure the effect on sales volume vs. profitability — to quantify the volume trade-off of a discount cap.
2. **Home Office return reason analysis:** Match return flags to customer service notes to identify whether the 5.67% return rate has a common root cause.
3. **Regional penetration deep-dive:** Identify the top-performing cities within South and check whether those city-level characteristics (e.g., demographics, campaign mix) can be replicated in East and West.
4. **Technology vs. Furniture campaign channel split:** Determine what share of each channel's orders fall into each category — to check whether any channel is disproportionately driving Furniture over Technology demand.
