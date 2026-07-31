# 📊 E-Commerce Sales Performance \& Growth Analytics Dashboard

!\[Power BI](https://img.shields.io/badge/Power\_BI-F2C811?style=for-the-badge\&logo=powerbi\&logoColor=black)
!\[DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge\&logo=microsoft\&logoColor=white)
!\[Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge\&logo=microsoft-excel\&logoColor=white)
!\[Data Analytics](https://img.shields.io/badge/Data\_Analytics-4682B4?style=for-the-badge\&logo=analytics\&logoColor=white)

\---

## 📌 Executive Summary

The **E-Commerce Sales Performance \& Growth Analytics Dashboard** provides interactive, end-to-end operational visibility into sales dynamics, revenue streams, customer segmentation, promotion efficiency, and return risks across multi-channel retail and wholesale operations.

By consolidating transactional records spanning **1,500 orders (Jan 2023 – Jun 2025)**, this project translates raw transactional data into actionable commercial strategies, DAX logic patterns, and dynamic reporting visuals for executive decision-makers.

\---

## 📈 Key Performance Indicators (KPIs)

* **Gross Revenue:** `$4,379,992.43`
* **Net Revenue (Excl. Returns):** `$3,269,902.76`
* **Returned Order Value:** `$1,110,089.66` (Return Rate: **24.80%**)
* **Total Orders:** `1,500 Orders` (*756 Wholesale / 744 Retail*)
* **Average Order Value (AOV):** `$2,919.99`
* **Promotion Usage:** **75.33%** of total orders (`1,130` orders utilized a promo code)

\---

## 🛠️ Data Model Architecture (Star Schema)

To optimize query performance and DAX calculations, the dataset is modeled in a **Star Schema** inside Power BI Desktop:

```
                  ┌────────────────────────┐
                  │      Dim\_Calendar      │
                  └───────────┬────────────┘
                              │ 1
                              │
                              │ \*
┌────────────────────────┐    │    ┌────────────────────────┐
│      Dim\_Product       ├────┼────┤       Fact\_Sales       │
└────────────────────────┘ 1  │  \* └───────────┬────────────┘
                              │                │ \*
┌────────────────────────┐    │                │
│       Dim\_Region       ├────┘                │ 1
└────────────────────────┘ 1       ┌───────────┴────────────┐
                                   │       Dim\_Store        │
                                   └────────────────────────┘
```

### Table Specifications:

1. **`Fact\_Sales`**: Core transactional table (`OrderID`, `OrderDate`, `CustomerType`, `Salesperson`, `TotalPrice`, `Quantity`, `Returned`, `Promotion`).
2. **`Dim\_Calendar`**: DAX-generated calendar table spanning 2023–2025.
3. **`Dim\_Product`**: Product category dimension (`Laptop`, `Tablet`, `Monitor`, `Printer`, `Chair`, `Desk`, `Phone`).
4. **`Dim\_Region`**: Geographic lookup table (`North`, `East`, `West`, `Central`, `South`) mapped to Region Managers.
5. **`Dim\_Store`**: Store locations (`Store A`, `Store B`, `Store C`, `Store D`).

\---

## 🧮 DAX Measures Library Highlights

The repository contains modular, production-ready DAX measure files organized in the `DAX\_Measures\_Repository/` directory:

|Folder / File Name|Description|Key DAX Functions Used|
|-|-|-|
|`01\_Core\_Financial\_\&\_Volume.txt`|Core financial KPIs (Revenue, AOV, Order Counts, Return Rates).|`SUM`, `DISTINCTCOUNT`, `DIVIDE`|
|`02\_Wholesale\_Channel\_Measures.txt`|Wholesale segment metrics, revenue share %, and top performer logic.|`CALCULATE`, `TOPN`, `ADDCOLUMNS`, `MAXX`|
|`03\_Retail\_Channel\_Measures.txt`|Retail segment metrics, revenue share %, and top performer logic.|`CALCULATE`, `TOPN`, `FORMAT`|
|`04\_Promotion\_Impact\_Measures.txt`|Promotional sales share %, campaign breakdown, and AOV per promo status.|`ISBLANK`, `NOT`, `DIVIDE`|
|`05\_Salesperson\_Performance\_Measures.txt`|Leaderboards for top revenue, highest AOV, and max order volume.|`TOPN`, `MAXX`, `VALUES`|
|`06\_Conditional\_Formatting\_Colors.txt`|Dynamic HEX color codes for performance status and bar chart highlights.|`SWITCH`, `TRUE`, `MAXX`, `ALLSELECTED`|
|`07\_Order\_Ledger\_Measures.txt`|Status tags (`Completed` vs `Returned`) and background color formatting.|`SELECTEDVALUE`, `IF`|
|`08\_Date\_Table\_Calendar\_DAX.txt`|DAX Calendar table script and `DeliveryDays` calculated column logic.|`ADDCOLUMNS`, `CALENDAR`, `DATEDIFF`|

\---

## 📊 Commercial Insights \& Channel Breakdown

### 1\. Channel Performance (Wholesale vs. Retail)

* **Wholesale Channel:** **756 Orders** (50.40% Share) | **$2,184,466.84** Revenue

  * *Top Wholesale Salesperson:* **Carlos** (146 Orders / 54.07% Wholesale Share)
  * *Top Wholesale Product:* **Laptop** (125 Orders / 55.31% Wholesale Share)
* **Retail Channel:** **744 Orders** (49.60% Share) | **$2,195,525.59** Revenue

  * *Top Retail Salesperson:* **Eva** (130 Orders / 55.08% Retail Share)
  * *Top Retail Product:* **Phone** (56.41% Retail Share) / **Tablet** (123 Orders)

### 2\. Promotion Efficiency

* **`FREESHIP`**: Top revenue generator (**$1,238,076.92** across 419 orders) with highest AOV (**$2,954.84**).
* **`SAVE10`**: Generated **$989,656.81** (338 orders).
* **`WINTER15`**: Generated **$1,078,011.93** (373 orders).
* **Full Price (No Promo)**: Accounts for **24.67%** of total order volume.

### 3\. Salesperson Performance Leaderboard

1. 🥇 **Bob**: Top Revenue Leader (**$796,780.52** | Highest AOV: **$3,278.93**)
2. 🥈 **Alice**: **$786,165.84** Gross Revenue (259 Orders)
3. 🥉 **Frank**: **$714,641.52** Gross Revenue (243 Orders)
4. **Carlos**: **270 Orders** (Highest overall order volume)
5. **Eva**: **79.24% Promo Usage Rate** (Highest promo adoption)

\---

## 🚀 How to Setup in Power BI Desktop

1. **Import Source Data:**

   * Open Power BI Desktop $
ightarrow$ Click **Get Data** $
ightarrow$ Select **Excel Workbook** $
ightarrow$ Choose `Product-Sales-Region.xlsx`.
2. **Create Calendar Table:**

   * Go to **Modeling** tab $
ightarrow$ **New Table** $
ightarrow$ Paste script from `08\_Date\_Table\_Calendar\_DAX.txt`.
3. **Establish Relationships:**

   * Open **Model View** $
ightarrow$ Drag `Calendar\[Date]` to `Fact\_Sales\[OrderDate]` (1-to-Many).
4. **Add DAX Measures:**

   * Go to **Home** tab $
ightarrow$ **Enter Data** $
ightarrow$ Create `\_Key Measures` table.
   * Right-click `\_Key Measures` $
ightarrow$ Select **New Measure** $
ightarrow$ Paste formulas from the `DAX\_Measures\_Repository/` files.
5. **Configure Visuals:**

   * Use the provided conditional formatting DAX measures in the `fx` properties of callout cards, bar charts, and table rows.

\---

## 📝 License \& Citation

This project was developed for analytics portfolio demonstration. Feel free to fork, adapt, and build upon the DAX patterns and dashboard structures.

