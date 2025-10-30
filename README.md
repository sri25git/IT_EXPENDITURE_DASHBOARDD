# 💼 IT Expenditure Analysis Dashboard (Power BI)

## 📊 Project Overview
This project analyzes an organization's **IT expenditure performance** to identify **budget variances** between **Actual**, **Planned**, and **Forecasted** costs.  
The goal is to pinpoint **where and why** discrepancies occur — across **Month**, **Business Area**, **Country**, **Cost Element**, and **IT Area** — and help the company gain better control over its IT financial performance.

---

## 🧠 Business Problem
The organization faced challenges in managing IT costs effectively:
- Large **variances between Actual spending and Planned/Forecast budgets**.
- Lack of visibility into **where overspending happens** (by department, country, or cost type).
- Difficulty forecasting future IT costs accurately.

> The objective of this project is to analyze these variances and provide **data-driven insights** and **visual recommendations** to improve cost management.

---

## 🧾 Dataset Information
**File Name:** `IT Expenditure dataset.xlsx`

**Columns Included:**
| Column | Description |
|--------|--------------|
| Month | Month of transaction (Jan–Dec) |
| Country | Country of operation |
| Business Area | Department or functional area |
| IT Area | IT domain (Application, Infrastructure, Security, etc.) |
| Cost Element | Type of cost incurred |
| Cost Element Group | Broader grouping of cost elements |
| Actual | Actual spend amount |
| Plan | Planned budget amount |
| Forecast | Forecasted spend amount |

---

## 🧹 Data Cleaning & Transformation (Power Query)
Steps performed in Power BI Power Query Editor:

1. **Removed duplicates** and checked for missing values.  
2. **Created cleaned columns:**
   - `Actual_Cleaned` → Replaced nulls with 0 if all values missing.
   - `Forecast_Cleaned` → Filled missing values using **group mean** by *Cost Element Group*.
   - `Plan_Cleaned` → Filled missing values using **group median** by *Business Area*.
3. **Ensured consistent data types** (Currency for spend columns).
4. **Created calculated measures** for variance and performance KPIs.

---

## 🧮 DAX Measures Created

| Metric | Formula | Purpose |
|--------|----------|----------|
| **Actual vs Planned Variance** | `Actual - Planned` | Absolute difference |
| **Actual vs Forecast Variance** | `Actual - Forecast` | Difference from forecast |
| **% Variance (Planned)** | `(Actual - Planned) / Planned * 100` | % over/under plan |
| **% Variance (Forecast)** | `(Actual - Forecast) / Forecast * 100` | % over/under forecast |
| **Total Actual**, **Total Plan**, **Total Forecast** | `SUM()` | Aggregations for visuals |

---

## 🧭 Dashboard Design (Power BI)

### 📈 Page 1 — Overview Dashboard
**Visuals:**
- KPI Cards → Total Actual, Planned, Forecast, % Variance
- Line Chart → Monthly trend (Actual vs Plan vs Forecast)
- Pie Chart → Spend share by IT Area
- Map → Spend by Country

**Insights:**
- Spending peaks in Q4 due to infrastructure upgrades.
- R&D and Infrastructure show overspending of 10–15%.
- India & Singapore remain within budget, US exceeds forecast by ~20%.

---

### 🏢 Page 2 — Department & Regional Analysis
**Visuals:**
- Bar Chart → Variance by Business Area
- Clustered Column Chart → Variance by Country
- Matrix Table → Actual, Plan, Forecast comparison

**Insights:**
- US & UK over budget; APAC regions stable.
- R&D overspent while HR underspent.

---

 
---

## 📍 Key Findings
- Average overspend: **10–20%** above plan.
- Cost drivers: **Cloud**, **Licensing**, **R&D Infrastructure**.
- Underperforming forecast accuracy across high-cost IT areas.
- Stable and efficient spend management in APAC regions.

---

## 💡 Recommendations
1. Improve **forecast accuracy** using historical trends.
2. Establish **cost alerts** for >10% variance in monthly spend.
3. Separate **recurring vs one-time** IT expenses for better tracking.
4. Optimize **cloud and license management** to reduce overspending.
5. Continue monitoring via **Power BI live dashboard**.

---

## 🧰 Tools & Technologies Used
- **Power BI Desktop** — Data modeling & dashboard visualization  
- **Power Query** — Data cleaning & transformation  
- **DAX (Data Analysis Expressions)** — Measures and KPIs  
- **Excel** — Raw data preparation and exploration

---

## 📸 Dashboard Preview
*(Insert your Power BI dashboard screenshot here)*  
Example:  
![Dashboard Preview](images/it_expenditure_dashboard.png)

---

## 📂 Repository Structure
