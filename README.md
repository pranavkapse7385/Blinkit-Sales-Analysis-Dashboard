# BlinkIT Grocery Sales & Outlet Performance Dashboard (Excel)

An interactive Microsoft Excel dashboard analyzing **8,523 grocery product records** across BlinkIT outlets to uncover revenue drivers, product category performance, customer ratings, and outlet trends.

![BlinkIT Grocery Sales & Outlet Performance Dashboard](dashboard.png)

---

## 📊 Executive KPIs

| Metric | Value |
| :--- | :--- |
| **Total Sales** | **$1,201,681.49** (`$1.20M`) |
| **Average Sales per Item** | **$140.99** |
| **Total Number of Items** | **8,523** |
| **Average Customer Rating** | **3.97 / 5.0** |

---

## 🔍 Key Analytical Insights

### 1. Fat Content Performance
- **Low Fat** products dominate overall revenue, generating **$776,319.69 (64.60%)** of total sales across 5,517 items (combining `Low Fat` and `low fat` entries).
- **Regular Fat** products account for **$425,361.80 (35.40%)** of total sales across 3,006 items.
- Across every city tier (`Tier 1`, `Tier 2`, and `Tier 3`), Low Fat items consistently outsell Regular Fat items by roughly **1.8x**.

### 2. Top & Bottom Product Categories (16 Item Types)
- **Top-Performing Categories:**
  1. **Fruits and Vegetables:** $178,124.08 (`14.82%`)
  2. **Snack Foods:** $175,433.92 (`14.60%`)
  3. **Household:** $135,976.53 (`11.32%`)
  4. **Frozen Foods:** $118,558.88 (`9.87%`)
  5. **Dairy:** $101,276.46 (`8.43%`)
- **Lowest-Performing Categories:** **Seafood** ($9,077.87) and **Breakfast** ($15,596.70) contribute the smallest share of revenue.

### 3. Outlet Tier, Size & Type Breakdown
- **By Location Tier:** **Tier 3** cities lead revenue at **$472,133.03 (39.29%)**, followed by **Tier 2** at **$393,150.65 (32.72%)**, and **Tier 1** at **$336,397.81 (27.99%)**.
- **By Outlet Size:** **Medium-sized** outlets generate the highest sales (**$507,895.74 / 42.27%**), ahead of **Small** (**$444,794.17 / 37.01%**) and **High/Large** (**$248,991.59 / 20.72%**).
- **By Outlet Type:** **Supermarket Type1** is the primary revenue engine with **$787,549.89 (65.54%)** across 5,577 items, followed by **Grocery Store** ($151,939.15), **Supermarket Type2** ($131,477.78), and **Supermarket Type3** ($130,714.67). Average sales per item remain consistent across all outlet types (~$139.80–$141.68).

### 4. Outlet Establishment Trend (2011–2022)
- Sales by establishment year hover steadily around **$129K–$133K** for most cohorts (2012, 2014–2017, 2020, 2022), with a noticeable revenue peak for outlets established in **2018 ($204,522.26)** and the lowest volume from the **2011 cohort ($78,131.57)**.

---

## 🛠️ Excel Techniques & Dashboard Architecture
- **Data Source (`BlinkIT Grocery Data`):** 8,523 rows × 13 columns covering item attributes (`Item Fat Content`, `Item Type`, `Item Visibility`, `Item Weight`), outlet dimensions (`Outlet Establishment Year`, `Outlet Location Type`, `Outlet Size`, `Outlet Type`), `Sales`, and `Rating`.
- **Pivot Tables & Dynamic KPIs (`Sheet1`):** Built 10 Pivot Tables linked to dynamic `GETPIVOTDATA` KPI cards for automated aggregation.
- **Visualizations (`Sheet1` & `Sheet2`):** Doughnut charts (Fat Content & Outlet Size share), Bar/Column charts (Item Type, Fat by Tier, Outlet Type comparison), and an Area chart (Outlet Establishment Year trend) with interactive Slicers.

---

## 📁 Repository Structure
```text
├── BlinkIT Grocery Data Excel dashboard.xlsx   # Raw data, pivot tables, and interactive dashboard
├── dashboard.png                               # Dashboard screenshot
├── LICENSE                                     # MIT License
└── README.md                                   # Project documentation and key insights
