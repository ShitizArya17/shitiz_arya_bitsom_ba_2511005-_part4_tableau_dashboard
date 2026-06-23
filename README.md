# Part 4: Tableau Executive Dashboard & Data Storytelling

## Business Problem Summary
The retail leadership team needs an executive dashboard to monitor sales performance, profitability, customer segments, category performance, shipping performance, discount impact, and return patterns across 4,200 orders spanning January 2024 to December 2025. The dashboard is intended to support strategic decisions on pricing, marketing allocation, regional expansion, and operational efficiency.

## Dataset Description
`data/dashboard_sales_data.xlsx` — 4,200 rows, 20 columns, no duplicate orders.

| Field | Type | Description |
|---|---|---|
| order_id | String | Unique order identifier |
| order_date | Date | Order placement date (Jan 2024 – Dec 2025) |
| ship_date | Date | Shipment date |
| customer_id | String | Customer identifier |
| customer_segment | String | Consumer, Corporate, Home Office |
| region | String | North, South, East, West |
| state / city | String | Geographic detail |
| category / sub_category | String | 3 categories, 13 sub-categories |
| ship_mode | String | Same Day, First Class, Second Class, Standard Class |
| sales | Decimal | Order revenue |
| quantity | Integer | Units sold |
| discount | Decimal | Discount as decimal (0 = no discount, 0.3 = 30%) |
| profit | Decimal | Order profit (can be negative) |
| return_flag | Binary | 1 = returned, 0 = not returned |
| delivery_days | Integer | Days from order to shipment |
| customer_rating | Decimal | 1–5 scale (32 missing values, left as null) |
| campaign_channel | String | Organic, Paid, Email, Social, Referral (24 missing values, left as null) |

**Data assumptions:**
- No missing values were imputed for `customer_rating` (32 rows) or `campaign_channel` (24 rows); these are left as null and excluded from relevant averages automatically by Tableau
- `profit` can be negative — this is intentional and represents loss-making orders (288 of 4,200 orders = 6.9%)
- `delivery_days` is already calculated in the source data as the ship_date − order_date difference; no recalculation was needed

## Calculated Fields Created

| Field Name | Tableau Formula |
|---|---|
| Profit Margin | `SUM([profit]) / SUM([sales])` |
| Cost | `SUM([sales]) - SUM([profit])` |
| Average Order Value | `SUM([sales]) / COUNTD([order_id])` |
| Return Rate | `SUM([return_flag]) / COUNTD([order_id])` |
| Shipping Delay Bucket | `IF [delivery_days] = 0 THEN "Same Day" ELSEIF [delivery_days] <= 2 THEN "Express (1-2d)" ELSEIF [delivery_days] <= 5 THEN "Standard (3-5d)" ELSE "Slow (6d+)" END` |
| Discount Bucket | `IF [discount] = 0 THEN "0%" ELSEIF [discount] <= 0.10 THEN "1-10%" ELSEIF [discount] <= 0.20 THEN "11-20%" ELSEIF [discount] <= 0.30 THEN "21-30%" ELSE "31%+" END` |
| Loss Flag | `IF [profit] < 0 THEN 1 ELSE 0 END` |

Full documentation of each field's purpose is in `outputs/business_insights.md`.

## Dashboard Components
The `tableau/executive_dashboard.twbx` workbook contains:

### 7 Worksheet Views
1. **Sales & Profit Trend (Line)** — Monthly sales and profit over 24 months with reference line for average
2. **Regional Performance (Map + Bar)** — Filled map of 4 regions by sales; companion sorted bar chart
3. **Category & Sub-Category Profitability (Treemap + Highlight Table)** — Size = sales, color = margin; highlight table sorted by margin ascending
4. **Customer Segment Comparison (Grouped Bar)** — Sales, profit, return rate by segment with company-average reference line
5. **Shipping Performance (Bar)** — Average delivery days and return rate by ship mode
6. **Discount vs. Profit (Bar + Scatter)** — Avg margin by discount bucket; scatter of individual orders (x=discount, y=profit, color=category)
7. **Return Analysis (Bar, multi-filter)** — Return rate by category, segment, region, ship mode; switchable via filter

### Executive Dashboard (1 Dashboard Sheet)
Combines views 1–7 with:
- **3 KPI Cards:** Total Sales ($217.0M), Profit Margin (15.3%), Return Rate (4.55%)
- **Filters:** Region, Category, Customer Segment, Ship Mode, Order Date (year)
- **1 Dashboard Action:** Clicking a region on the map filters all other views to that region
- **Clear title and business-friendly labels throughout**

## Filters and Interactions Used
- **Region filter** (applies to all sheets)
- **Category filter** (applies to all sheets)
- **Customer Segment filter** (applies to segment and return views)
- **Order Date filter** (Year: 2024 / 2025 / All)
- **Ship Mode filter** (applies to shipping and return views)
- **Dashboard action:** Map click → filters all other charts (highlight action)

## Key Business Insights

1. Sales grew 4.3% YoY ($106.2M → $110.8M) with a predictable mid-year seasonal dip each Q2
2. South leads on volume ($64.7M); all regions operate at ~13% margin — growth opportunity in East and West is purely volume-based
3. Technology drives 84% of company profit at 18.2% margin; Furniture generates 24% of sales at just 6.9% margin
4. All three customer segments deliver ~15% margin, but Home Office returns at 5.67% vs. 3.91% for Consumer
5. **Discounts above 20% are predominantly loss-making in Furniture** — 71.9% of 31%+ discount orders lose money
6. Same Day shipping has the lowest return rate (2.49%) — fastest delivery correlates with highest satisfaction
7. Furniture accounts for 7.67% return rate and 93.4% of all loss-making orders (269 of 288)
8. Technology is the highest-leverage growth opportunity; East region (13.3% margin, 897 orders) has the most untapped volume potential

## Dashboard Story Summary
The business is profitable and growing, but Technology (18.2% margin) quietly subsidises Furniture's structural underperformance (6.9% margin). The clearest fix is a Furniture discount cap — 269 of 288 loss-making orders are in Furniture, almost all at 20%+ discount. The clearest opportunity is Technology growth in the East and West regions, which already operate at company-average margins but generate far fewer orders than South. Full narrative in `outputs/dashboard_story.md`.

## Assumptions and Limitations
- Profit in this dataset is gross margin (sales − cost of goods), not net profit after operational expenses
- `customer_rating` and `campaign_channel` have small numbers of missing values (32 and 24 respectively) — left as null, not imputed
- Return Rate is binary (was the order returned, yes or no) — it does not capture the financial value of what was returned, or partial returns
- No cost-of-acquisition data is available for campaign channels — channel ROI cannot be calculated
- Delivery days is already pre-calculated in the source file; no date-difference formula was needed in Tableau

## Screenshots Included
- `screenshots/full_dashboard.png` — Complete executive dashboard view
- `screenshots/sales_trend_view.png` — Monthly sales and profit line chart
- `screenshots/regional_performance_view.png` — Regional map and bar chart
- `screenshots/category_profitability_view.png` — Treemap / highlight table
- `screenshots/filter_interaction_view.png` — Dashboard with a filter applied (e.g., South region selected)
