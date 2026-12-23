# 📊 Decathlon — Retail Sales & Profitability Dashboard (Power BI)

An interactive Power BI dashboard analyzing **retail sales, profitability, and year-over-year performance** for Decathlon India, built with a star-schema data model and 30+ custom DAX measures.

> ⚠️ **Note:** This is a learning/practice project built by following a tutorial. The dataset and business scenario are used for educational purposes only.

---

## 🎯 Project Objective

To build a single-page executive dashboard that answers:

- How is **Net Sales** trending vs. Last Year (YoY)?
- Is **gross margin** improving or slipping (in percentage points)?
- Which **sports, product tiers, brands, and regions** are driving revenue?
- How are **units sold, order volume, and AOV** moving YoY?
- Where are the **high-volume but low-margin** product types?

---

## 🖥️ Dashboard Preview

![Decathlon Retail Performance Dashboard](Performance Overview.png)

*(Screenshot ko repo me `dashboard.png` naam se upload kar dena)*

---

## 📌 Key Metrics (Dashboard Snapshot)

| Metric | Current YTD | PYTD | YoY |
|---|---|---|---|
| Net Sales | ₹55.26M | ₹44.45M | ▲ 24.3% |
| Net Gross Profit | ₹47.19M | ₹17.33M | ▲ 25.3% |
| Gross Margin | 39.3% | 39.0% | ▲ 0.3pp |
| Net Units Sold | 46K | 38K | ▲ 23.1% |
| Net Orders | 24K | 20K | ▲ 23.0% |
| Net AOV | ₹2.29K | ₹2.27K | ▲ 1.1% |

---

## 🧱 Data Model

- **Fact table:** `sales` (Purchase_Date, Net_Sales_INR, Gross_Profit_INR, Quantity, Returned_Qty, Order_ID, Product_Tier, Brand_Label, Sport, Store_Name, Payment_Method, State/Region)
- **Date table:** `'Date Table'` — marked as date table, connected to `sales[Purchase_Date]`
- **Measures table:** dedicated measure table for all DAX calculations

---

## 🧮 DAX Highlights (34 Measures)

Full DAX reference is in [`DAX_Measures.xlsx`](DAX_Measures.xlsx).

Key patterns used:

| Pattern | Example Measure | Technique |
|---|---|---|
| **YTD** | `Net sales YTD` | `TOTALYTD([Net Sales], 'Date Table'[Date])` |
| **PYTD** | `Net sales pytd` | Dynamic cutoff using `EDATE(MAX(Purchase_Date), -12)` + `REMOVEFILTERS()` |
| **YoY %** | `Net sales YOY` | `DIVIDE(YTD - PYTD, PYTD)` |
| **Margin YoY (pp)** | `Gross Margin YOY` | Difference in percentage points |
| **Conditional display** | `Sales Yoy Display` | `SWITCH(TRUE(), ...)` + arrow symbols (▲/▼) + `FORMAT()` |
| **CY vs PY monthly trend** | `CY sales`, `PY sales` | `VALUES(Month Number)` + `ALL('Date Table')` + date range filter |

**Net Units Sold** is calculated as `SUM(Quantity) - SUM(Returned_Qty)` — returns are netted out, not ignored.

---

## 📈 Visuals Used

1. **KPI Cards (6)** — Net Sales YTD, Net Gross Profit, Gross Margin YTD, Net Units Sold, Net Orders, Net AOV — each with PYTD and YoY display measures
2. **Monthly Net Sales Trend** — CY vs PY line chart
3. **Net Sales by Sport** — horizontal bar chart
4. **Product Type Performance** — scatter plot (Net Sales YTD vs Gross Margin YTD) with overall margin reference line
5. **Net Sales YTD by Region** — donut chart
6. **Net Sales by Brand_Label** — horizontal bar chart
7. **Filters/Slicers** — State, Sport, Product_Tier, Store_Name, Payment_Method + Reset Filters button

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX, visualization
- **Power Query** — data cleaning & transformation
- **DAX** — 34 custom measures (time intelligence, YoY, margin analysis)

---

## 📂 Repository Contents
