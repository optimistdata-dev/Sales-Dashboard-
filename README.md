# Sales Dashboard: My First Data Project

> **This is my first data analysis project.** I'm sharing it as it is, because it shows where I started. I've been building on these skills since, and the [What I'd Do Differently](#-what-id-do-differently-today) section shows how I'd approach it now, as at December, 2026.

<img src="Dashboard.png" width="800">

---

## Business Question

> **What drives revenue in this software and templates business, and where should it focus?**

I broke it into five questions:

1. Which products generate the most revenue?
2. Which regions perform best, and why?
3. Which customer segments are most valuable?
4. When is demand highest?
5. Do discounts actually lift sales?

---

## KPIs

| Orders | Units sold | Gross revenue | Net revenue | Avg. order value | Discounts given |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **1,200** | **2,348** | **$296.5K** | **$286.6K** | **$238.82** | **$9.9K (3.3%)** |

*Data covers Jan 1 – Dec 31, 2025: 8 products, 40 customers, 4 regions, 3 segments.*

---

## Key Insights

**1. Revenue depends heavily on one product**
- **DataMaster Pro** brings in **58.4%** of net revenue ($167.5K), and the **Software** category brings in **73.9%**.
- **Chart Builder Key** brings in under 1%.

**2. Asia-Pacific leads, but because of customer count**
- Asia-Pacific generates **38.6%** of revenue ($110.6K) and has the most customers (16 of 40).
- Revenue **per customer** is similar across regions ($6.9K–$7.6K), so growth depends on adding customers, not raising spend.

**3. SME is the largest segment, Corporate the most valuable per order**
- **SME** brings in 40.3% of revenue.
- **Corporate** has the highest average order ($260, against $225 for SME and $233 for Individual).

**4. October is the peak month**
- October reaches **$33.4K** (11.7% of the year), and about **74%** of that comes from DataMaster Pro. February is the lowest month ($19.5K).

**5. Discounts cost more than they appear to earn**
- **40%** of orders carry a discount, costing **$9.9K**.
- Discounted orders average only slightly more units (2.02 vs 1.91), so the evidence that discounts lift volume is weak.

---

## Dashboard Features

- **4 slicers:** Month, Customer's Region, Product's name, Customer's Segment
- **Charts:** Monthly Revenue, Revenue by Regions, Revenue by Products, Revenue by Segment, Quantity Ordered by Region, Orders by Segment
- **15 PivotTables** powering the charts

<img src="Jan.png" width="200">
<img src="Feb.png" width="200">
<img src="Mar.png" width="200">
<img src="Apr.png" width="200">
<img src="May.png" width="200">
<img src="Jun.png" width="200">
<img src="Jul.png" width="200">
<img src="Aug.png" width="200">
<img src="Sep.png" width="200">
<img src="Oct.png" width="200">
<img src="Nov.png" width="200">
<img src="Dec.png" width="200">

---

## Excel Skills Demonstrated

| Area | What I used |
|---|---|
| **Data prep** | Power Query (3 queries), Excel Tables, data type cleaning (dates) |
| **Data model** | Fact table + dimension tables (customers, products) linked with `XLOOKUP` |
| **Formulas** | `XLOOKUP`, `TEXT` , `TRIM` , `PROPER` , `MID` |
| **Analysis** | 15 PivotTables |
| **Visualization** | Line, bar, pie and doughnut charts |
| **Interactivity** | 4 slicers |

---

## What I'd Do Differently Today

Being honest about a first project is part of learning, so here is what I'd improve:

- **Add KPI cards** at the top (net revenue, orders, units sold, average order value, discounts), so the main numbers show immediately.
- **Connect the slicers to every chart.** Right now they filter four charts (Monthly Revenue, Revenue by Regions, Products and Segment), but not the Quantity by Region and Orders by Segment charts.
- **Use a single source table.** The workbook has a duplicate copy of the data, and I'd keep one clean table feeding every PivotTable.
- **Add a short insights panel** on the dashboard, so viewers get the takeaway without reading a README.

---

**Workbook sheets:** `Pivot` (PivotTables and chart sources) · `Dashboard` (final report) · `Main Table` and `Fact_Sales` (data) · `Dim_Customers` · `Dim_Products`

---

## About the Data

- **1,200 orders** from **Jan 1 to Dec 31, 2025**, across **8 products** (Software, Templates, Add-ins, Scripts)
- **40 customers** in **4 regions** (Asia-Pacific, Europe, North America, LATAM) and **3 segments** (SME, Corporate, Individual)
- **Data quality check:** Data cleaning was done to cater for blanks, duplicates, inconsistency and outliers.
- This is a practice dataset. I didn't record its original source, and the analysis, dashboard and insights are my own.

---

## ▶️ How to Use

1. Download `Sales_Dashboard_Dataset.xlsx` and open it in **Microsoft Excel.**
2. Go to the **Dashboard** sheet.
3. Click the slicers (Month, Region, Product, Segment) to filter. Hold **Ctrl** to select several items.

---

## About Me

**I'm Ismail Adelakun**, a graduate of biochemistry who also holds a Postgraduate Diploma in Education. I'm building a career in data analysis.

-  LinkedIn: https://www.linkedin.com/in/ismail-ademola-adelakun
-  X: x.com/optimistdata
-  Email: ismailademola 

*I'm open to data analysis roles and freelance projects. Let's connect!*
