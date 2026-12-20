# ☕ Coffee Shop Sales Analysis – Maven Roasters

An analysis of transaction-level sales data for **Maven Roasters**, a fictitious coffee shop with three locations in New York City. The project looks at how sales change over time, when customers visit, and which products drive the business.

![Dashboard](Screenshot 2026-12-20 235441.pngScreenshot 2026-12-20 235441.png)
<!-- Add a screenshot of your dashboard/report at images/dashboard.png -->

---

## 📌 Project Objective

Use the sales data to answer four business questions:

1. How have Maven Roasters sales trended over time?
2. Which days of the week are busiest, and why might that be?
3. What times of day are most popular, and does the pattern hold across all three locations?
4. Which products sell most and least often, and which generate the most revenue?

---

## 📂 Dataset

**File:** `Coffee_Shop_Sales.xlsx` (sheet: `Transactions`)

| Detail | Value |
|---|---|
| Records | 149,116 transactions |
| Period | 1 Jan 2023 – 30 Jun 2023 (6 months) |
| Locations | Astoria, Hell's Kitchen, Lower Manhattan |
| Products | 80 products across 9 categories and 29 product types |
| Opening hours in data | 06:00 – 21:00 |

### Columns

| Column | Description |
|---|---|
| `transaction_id` | Unique ID for each transaction line |
| `transaction_date` | Date of sale |
| `transaction_time` | Time of sale (HH:MM:SS) |
| `transaction_qty` | Number of units sold |
| `store_id` | Store identifier (3, 5 or 8) |
| `store_location` | Store name |
| `product_id` | Unique product identifier |
| `unit_price` | Price per unit in USD |
| `product_category` | Broad group (Coffee, Tea, Bakery, etc.) |
| `product_type` | Sub-group within a category |
| `product_detail` | Specific product name and size |

### Data Quality Checks

- No missing values in any column
- No duplicate rows or duplicate transaction IDs
- Quantities range from 1 to 8 and unit prices from $0.80 to $45.00
- **Revenue** is not in the raw data. It is calculated as `transaction_qty × unit_price`.

---

## 🛠️ Tools Used

- Microsoft Excel (data cleaning, pivot tables, charts, dashboard)
<!-- Edit this list to match what you actually used, e.g. SQL, Power BI, Python -->

---

## 🔍 Approach

1. **Understand the data** – reviewed columns, ranges and the date window.
2. **Check quality** – checked for blanks, duplicates and outliers.
3. **Add calculated fields** – revenue, month, day of week and hour of day.
4. **Analyse** – built pivot tables for each of the four questions.
5. **Visualise** – combined the results into charts and a dashboard.

---

## 📊 Key Insights

<!-- Fill these in from YOUR results. Delete any line you didn't analyse. -->

- **Sales trend:** _e.g. monthly revenue grew from $X in January to $Y in June_
- **Busiest days:** _which weekday leads, and your reason why_
- **Peak hours:** _the busiest time window, and whether all three stores match_
- **Top products:** _best-selling and highest-revenue items_
- **Lowest performers:** _the slowest-selling products_

For reference, overall revenue in the dataset is about **$698.8K** from **214,470 units**. Coffee is the largest category (about $270K), followed by Tea (about $196K) and Bakery (about $82K).

---





---

_Data source: Maven Analytics sample dataset (fictitious business, for learning purposes)._
