# Superstore Sales & Profitability Analysis (Power BI)

An interactive 3-page Microsoft Power BI dashboard analyzing retail sales, profitability, customer behavior, product mix, regional performance, and shipping operations using the US Superstore dataset (`2014–2017`).

---

## Executive Summary (KPIs)

| Metric | Value |
| :--- | :--- |
| **Total Sales** | `$2.30M` (`$2,297,200.86`) |
| **Total Profit** | `$286.4K` (`$286,397.02`) |
| **Profit Margin** | `12.47%` |
| **Total Orders** | `5,009` |
| **Total Customers** | `793` |
| **Total Quantity Sold** | `37,873` units |

---

## Dashboard Pages & Previews

### 1. Sales Overview
Provides an executive snapshot of revenue, profit, order volume, and customer behavior with interactive slicers for **Category**, **Region**, **Segment**, and **Year**.

- **KPI Cards:** Total Sales (`$2.30M`), Total Profit (`$286.4K`), Total Orders (`5.009K`), Profit Margin (`12.47%`)
- **Trends & Mix:** Yearly Sales Trend (`2014–2017`), Profit Margin in Every Year, Sales by Customer Segment (`Consumer` 50.56%, `Corporate` 30.74%, `Home Office` 18.7%)
- **Breakdowns:** Sum of Sales by Category and Sub-Category (Treemap), Total Sales by Region
- **Customer Insights:** Top 10 Customers by Sales, Top 8 Repeat Customers

![Sales Overview Dashboard](./Dashboard/Superstore_Dashboard.png)

---

### 2. Product & Profitability
Focuses on margin drivers, year-over-year profit growth, sub-category sales rankings, and state-level geographic distribution with a **Region, State** slicer.

- **KPI Cards:** Total Sales (`$2.30M`), Total Profit (`$286.4K`)
- **Profitability Visuals:** Profit by Region (`West` `$108.42K` / `37.86%`, `East` `$91.52K` / `31.96%`, `South` `$46.75K` / `16.32%`, `Central` `$39.71K` / `13.86%`), Sum of Profit by Year (`2014`: `$50K` → `2017`: `$93K`)
- **Product & Geography:** Sum of Sales by Sub-Category, Sales and Quantity by Region, State and Region US Map

![Product and Profitability Analysis](./Dashboard/Profitibility%20Analysis.png)

---

### 3. Regional & Shipping Analysis
Evaluates geographic sales concentration, city-level performance, order fulfillment modes, and regional discounting with slicers for **Order Date / Region**, **Region**, **Ship Mode**, and **Segment**.

- **KPI Cards:** Total Sales (`$2.30M`), Total Profit (`$286.40K`), Total Orders (`5K`), Total Customers (`793`)
- **Geographic & Fulfillment Visuals:** Total Sales by Region, Sum of Sales by City, Total Orders by Sub-Category, Total Orders by Ship Mode (`Standard Class` 59.77%, `Second Class` 19.25%, `First Class` 15.71%, `Same Day` 5.27%)
- **Regional Comparison:** Profit and Sales by Region line chart and a Regional Performance summary table (`Sales`, `Profit`, `Orders`, `Average Discount`)

![Regional and Shipping Analysis](./Dashboard/Regional%20Analysis.png)

---

## Key Insights

- **Consistent Growth:** Annual sales increased from `$0.48M` in `2014` to `$0.73M` in `2017`, while annual profit nearly doubled from `$50K` to `$93K`.
- **Regional Leaders vs. Discount Drag:** **West** (`$725,457.82` sales, `$108,418.45` profit, `0.11` avg. discount) and **East** (`$678,781.24` sales, `$91,522.78` profit, `0.15` avg. discount) generate over 69% of total profit. **Central** records the lowest profit (`$39,706.36`) alongside the highest average discount (`0.24`).
- **Customer Segments:** **Consumer** accounts for just over half of total sales (`$1.16M` / `50.56%`), followed by **Corporate** (`$0.71M` / `30.74%`) and **Home Office** (`$0.43M` / `18.7%`).
- **Shipping Preference:** **Standard Class** handles `59.77%` of all orders, followed by **Second Class** (`19.25%`), **First Class** (`15.71%`), and **Same Day** (`5.27%`).

---

## Dataset Overview

- **Source File:** [`Raw Dataset/Superstore.csv`](./Raw%20Dataset/Superstore.csv)
- **Records:** `9,994` order line items across `21` columns (`2014-01-03` to `2017-12-30`)
- **Coverage:** `4` US Regions, `49` States, `531` Cities, `3` Product Categories, `17` Sub-Categories, `1,862` Products, `3` Customer Segments, and `4` Ship Modes
- **Schema Columns:** `Row ID`, `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Customer Name`, `Segment`, `Country`, `City`, `State`, `Postal Code`, `Region`, `Product ID`, `Category`, `Sub-Category`, `Product Name`, `Sales`, `Quantity`, `Discount`, `Profit`

---

## Project Structure

```text
Power Bi Project/
├── Dashboard/
│   ├── Superstore_Dashboard.png        # Page 1: Sales Overview screenshot
│   ├── Profitibility Analysis.png      # Page 2: Product & Profitability screenshot
│   └── Regional Analysis.png           # Page 3: Regional & Shipping Analysis screenshot
├── Raw Dataset/
│   └── Superstore.csv                  # Raw retail dataset (9,994 rows)
├── Superstore Sales & Profitability Analysis.pbix  # Power BI Desktop report file
└── README.md                           # Project documentation
```

---

## How to Use

1. **Prerequisites:** Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. **Clone or Download:**
   ```bash
   git clone https://github.com/sharmanageshwor/Power-BI-Dashboard-Practice.git
   ```
3. **Open the Report:** Double-click [`Superstore Sales & Profitability Analysis.pbix`](./Superstore%20Sales%20&%20Profitability%20Analysis.pbix) in Power BI Desktop.
4. **Refresh Data (if needed):** If prompted for the CSV source path, update the data source settings to point to your local `Raw Dataset/Superstore.csv`.
