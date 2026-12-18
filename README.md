# 🛒 Global E-Commerce Sales & Profitability Dashboard

An end-to-end sales analysis of **10,000 e-commerce orders (2021–2024)** across 4 regions, 18 countries and 5 product categories. The project uses **Microsoft Excel** (PivotTables, PivotCharts and Slicers) to turn raw order data into an interactive dashboard covering revenue, profit, customer segments, regions and shipping cost.

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Business Questions](#-business-questions)
- [Dataset](#-dataset)
- [Data Dictionary](#-data-dictionary)
- [Workbook Structure](#-workbook-structure)
- [Dashboard](#-dashboard)
- [Key Insights](#-key-insights)
- [Tools & Skills Used](#-tools--skills-used)
- [How to Use](#-how-to-use)
- [Author](#-author)

---

## 📖 Project Overview

The goal of this project is to analyse the sales performance and profitability of a global online store and present the findings in a single interactive Excel dashboard. The dashboard lets a viewer slice the data by year, region, customer segment and more, to see where revenue comes from and which parts of the business make the most profit.

## ❓ Business Questions

- How has revenue changed from 2021 to 2024?
- Which product categories drive the most revenue and profit?
- Which customer segments contribute the most to sales?
- How is revenue spread across regions?
- How much does shipping cost in each region?
- How much revenue is lost to returned and cancelled orders?

---

## 🗂 Dataset

| Property | Details |
|---|---|
| File | `ecommerce_sales_datasetcreatedfinal.xlsx` |
| Data sheet | `ecommerce_sales_dataset` |
| Rows | 10,000 orders |
| Columns | 26 |
| Period | 5 Jan 2021 – 24 Dec 2024 |
| Unique customers | 5,348 |
| Missing values | None |
| Regions | Asia, Europe, Middle East, North America |
| Countries | 18 |
| Categories | Beauty & Health, Books & Media, Clothing, Electronics, Home & Kitchen |
| Customer segments | New, Regular, Premium, VIP |
| Order status | Delivered, Processing, Returned, Cancelled |

> The dataset is a synthetic/practice dataset created for analysis and portfolio purposes.

## 📑 Data Dictionary

| Column | Description |
|---|---|
| `Order_ID` | Unique order identifier (e.g. ORD-000001) |
| `Order_Date` | Date the order was placed |
| `Year`, `Month`, `Quarter`, `Season` | Time attributes derived from the order date |
| `Customer_ID` | Customer identifier |
| `Customer_Gender` | Male / Female |
| `Customer_Segment` | New, Regular, Premium or VIP |
| `Region`, `Country` | Where the order was shipped |
| `Category`, `Sub_Category` | Product hierarchy (5 categories, 14 sub-categories) |
| `Product_Name` | Product sold (70 distinct products) |
| `Unit_Price` | Price per unit |
| `Quantity` | Units ordered |
| `Discount` | Discount applied (0 – 50%) |
| `Revenue` | Order revenue after discount |
| `Cost` | Cost of goods for the order |
| `Profit` | Revenue minus cost |
| `Profit_Margin_%` | Profit as a percentage of revenue |
| `Shipping_Cost` | Shipping charge for the order |
| `Shipping_Method` | Economy, Standard, Express or Overnight |
| `Shipping_Days` | Days taken to ship |
| `Payment_Method` | Apple Pay, Bank Transfer, Cash on Delivery, Credit Card, Debit Card, Google Pay, PayPal |
| `Order_Status` | Delivered, Processing, Returned or Cancelled |

---

## 📁 Workbook Structure

| Sheet | Purpose |
|---|---|
| `ecommerce_sales_dataset` | Raw order-level data (10,000 rows) |
| `Renvenue by Order Date` | PivotTable: revenue by year |
| `Sale By Category` | PivotTable: revenue by product category |
| `Profit By Category` | PivotTable: profit by product category |
| `Sales By Customer Segment` | PivotTable: revenue by customer segment |
| `Revenue by Customer Segment` | PivotTable: revenue by customer segment (chart source) |
| `Revenue By Region` | PivotTable: revenue by region |
| `Shipping Cost by Region` | PivotTable: shipping cost by region |
| `DashBoard` | Final dashboard with 7 charts and 5 interactive slicers |

---

## 📊 Dashboard

The **Global E-Commerce Sales & Profitability** dashboard combines 7 charts with 5 slicers so the whole view updates when a filter is clicked.

<!-- Add your dashboard screenshot below -->
![Dashboard Preview]("C:\Users\Asus\OneDrive\Pictures\e-commerce-excel.png")

---

## 🔍 Key Insights

**Overall performance**
- Total revenue: **$5.28M**
- Total profit: **$1.44M**, an overall profit margin of about **27.2%**
- Total shipping cost: **$323K**

**Revenue by year**

| Year | Revenue |
|---|---|
| 2021 | $506K |
| 2022 | $1.32M |
| 2023 | $2.31M |
| 2024 | $1.15M |

- Revenue grew strongly from 2021 to 2023, then fell in 2024.

**Category performance**
- **Electronics** is the biggest driver: about **$3.38M revenue (~64% of total)** and **$925K profit**.
- Home & Kitchen is second with $893K revenue and $232K profit.
- Clothing ($407K), Books & Media ($387K) and Beauty & Health ($215K) contribute much smaller shares.

**Customer segments**
- **Regular** customers generate the most revenue (**$2.72M, ~51%**).
- New: $1.02M, Premium: $975K, VIP: $574K.

**Regions**
- Revenue is spread almost evenly across the four regions (each roughly $1.27M – $1.35M), with **Middle East ($1.35M)** slightly ahead of North America, Asia and Europe.
- Shipping cost is similarly balanced, from $78K (Europe) to $83K (North America).

**Order status**
- Only about **63%** of revenue ($3.31M) comes from delivered orders.
- **Returned orders account for $940K (~18%)** and cancelled orders for **$499K (~9%)** of revenue, an area worth investigating.

**Profitability**
- 1,338 orders (about 13%) were sold at a loss, with margins as low as −50%.

---

## 🛠 Tools & Skills Used

- **Microsoft Excel** – PivotTables, PivotCharts, Slicers, dashboard design
- **Data analysis** – aggregation, trend analysis, segmentation, KPI calculation
- **Data visualization** – bar/column/line charts, interactive filtering

---

## ▶️ How to Use

1. Clone or download this repository.
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open `ecommerce_sales_datasetcreatedfinal.xlsx` in **Microsoft Excel** (desktop version recommended, since slicers work best there).
3. Go to the **DashBoard** sheet and use the slicers to filter the charts.
4. Explore the other sheets to see the PivotTables behind each chart.


⭐ If you found this project useful, consider giving it a star!
