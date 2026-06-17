# Mobile-Sales-Dashboard# 📱 Mobile Sales Dashboard

> A Power BI project analyzing mobile phone sales across Indian cities, brands, models, and payment methods — with month-to-date tracking and year-over-year comparison.

---

## 📊 Project Overview

This Power BI dashboard provides end-to-end visibility into mobile phone retail sales performance across major Indian cities. It is structured across **three report pages**:

| Page                      | Purpose                                                                       |
| ------------------------- | ----------------------------------------------------------------------------- |
| **Dashboard**             | High-level KPIs, geographic spread, brand breakdown, ratings, and payment mix |
| **MTD Report**            | Month-to-date cumulative sales curve by day                                   |
| **Same Period Last Year** | Quarterly and monthly year-over-year comparison                               |

---

## 🗂️ Dashboard Pages — In-Depth Analysis

### 1. Main Dashboard

**KPI Cards (top row)**

| Metric         | Value     |
| -------------- | --------- |
| Total Sales    | ₹769M     |
| Total Quantity | 19K units |
| Transactions   | 4K        |
| Average Price  | ₹40.11K   |

**Total Sales by City (map)**

Sales are distributed across 17 major cities including Delhi, Mumbai, Bangalore, Hyderabad, Chennai, Kolkata, Lucknow, Patna, Ranchi, Bhopal, Coimbatore, Indore, Gorakhpur, Kanpur, Jodhpur, Rajkot, and Ludhiana.

**Total Quantity by Month (line chart)**

Monthly unit volume remained between **1,451 – 1,700 units**, with:

- Peak: March (1,700 units)
- Trough: April (1,451 units)

```
Jan   Feb   Mar   Apr   May   Jun   Jul   Aug   Sep   Oct   Nov   Dec
1672  1609  1700  1451  1696  1528  1521  1597  1625  1582  1592  1577
```

**Ratings by Rating Status (bar chart)**

| Rating  | Count              |
| ------- | ------------------ |
| Good    | Highest (100% bar) |
| Poor    | 852                |
| Average | 652                |

**Transactions by Payment Method (donut chart)**

| Method         | Share  |
| -------------- | ------ |
| UPI            | 26.36% |
| Credit Card    | 24.72% |
| Debit Card     | 24.69% |
| Cash (implied) | 24.22% |

> Payment method preference is nearly **evenly distributed** — no single channel dominates.

**Total Sales by Mobile Model (bar chart — top 3)**

| Rank | Model          | Sales |
| ---- | -------------- | ----- |
| 1    | iPhone SE      | ₹60M  |
| 2    | OnePlus Nord   | ₹58M  |
| 3    | Galaxy Note 20 | ₹56M  |

**Total Sales by Day Name (line chart)**

| Day       | Sales  |
| --------- | ------ |
| Monday    | ₹26.4M |
| Friday    | ₹23.2M |
| Tuesday   | ₹23.9M |
| Sunday    | ₹26.2M |
| Saturday  | ₹23.7M |
| Wednesday | ₹26.4M |
| Thursday  | ₹23.8M |

> **Monday, Wednesday, and Sunday** are the highest-revenue days.

**Brand Summary Table**

| Brand     | Total Sales (₹) | Transactions |
| --------- | --------------- | ------------ |
| Apple     | 161,615,730     | 783          |
| Samsung   | 160,038,055     | 775          |
| OnePlus   | 153,719,439     | 768          |
| Vivo      | 150,078,428     | 766          |
| Xiaomi    | 143,753,337     | 743          |
| **Total** | **769,204,988** | **3,835**    |

> Apple leads by total revenue; all five brands are tightly competitive within a ~₹18M range.

---

### 2. MTD Report (Month-to-Date)

Filtered to **Year 2022, March** (selected month example):

| KPI            | Value     |
| -------------- | --------- |
| Total Sales    | ₹25M      |
| Total Quantity | 562 units |
| Transactions   | 106       |
| Average Price  | ₹43.18K   |

**MTD by Day (cumulative line chart)**

The chart shows a smooth, steadily rising cumulative sales curve from Day 1 to Day 32:

```
Day 1  → ₹0.6M
Day 4  → ₹2.9M
Day 6  → ₹4.2M
Day 8  → ₹6.3M
Day 10 → ₹7.0M
Day 12 → ₹9.8M
Day 13 → ₹11.4M
Day 15 → ₹12.0M
Day 17 → ₹13.9M
Day 20 → ₹15.2M
Day 22 → ₹17.6M
Day 24 → ₹19.0M
Day 26 → ₹20.1M
Day 28 → ₹21.4M
Day 32 → ₹24.6M
```

> The curve shows **consistent daily additions** with no sharp dips — indicating stable daily transaction flow throughout the month.

---

### 3. Same Period Last Year

**Year-over-Year Table**

| Year      | Quarter | Total Sales (₹) | Same Period Last Year (₹) |
| --------- | ------- | --------------- | ------------------------- |
| 2021      | Qtr 4   | 58,815,520      | —                         |
| 2022      | Qtr 1   | 66,946,186      | —                         |
| 2022      | Qtr 2   | 63,949,060      | —                         |
| 2022      | Qtr 3   | 66,594,369      | —                         |
| 2022      | Qtr 4   | 64,500,226      | 58,815,520                |
| 2023      | Qtr 1   | 62,889,301      | 66,946,186                |
| 2023      | Qtr 2   | 64,392,563      | 63,949,060                |
| 2023      | Qtr 3   | 62,957,202      | 66,594,369                |
| 2023      | Qtr 4   | 63,075,154      | 64,500,226                |
| 2024      | Qtr 1   | 66,187,436      | 62,889,301                |
| **Total** |         | **769,204,988** | **574,119,580**           |

**Key Observations**

- 2023 Qtr 1 declined vs 2022 Qtr 1 (₹62.9M vs ₹66.9M) — a **~6% YoY drop**
- 2024 Qtr 1 recovered strongly vs 2023 Qtr 1 (₹66.2M vs ₹62.9M) — a **~5.2% YoY gain**
- Quarters 2 and 3 in 2023 showed modest YoY **growth** vs their 2022 equivalents
- Total YoY coverage: ₹769M current vs ₹574M comparable prior-year periods

---

## 🗺️ Architecture / Data Flow

```mermaid
flowchart TD
    A[Raw Sales Data\nCSV / Excel] --> B[Power Query\nData Cleaning & Transformation]
    B --> C[Data Model\nStar Schema]
    C --> D1[Date Table\nCalendar]
    C --> D2[Sales Fact Table]
    C --> D3[Product Dimension\nBrand, Model]
    C --> D4[City Dimension]
    C --> D5[Payment Dimension]
    D1 & D2 & D3 & D4 & D5 --> E[DAX Measures\nTotal Sales, MTD, SPLY, Avg Price]
    E --> F1[Dashboard Page]
    E --> F2[MTD Report Page]
    E --> F3[Same Period Last Year Page]
```

---

## 🧮 Key DAX Measures

```dax
-- Total Sales
Total_Sales = SUM(Sales[Revenue])

-- Total Quantity
Total_Quantity = SUM(Sales[Quantity])

-- Average Price
Average_Price = DIVIDE([Total_Sales], [Total_Quantity])

-- Month-to-Date Sales
MTD_Sales = TOTALMTD([Total_Sales], 'Date'[Date])

-- Same Period Last Year
SPLY_Sales = CALCULATE([Total_Sales], SAMEPERIODLASTYEAR('Date'[Date]))
```

---

## 🔍 Filters Available

| Filter         | Options                                         |
| -------------- | ----------------------------------------------- |
| Mobile Model   | All / Individual Models                         |
| Payment Method | All / UPI / Debit Card / Credit Card / Cash     |
| Brand          | All / Apple / Samsung / OnePlus / Vivo / Xiaomi |
| Month          | January – December                              |
| Year / Quarter | All / 2021 / 2022 / 2023 / 2024                 |

---

## 📁 File Structure

```
mobile-sales-dashboard/
├── MobileSalesDashboard.pbix   # Main Power BI file
├── data/
│   └── mobile_sales_data.csv   # Source dataset
├── screenshots/
│   ├── dashboard.png
│   ├── mtd_report.png
│   └── sply_comparison.png
└── README.md
```

---

## 🚀 How to Use

1. Clone or download this repository
2. Open `MobileSalesDashboard.pbix` in Power BI Desktop
3. Refresh the data source if using an updated CSV
4. Use the slicers (Brand, Model, Payment Method, Month) to filter views
5. Navigate between **Dashboard**, **MTD Report**, and **Same Period Last Year** using the left-side navigation buttons

---

## 🛠️ Tools & Technologies

| Tool             | Purpose                         |
| ---------------- | ------------------------------- |
| Power BI Desktop | Report building & visualization |
| Power Query (M)  | Data cleaning & transformation  |
| DAX              | Custom measures & calculations  |
| Bing Maps        | Geographic city-level sales map |
| Excel / CSV      | Source data                     |

---

## 📌 Insights Summary

- **Apple** is the top-revenue brand (₹161.6M), closely followed by Samsung (₹160M)
- **iPhone SE** is the single best-selling model by revenue (₹60M)
- **March** is the peak sales month by quantity (1,700 units); **April** is the weakest (1,451)
- **UPI** is the most-used payment method (26.36%) — digital payments dominate
- **Monday and Wednesday** drive the highest weekly sales (₹26.4M each)
- YoY trend: 2023 showed a slight dip; **2024 Q1 has recovered** to near 2022 levels
- MTD curve for March 2022 shows **healthy linear growth** — no end-of-month spike dependency

---

## 📄 License

MIT License — free to use, adapt, and share with attribution.
