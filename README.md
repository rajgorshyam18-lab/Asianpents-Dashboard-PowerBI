# 📊 Asian Paints Sales Performance Dashboard (Power BI)

> A 5-page Power BI dashboard built on 11 CSV files. It covers executive overview, regional performance, product analytics, dealer performance and trends, using DAX measures and interactive visuals.

---

## 🎥 Project Experience Video

▶️ **[Click here to watch the project video](https://drive.google.com/file/d/18yOMtiAkiiGGgnb4wD-XPsqt8Rm0TOLA/view?usp=sharing)**

---

## 📌 Project Overview

Sales, target, inventory and dealer data kept in separate files is hard to read together. **Asian Paints Sales Performance Dashboard** connects them in one data model with five report pages, so performance can be checked by time, region, product and dealer.

The project includes:

- 🧱 Data model with dimension and fact tables
- 🧮 DAX measures and calculated columns
- 🎛️ Slicers, filters and cross-filtering between visuals
- 🗺️ Map, donut, treemap, scatter, line, bar and combo charts
- 📋 Tables, matrix and heatmap
- 🎨 Custom page backgrounds based on a sample layout

---

## 🎯 Objectives

1. Load 11 CSV files into Power BI.
2. Build a data model with correct relationships.
3. Create calculated columns and DAX measures.
4. Compare sales with targets and with the previous year.
5. Design five dashboard pages that follow a given sample layout.

---

## 🗂️ Data Model and Data

| Type | Table | Rows |
|------|-------|------|
| Dimension | DimDate | 1,461 |
| Dimension | DimProduct | 500 |
| Dimension | DimRegion | 150 |
| Dimension | DimDealer | 5,000 |
| Dimension | DimCustomer | 100,000 |
| Fact | FactSales | 300,000 |
| Fact | FactTargets | 30,000 |
| Fact | FactInventory | 100,000 |
| Fact | FactDealerVisits | 100,000 |
| Supporting | ProductCostMaster | 500 |
| Supporting | MarketingCampaigns | 1,000 |

The data covers January 2022 to December 2025.

### Relationships

```
DimDate    ─► FactSales, FactTargets, FactInventory, FactDealerVisits
DimProduct ─► FactSales, FactTargets, FactInventory
DimProduct ── ProductCostMaster (one-to-one)
DimRegion  ─► FactSales, FactTargets, FactInventory
DimDealer  ─► FactSales, FactDealerVisits
DimCustomer ─► FactSales
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| 📊 Power BI Desktop | Model, DAX and report design |
| 🧮 DAX | Measures and calculated columns |
| 🐍 Python | Creating page background images |
| ☁️ Google Drive | Storing the project video |
| 🐙 GitHub | Hosting the project |

---

## 🔍 Key DAX Measures

| KPI | Formula |
|-----|---------|
| Total Revenue | `SUM(FactSales[NetSales])` |
| Total Profit | `SUM(FactSales[ProfitAmount])` |
| Profit Margin % | `DIVIDE([Total Profit], [Total Revenue])` |
| Revenue Achievement % | `DIVIDE([Total Revenue], [Revenue Target])` |
| Revenue PY | `CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))` |
| Revenue Growth % | `DIVIDE([Total Revenue] - [Revenue PY], [Revenue PY])` |
| YTD Revenue | `TOTALYTD([Total Revenue], DimDate[Date], "3/31")` |
| Contribution % | `DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLSELECTED(DimRegion)))` |
| Inventory Turnover | Units sold divided by the sum of average closing stock per product |

---

## 📄 Dashboard Pages

### 1️⃣ Executive Overview
KPI cards, monthly revenue trend, revenue vs target, category treemap, state map and executive scorecard.

### 2️⃣ Regional Performance
State map, region ranking, top 10 states, revenue vs target by region and profit margin heatmap.

### 3️⃣ Product Analytics
Top 10 products by revenue and profit, category donut, inventory turnover, top products table and revenue vs profit scatter.

### 4️⃣ Dealer Performance
Top 10 dealer names, revenue per dealer distribution, visits and orders trend, visit type mix, dealer type comparison, city map and top 5 cities.

### 5️⃣ Trends & Executive Summary
Revenue and profit vs previous year, scorecard, YTD revenue, 6-month forecast, growth trend and summary text.

---

## 💡 Key Observations (FY 2023-24)

- Revenue is about **₹177 Cr** and profit about **₹57.5 Cr**.
- Profit margin is about **32.6%**.
- Revenue grew about **1.6%** over FY 2022-23.
- Revenue is only about **9% of target**, so the target data needs review.

---

## ⚠️ Assumptions & Limitations

- The sample dashboard images were used as the layout reference.
- Numbers differ from the sample because the dataset is different.
- The data has no dealer satisfaction rating, so **Visit Type Mix** is shown instead.
- Several dealers share the same name, so charts by dealer name combine them.
- Some charts look flat because values are very close to each other. A few chart axes do not start at zero, which makes small differences look larger.
- Summary text boxes are static and do not change with slicers.
- Power BI Desktop is needed to open the `.pbix` file.

---

## 📁 Project Structure

```
AsianPaints-Sales-Dashboard/
│
├── 📄 AsianPaints_Dashboard.pbix   → Power BI report (5 pages)
├── 📂 data/                        → 11 CSV source files
├── 📂 screenshots/                 → Page 1 to Page 5 images
└── 📄 README.md                    → Project documentation
```

---

## ▶️ How to Open the Project

1. Download or clone the repository.
2. Install **Power BI Desktop**.
3. Open `AsianPaints_Dashboard.pbix`.
4. If the data path breaks, go to **Home → Transform data → Data source settings** and select the files in `data/`.

---

## 📚 What I Learned

- How to build relationships between fact and dimension tables.
- The difference between calculated columns and measures.
- How to compare results with targets and the previous year.
- How to check data honestly before drawing conclusions.

---

## 👨‍💻 Author

**Shyam Rajgor**

Power BI Learner

---

## 🙏 Acknowledgement

This project was created for learning purposes, using the provided dataset and sample dashboard designs. It is not an official Asian Paints product.

---

## ⭐ Project Summary

| | |
|---|---|
| **Project** | Asian Paints Sales Performance Dashboard |
| **Author** | Shyam Rajgor |
| **Tool** | Power BI Desktop |
| **Report Pages** | 5 |
| **Data Files** | 11 |
| **Video** | [Watch the project video](https://drive.google.com/file/d/18yOMtiAkiiGGgnb4wD-XPsqt8Rm0TOLA/view?usp=sharing) |

*Thank you for reviewing my project.*
