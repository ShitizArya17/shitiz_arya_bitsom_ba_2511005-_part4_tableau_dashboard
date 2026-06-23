# Chart Selection Justification

## Overview
Every chart in the dashboard was selected to answer a specific business question. This document explains the reasoning behind each choice, including what field drives the visual encoding and what mistakes were deliberately avoided.

---

## Chart 1: Monthly Sales & Profit Trend (Dual-Axis Line Chart)

**Business question:** How are sales and profit moving over time? Are they tracking together?

**Why this chart type:** A line chart is the standard for showing change over time — the visual slope makes rising and falling periods immediately readable. A dual axis was added for profit so the two lines can be compared without either overwhelming the other. Both measures use the same x-axis (month), making the relationship between them obvious.

**Fields used:**
- X-axis: `order_date` (continuous, truncated to Month)
- Left Y-axis: `SUM(Sales)` — blue line
- Right Y-axis: `SUM(Profit)` — orange/green line
- Color: encodes the two measures (Sales vs Profit) for easy reading

**Design principle applied:** Lines for temporal data; minimal gridlines; reference line added for overall average sales to help contextualise the peaks (Sep 2024, Aug–Nov 2025) and troughs (Aug 2024, Apr–Jun 2025).

**Mistake avoided:** Did not use a bar chart here — bars make it harder to read trends than lines when there are 24 data points. Did not use area charts, which would have overstated the visual impression of magnitude.

---

## Chart 2: Regional Performance (Filled Map + Bar)

**Business question:** Which regions generate the most sales and profit? Is there a geographic concentration of performance?

**Why this chart type:** A filled map (choropleth) makes geographic variation immediately intuitive — the viewer sees *where* performance is concentrated without reading a table. A companion bar chart (sorted descending by sales) gives precise values the map cannot.

**Fields used (Map):**
- Geographic role: `region` (North, South, East, West)
- Color: `SUM(Sales)` — sequential blue scale (darker = higher)
- Tooltip: Sales, Profit, Margin, Orders, Return Rate

**Fields used (Bar):**
- Rows: `region` (sorted by SUM(Sales) descending)
- Columns: `SUM(Sales)` and `SUM(Profit)` on a shared axis
- Color: Measure Names

**Design principle applied:** Sequential single-hue color scale for the map (not diverging, since all regions are profitable — diverging would imply negative territory). Bar chart sorted largest-to-smallest so the eye reads the ranking without counting.

**Mistake avoided:** Did not use a pie chart — four regions would produce four slices that are nearly equal in size and practically impossible to read accurately.

---

## Chart 3: Category & Sub-Category Profitability (Treemap + Highlight Table)

**Business question:** Which categories and sub-categories drive profit, and where is margin being eroded?

**Why this chart type:** A treemap encodes two dimensions simultaneously — tile size shows sales volume and tile color shows profit margin — making it easy to spot large-revenue, low-margin cells (the danger zone). A highlight table accompanies it to give the precise margin percentage per sub-category.

**Fields used (Treemap):**
- Size: `SUM(Sales)` — larger tiles = more revenue
- Color: `AVG(Profit Margin)` — diverging scale (red = low/negative margin, blue = high margin)
- Label: Sub-category name + margin %
- Drill-down: Category > Sub-category hierarchy

**Fields used (Highlight Table):**
- Rows: `category`, `sub_category`
- Columns: `SUM(Sales)`, `SUM(Profit)`, `AVG(Profit Margin)`
- Color: `AVG(Profit Margin)` — same diverging scale
- Sorted by Profit Margin ascending (worst at top)

**Design principle applied:** Diverging color scale so the viewer's eye is drawn to red (low-margin) cells. Sorted so the most at-risk sub-categories appear first.

**Mistake avoided:** Did not use a stacked bar — it is hard to compare inner segments. Did not use a pie chart — 13 sub-categories would produce unreadable slices.

---

## Chart 4: Customer Segment Performance (Side-by-Side Bars + KPI callouts)

**Business question:** Which customer segment drives the most value? Do segments differ on profitability or risk (returns)?

**Why this chart type:** A grouped (side-by-side) bar chart makes it easy to compare segments across multiple measures simultaneously — Sales, Profit, Return Rate — in a single view without flipping between charts.

**Fields used:**
- X-axis: `customer_segment` (Consumer, Corporate, Home Office)
- Y-axis: `SUM(Sales)`, `SUM(Profit)`, `AVG(Return Rate)` — on separate bars
- Color: Measure Names (3 distinct hues)
- Reference line: company-average return rate (4.55%)

**Design principle applied:** Added a reference line for return rate so the viewer can immediately see Home Office is above average without reading exact values. Consistent color coding matches the return rate color used in Chart 7.

**Mistake avoided:** Did not use a stacked bar here — stacking sales and profit of similar magnitudes makes comparison by segment harder, not easier.

---

## Chart 5: Shipping Performance (Bar Chart + Scatter)

**Business question:** How does ship mode affect delivery speed, and does faster delivery reduce returns?

**Why this chart type:** A bar chart for average delivery days by ship mode gives an immediate speed comparison. A companion scatter plot (delivery days vs. return rate) shows whether the relationship between speed and returns is linear or if there are anomalies (e.g., First Class having a higher return rate than expected given its speed).

**Fields used (Bar):**
- Rows: `ship_mode` (sorted by avg delivery days ascending)
- Columns: `AVG(Delivery Days)` and `AVG(Return Rate)` — dual axis
- Color: ship mode

**Fields used (Scatter companion):**
- X-axis: `AVG(Delivery Days)`
- Y-axis: `AVG(Return Rate)` (using `Return Rate` calculated field)
- Detail: `ship_mode`
- Size: `COUNTD(order_id)` — larger circles = more orders

**Calculated field used:** `Shipping Delay Bucket` — categorises delivery days into: Same Day (0), Express (1–2), Standard (3–5), Slow (6+).

**Design principle applied:** Circle size encodes order volume so that the viewer can see Standard Class's dominance without it being just a point on a scatter.

**Mistake avoided:** Did not use a line chart — ship mode is a categorical variable with no inherent ordering, so lines would imply a continuous relationship that doesn't exist.

---

## Chart 6: Discount vs Profit (Bar + Scatter Overlay)

**Business question:** Does discounting help or hurt profitability, and at what threshold does it become destructive?

**Why this chart type:** A bar chart grouped by discount bucket shows average profit margin per band — the staircase downward pattern makes the deteriorating margin immediately visible. A scatter plot (one point per order, x = discount %, y = profit) shows the distribution of individual-order outcomes, making clear that the damage concentrates at high discount levels rather than being uniformly spread.

**Fields used (Bar):**
- X-axis: `Discount Bucket` (calculated field: 0%, 1–10%, 11–20%, 21–30%, 31%+)
- Y-axis: `AVG(Profit Margin)` (Profit Margin calculated field)
- Color: `AVG(Profit Margin)` — sequential red to blue, so negative margin bars show red automatically
- Reference line: y = 0 (break-even) to highlight which buckets go below it

**Fields used (Scatter):**
- X-axis: `discount`
- Y-axis: `profit`
- Color: `category` (3 distinct hues — Furniture is expected to stand out in the loss quadrant)
- Opacity: 60% to handle overplotting at ~4,200 points

**Calculated field used:** `Discount Bucket` — used as both an axis label and a filter for the bar chart.

**Design principle applied:** Red color for negative-margin bars is the most direct visual signal available. Reference line at zero is the most important line on the chart — it is the break-even boundary.

**Mistake avoided:** Did not use a line chart for the bar view — discount buckets are ordinal, not continuous, so a line would overstate the smoothness of the relationship. Did not omit the scatter — the bar averages would hide the fact that individual losses are severe and concentrated, not just slightly below-average.

---

## Chart 7: Return Analysis (Bar Chart — multi-dimension)

**Business question:** Where are returns concentrated — by category, segment, or region?

**Why this chart type:** A bar chart sorted by return rate makes it immediately clear which dimension (category, segment, region, ship mode) has the highest return risk. Using a tabbed/filtered view (or a small multiples layout) allows the viewer to switch between dimensions without cluttering the main dashboard.

**Fields used:**
- Rows: `category` / `customer_segment` / `region` / `ship_mode` (filter-switched)
- Columns: `Return Rate` calculated field
- Color: `category` (persistent across tabs so the viewer keeps color-memory)
- Reference line: overall return rate (4.55%) as a benchmark

**Calculated field used:** `Return Rate` = `SUM([return_flag]) / COUNTD([order_id])` — gives a per-dimension rate rather than a raw count, so dimensions with more orders are not automatically over-represented.

**Design principle applied:** Reference line is more useful than raw numbers here because the viewer needs to know whether a category is above or below the overall norm, not just its absolute rate. Sorted bars make the ranking unambiguous.

**Mistake avoided:** Did not use a pie chart or donut chart — return rates are rates (%), not shares of a whole, so a pie would misrepresent the data. Did not use raw counts — a high-volume category like Technology would look riskier than Furniture on raw counts alone, which is the opposite of the truth.
