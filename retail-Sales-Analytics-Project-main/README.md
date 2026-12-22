# Retail Sales Analytics Project
---

## Dashboard Preview

![Dashboard Preview](insights/dashboard_page-0001.jpg)

---
End-to-end data analysis project using Excel, MySQL, Python, and Power BI on a synthetic e-commerce sales dataset (5,000 records).

## Project Overview

This project simulates a complete data analyst workflow: cleaning and exploring data in Excel, querying a relational database with MySQL, performing exploratory data analysis and visualization in Python, and building a one-page interactive dashboard in Power BI.

---
# 🛒 Retail Sales Data Analysis

An analysis of 5,000 retail orders (2023–2024) to understand revenue drivers, discount effectiveness, customer behaviour and sales performance across categories, regions, channels and payment methods.

---

## 🎯 Project Overview

This project explores a retail sales dataset to answer four questions:

1. How much revenue was generated, and how did it change over time?
2. Which categories, products, regions, channels and customer groups perform best?
3. Do discounts increase the quantity purchased, or do they only reduce revenue?
4. How loyal are customers, and where is the biggest opportunity for growth?

---

## 🗂️ Dataset

| Item | Details |
|---|---|
| Records | 5,000 orders, 3,809 unique customers |
| Period | 1 January 2023 – 31 December 2024 (730 days) |
| Categories | Beauty, Clothing, Electronics, Home, Sports (5 products each, 25 in total) |
| Regions | North, South, East, West, Central |
| Channels | Online, In-Store, Mobile App |
| Payment methods | Cash, Credit Card, Debit Card, PayPal, UPI |
| Discounts | 0%, 5%, 10%, 15%, 20% |

**Columns:** `OrderID`, `OrderDate`, `CustomerID`, `Age`, `Gender`, `Region`, `Category`, `Product`, `Quantity`, `UnitPrice`, `DiscountPct`, `TotalAmount`, `SalesChannel`, `PaymentMethod`.

There are no missing values or duplicate records, and `TotalAmount` equals `Quantity × UnitPrice × (1 − Discount)` in every row.

---

## 🔧 Approach

1. **Validation:** checked for missing values, duplicates, and whether `TotalAmount` matches the pricing formula.
2. **Feature creation:** calculated gross sales (before discount) and the discount amount for each order, plus year, month, quarter and weekday.
3. **Exploration:** compared revenue, orders, average order value (AOV) and discount rates by category, product, region, channel, payment method, gender, age group, customer and time.
4. **Statistical testing:** Kruskal–Wallis and Mann–Whitney tests for order values, chi-square tests for categorical comparisons, using a 5% significance level.

**Tools:** Python (pandas, SciPy).

---

## 📊 Key Findings

### Headline numbers

| Metric | Value |
|---|---|
| Total revenue (after discounts) | 7,115,404 |
| Gross sales (before discounts) | 7,666,092 |
| Discounts given | 550,689 (7.2% of gross sales) |
| Orders / units sold | 5,000 / 15,120 |
| Average order value | 1,423 (median 1,117) |
| Unique customers | 3,809 |
| Repeat customers (2+ orders) | 979 (25.7%) |

### Revenue by year

| Year | Orders | Revenue | AOV |
|---|---|---|---|
| 2023 | 2,547 | 3,669,730 | 1,441 |
| 2024 | 2,453 | 3,445,674 | 1,405 |
| Change | −3.7% | −6.1% | −2.5% |

### Revenue by category

| Category | Revenue | Share |
|---|---|---|
| Home | 1,447,275 | 20.3% |
| Sports | 1,442,338 | 20.3% |
| Clothing | 1,426,522 | 20.0% |
| Beauty | 1,405,301 | 19.8% |
| Electronics | 1,393,968 | 19.6% |

### Insights

- **Revenue is spread evenly across the business.** Every category contributes 19.6–20.3% of revenue, every region 19.4–21.0%, and every channel 32.4–34.6%. Online is the largest channel (34.6%) and South the largest region (21.0%), but average order values do not differ significantly across categories, products, regions, channels, payment methods, genders or age groups (all p > 0.15).
- **Discounts do not increase how much customers buy.** 58.3% of orders (2,915) carry a discount, yet the average quantity is the same with and without one (3.02 vs 3.03 units, p = 0.57), and gross basket value is almost identical (1,527 vs 1,542). The discounts cost 550,689 without any measurable lift in volume.
- **Deep discounts cost the most.** The 15% and 20% tiers account for 69.7% of total discount cost (383,595), and the average order value falls from 1,542 (no discount) to 1,185 (20% discount), mainly because of the price reduction itself.
- **Revenue fell in 2024.** Revenue dropped 6.1% and orders 3.7% compared with 2023, with a weaker second quarter (808,503 vs 942,441). However, the order-level difference is not statistically significant (p = 0.16) and the monthly comparison is borderline (p = 0.06), so this is a trend to watch rather than a confirmed decline.
- **There is no strong seasonality.** Monthly revenue ranges from 253,241 (December 2024) to 345,333 (August 2023), and orders are spread evenly across weekdays.
- **Most customers buy only once.** 74.3% of customers (2,830) placed a single order, while repeat customers make up 25.7% of customers but 43.9% of revenue. The top 20% of customers generate 46.7% of revenue.
- **High-value orders matter.** The 11.2% of orders worth 3,000 or more generate 29.1% of revenue, and items priced between 750 and 1,000 produce 42.8% of revenue.
- **Demand is balanced across products.** All 25 products each contribute between 3.4% and 4.7% of revenue, with Tennis Racket, Tablet and Table at the top and Laptop and Shoes at the bottom, but the differences are small.
- **Customer demographics have little effect.** Spend per order is similar across genders and age groups, and payment method makes no significant difference.

---

## ✅ Recommendations

1. **Stop blanket discounting and test targeted promotions.** Since discounts do not raise quantity, run controlled A/B tests (for example, a discount for new or lapsed customers only) before continuing broad discounts on 58% of orders.
2. **Cap or reduce deep discounts.** The 15% and 20% tiers cost 383,595. Limit them to clearance items or measurable campaigns, and review whether the 5–10% tiers are needed.
3. **Build customer retention.** Three out of four customers buy only once. Introduce loyalty rewards, post-purchase emails, and bundles to encourage a second purchase, since repeat customers contribute a disproportionate share of revenue.
4. **Focus on high-value orders and premium price bands.** Use upselling, bundles and free-shipping thresholds to increase orders above 3,000, which drive nearly a third of revenue.
5. **Investigate the 2024 slowdown.** Compare marketing activity, stock availability and pricing in Q2 2024, and track monthly revenue with confidence ranges to confirm whether the decline continues.
6. **Keep an omnichannel approach.** Online, In-Store and Mobile App perform almost equally, so avoid cutting a channel based on this data. Compare channel costs and margins before reallocating budget.
7. **Review the product mix on margin, not just revenue.** Revenue is evenly spread, so adding cost and margin data would show which of the 25 products are worth promoting.
8. **Improve data quality.** Standardise `UnitPrice` per product (see Limitations) and use a reliable customer ID so that customer-level analysis, such as lifetime value and churn, is accurate.

---

## 🏁 Conclusion

This retail business shows **stable, evenly spread sales but no clear growth lever in the segments** (category, region, channel, payment method or demographic). The clearest finding is about **discounting**: 58% of orders receive a discount that costs about 551K, yet customers do not buy more because of it. Combined with a 74% one-time-customer base and a softer 2024, the most promising opportunities are to make discounts targeted and measurable, to turn first-time buyers into repeat customers, and to grow high-value orders.

---

## ⚠️ Limitations

- **The data looks synthetic.** Categories, regions, channels, payment methods, genders and discount levels are almost perfectly evenly distributed, and unit prices are spread uniformly between about 10 and 1,000 for every product (for example, a laptop can cost 11 and a bar of soap 996). Product-level pricing insights should therefore be treated with caution.
- **Customer IDs are unreliable.** For 973 of the 979 repeat customers, the age or gender changes between orders, so the same `CustomerID` appears to refer to different people. Retention figures are indicative only.
- **No cost or margin data.** Revenue is analysed, not profit, so the true value of discounts and the best-performing products cannot be assessed.
- **No cause-and-effect for discounts.** The data shows no link between discounts and quantity, but it does not show whether discounts attracted customers who would not otherwise have bought, or how they affected repeat purchases.
- **Two years only.** The 2024 decline cannot be separated from normal variation or long-term seasonality.
- **Missing context.** There is no information on returns, shipping, stock levels, promotions calendar or marketing spend.

> **Note:** because of the synthetic nature of the data, the findings are illustrative and should not be treated as real business performance.
---

## Dataset

`sales_data.csv` / `sales_data.xlsx` — 5,000 rows of e-commerce order data with the following fields:

| Column | Description |
|---|---|
| OrderID | Unique order identifier |
| OrderDate | Date of purchase |
| CustomerID | Unique customer identifier |
| Age | Customer age |
| Gender | Male / Female / Other |
| Region | North, South, East, West, Central |
| Category | Product category (Electronics, Clothing, Home, Beauty, Sports) |
| Product | Specific product |
| Quantity | Units purchased |
| UnitPrice | Price per unit ($) |
| DiscountPct | Discount applied (%) |
| TotalAmount | Final order value ($) |
| SalesChannel | Online, In-Store, Mobile App |
| PaymentMethod | Credit Card, Debit Card, PayPal, Cash, UPI |

## Tools & Techniques

### 1. Excel
- Data cleaning and validation
- PivotTables for regional and category breakdowns
- Formulas: SUMIF, SUMIFS, AVERAGEIF, XLOOKUP, RANK, conditional formatting
- File: `excel/sales_data_cleaned.xlsx`

### 2. MySQL
- Database design and CSV import
- Aggregate queries: revenue by region/category, top customers, monthly trends, life-stage segmentation
- File: `sql/queries.sql`

### 3. Python
- Data exploration with pandas
- Visualizations with matplotlib/seaborn: revenue trends, category breakdowns, correlation heatmap, age group analysis
- File: `python/analysis.ipynb`

### 4. Power BI
- One-page interactive dashboard with KPI cards, bar/donut/line charts, and slicers
- Conditional formatting to highlight top-performing region
- File: `powerbi/dashboard.pbix`

## Repository Structure

```
sales-analytics-project/
├── data/
│   ├── sales_data.csv
├── excel/
│   ├── sales_data.xlsx
│   └── sales_data_cleaned.xlsx
├── insights/
│   └── dashboard_page-0001.jpg
├── powerbi/
│   ├── dashboard.pbix
├── python/
│   └── analysis.ipynb
├── sql/
│   └── queries.sql
└── README.md
```



## How to Use

1. Clone this repo
2. Open `data/sales_data.csv` in Excel or load into MySQL using the schema in `sql/queries.sql`
3. Run `python/analysis.ipynb` in Jupyter or Google Colab
4. Open `powerbi/dashboard.pbix` in Power BI Desktop

## Author

Adriane Clark Ballesteros  
Healthcare Data Analyst Trainee

* 🔗 GitHub: https://github.com/acbshields12
* 🔗 Portfolio Website: https://acbshields12.github.io/
---

*Project built as part of a healthcare analytics portfolio*
