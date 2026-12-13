# 📦 Supply Chain Mastery Project

An end-to-end **Excel-based Supply Chain Analytics workbook** that turns raw order, shipment, inventory, and supplier data into a live, formula-driven decision-support system — covering order fulfillment KPIs, inventory health, ABC classification, reorder/EOQ planning, and demand forecasting.

Every output in this workbook is a **live formula reading directly from the raw data tabs** — nothing is hardcoded or typed in. Change a value in the raw data and every downstream KPI, chart input, and reorder recommendation recalculates automatically.

---

## 📁 Repository / Workbook Structure

The workbook `Supply_Chain_Mastery_Project.xlsx` contains **8 sheets**, split into two groups: raw data sources and derived analysis sheets.

### Raw Data Sheets

| Sheet | Rows | Description |
|---|---|---|
| `Raw_Orders` | 2,429 orders | Customer order transactions — order date, customer, region, SKU, product, category, quantity, unit price, promised delivery date, order value, and delivery status. |
| `Raw_Shipments` | 2,429 shipments | Shipment-level fulfillment data — ship date, promised date, actual delivery date, carrier, quantity shipped vs. ordered, On-Time flag, In-Full flag, and OTIF (On-Time-In-Full) outcome. |
| `Raw_Inventory` | 15 SKUs | Master inventory data — warehouse, unit cost, unit price, stock on hand, lead time, ordering cost, holding cost %, annual demand, and average daily demand per SKU. |
| `Raw_Suppliers` | 8 suppliers | Supplier master data — category, country, average lead time, OTIF target vs. actual, quality rating, and cost index. |

### Analysis / Output Sheets

| Sheet | Purpose |
|---|---|
| `KPI Dashboard` | Consolidated scorecard of order fulfillment KPIs, inventory KPIs, and sales breakdowns by region and category. |
| `ABC Analysis` | Pareto (80/20) classification of SKUs by annual revenue contribution. |
| `Reorder EOQ Planner` | Safety stock, reorder point, and Economic Order Quantity (EOQ) calculations per SKU, backed by real monthly demand history. |
| `Demand forecast` | 3-month moving average forecast with a MAPE (Mean Absolute Percentage Error) back-test to validate forecast accuracy. |

---

## 📊 Sheet-by-Sheet Breakdown

### 1. `Raw_Orders`
Columns: `OrderID`, `OrderDate`, `CustomerID`, `Region`, `SKU`, `ProductName`, `Category`, `Qty_Ordered`, `Unit_Price`, `Promised_Date`, `Order_Value`, `Delivery_status`

The transactional backbone of the workbook — one row per customer order across 5 regions (North, South, East, West) and 5 categories (Apparel, Electronics, Groceries, Home & Kitchen, Sports), covering the full 2025 calendar year.

### 2. `Raw_Shipments`
Columns: `ShipmentID`, `OrderID`, `SupplierID`, `ShipDate`, `PromisedDate`, `ActualDeliveryDate`, `Carrier`, `QtyShipped`, `Quantity_ordered`, `On_Time`, `In_Full`, `OTIF`, `OTIF_Flag (1/0)`

Maps each order to its actual shipment outcome, enabling calculation of On-Time %, In-Full %, and combined OTIF % — the industry-standard measure of delivery performance.

### 3. `Raw_Inventory`
Columns: `SKU`, `ProductName`, `Category`, `Warehouse`, `UnitCost`, `UnitPrice`, `StockOnHand`, `LeadTimeDays`, `OrderingCost`, `HoldingCostPct`, `Annual_Demand`, `Average_Daily_Demand`

15 SKUs across 5 categories, forming the input layer for the ABC Analysis and Reorder/EOQ Planner sheets.

### 4. `Raw_Suppliers`
Columns: `SupplierID`, `SupplierName`, `Category`, `Country`, `AvgLeadTimeDays`, `OTIF_Target`, `QualityRating`, `CostIndex`, `Actual_OTIF%`

8 suppliers spanning multiple countries, each benchmarked against an OTIF target with a calculated actual OTIF performance.

### 5. `KPI Dashboard`
A single-page executive scorecard built entirely from live formulas, including:

**Order Fulfillment KPIs**
- Total Orders — `COUNTA` of all orders
- Total Order Value (₹) — `SUM` of order values
- Average Order Value (₹) — `AVERAGE` of order values
- On-Time % — `COUNTIF` of shipments marked "Yes" for on-time delivery
- In-Full % — `COUNTIF` of shipments marked "Yes" for in-full delivery
- OTIF % — combined On-Time-In-Full rate
- Perfect Order Rate — share of shipments hitting the OTIF flag
- Average Fulfilment Lead Time — average days between ship date and promised date

**Inventory KPIs**
- Total Inventory Value — `SUMPRODUCT` of unit cost × stock on hand
- Estimated Annual COGS — `SUMPRODUCT` of annual demand × unit cost
- Inventory Turnover — Annual COGS ÷ Total Inventory Value
- Days Inventory Outstanding — 365 ÷ Inventory Turnover

**Sales Breakdowns**
- Sales by Region — total order value, order count, and average order value for North, South, East, West
- Sales by Category — total order value and order count for Apparel, Electronics, Groceries, Home & Kitchen, Sports

> All figures are calculated using `SUMIF`, `COUNTIF`, `AVERAGEIF`, and `SUMPRODUCT` formulas referencing the raw data tabs (plus a structured Excel Table for the region breakdown) — no manually typed values.

### 6. `ABC Analysis`
A classic **Pareto (80/20) inventory classification**, ranking all 15 SKUs by annual revenue (Annual Demand × Unit Price), then computing cumulative revenue and cumulative % to assign each SKU a class:

- **Class A** — top ~80% of cumulative revenue → tight control, frequent stock counts
- **Class B** — next ~15% of cumulative revenue → moderate control
- **Class C** — final ~5% of cumulative revenue → simple, infrequent review

Top contributors include USB-C Charger, Wireless Mouse, and Yoga Mat, which together already account for ~43% of total revenue.

### 7. `Reorder EOQ Planner`
The most analytically rich sheet — computes **Safety Stock, Reorder Point, and Economic Order Quantity (EOQ)** for every SKU using real demand variability rather than assumptions:

- **Demand Std Dev** — standard deviation of each SKU's 12 actual monthly demand totals (from a supporting monthly history table), scaled to a daily-equivalent by dividing by √30.4
- **Safety Stock** = Z-score × Demand Std Dev × √(Lead Time)
- **Reorder Point** = (Average Daily Demand × Lead Time) + Safety Stock
- **EOQ** = √((2 × Annual Demand × Ordering Cost) ÷ (Unit Cost × Holding Cost %))
- **Status** — flags each SKU as `Ok` or `Reorder Now` by comparing current Stock on Hand to the Reorder Point

The target service level (Z-score) is a single adjustable blue input cell (default 1.65 = 95% service level; 1.28 = 90%; 2.33 = 99%), so the entire reorder logic updates instantly if the business changes its target service level.

A supporting table beneath the planner shows the full **12-month demand history per SKU** for 2025, from which the standard deviations are derived — keeping the model fully auditable.

### 8. `Demand forecast`
A **3-month moving average forecast** with built-in accuracy validation:

- Actual units sold per month (all SKUs combined), Jan–Dec 2025
- 3-month moving average forecast (first available from April, once 3 prior months exist)
- Month-over-month growth %
- Absolute % error per month (forecast vs. actual)
- **Jan 2026 forecast**: ~6,309 units
- **MAPE (back-tested Apr–Dec 2025)**: ~9.5%, rated **highly accurate** by the sheet's own accuracy scale (< 10% = highly accurate, 10–20% = good, 20–50% = reasonable, > 50% = poor fit)

---

## 🧮 Key Formulas & Methods Used

| Concept | Formula |
|---|---|
| OTIF % | `COUNTIF(OTIF="Yes") / COUNTA(all shipments)` |
| Inventory Turnover | `Annual COGS / Total Inventory Value` |
| Days Inventory Outstanding | `365 / Inventory Turnover` |
| Safety Stock | `Z-score × Demand StdDev × √(Lead Time)` |
| Reorder Point | `(Avg Daily Demand × Lead Time) + Safety Stock` |
| EOQ | `√((2 × Annual Demand × Ordering Cost) / (Unit Cost × Holding Cost %))` |
| Demand Std Dev (daily) | `STDEV(12 monthly totals) / √30.4` |
| Moving Average Forecast | 3-month rolling average of prior months' actuals |
| MAPE | Mean of `\|Actual − Forecast\| / Actual` across all back-testable months |

Excel functions used throughout: `SUM`, `AVERAGE`, `COUNTA`, `COUNTIF`, `AVERAGEIF`, `SUMIF`, `SUMPRODUCT`, `STDEV`, `SQRT`, structured Table references (`Table5[...]`), and cross-sheet references.

---

## 🎯 Business Questions This Workbook Answers

1. **Are we delivering orders on time and in full?** → KPI Dashboard (On-Time %, In-Full %, OTIF %, Perfect Order Rate)
2. **Which products drive the most revenue, and how should we manage them differently?** → ABC Analysis
3. **When should we reorder each SKU, and how much should we order?** → Reorder EOQ Planner
4. **How much inventory should we hold as a safety buffer against demand uncertainty?** → Safety Stock calculation
5. **What will demand look like next month, and how reliable is that forecast?** → Demand Forecast + MAPE
6. **Which regions and categories generate the most sales?** → KPI Dashboard sales breakdowns
7. **How is inventory capital being utilized?** → Inventory Turnover & Days Inventory Outstanding

---

## 🛠️ How to Use This Workbook

1. **Open** `Supply_Chain_Mastery_Project.xlsx` in Microsoft Excel (or Google Sheets, with minor formula compatibility checks).
2. **Start with the `KPI Dashboard`** for a high-level health check of order fulfillment and inventory.
3. **Review `ABC Analysis`** to identify which SKUs deserve the tightest inventory control.
4. **Check `Reorder EOQ Planner`** for the `Status` column — any SKU flagged `Reorder Now` needs a purchase order.
5. **Use `Demand forecast`** to sanity-check next month's expected order volume against MAPE-validated accuracy.
6. To explore assumptions, update the **blue input cell** in `Reorder EOQ Planner` (target service level / Z-score) and watch Safety Stock, Reorder Point, and Status recalculate live.
7. All raw data tabs (`Raw_Orders`, `Raw_Shipments`, `Raw_Inventory`, `Raw_Suppliers`) can be refreshed with new data — every downstream sheet will update automatically as long as row ranges are preserved or extended.

---

## 📈 Dataset Snapshot

- **Time period:** January 2025 – December 2025
- **Orders:** 2,429
- **Shipments:** 2,429
- **SKUs tracked:** 15
- **Suppliers:** 8
- **Regions:** North, South, East, West
- **Categories:** Apparel, Electronics, Groceries, Home & Kitchen, Sports
- **Total Order Value:** ≈ ₹88.08M
- **Total Inventory Value:** ≈ ₹7.6M
- **Inventory Turnover:** ≈ 7.1x
- **Forecast MAPE:** ≈ 9.5% (highly accurate)

---

## 🧠 Skills Demonstrated

- Data modeling across relational raw-data tabs (orders ↔ shipments ↔ inventory ↔ suppliers)
- KPI design for supply chain fulfillment (OTIF, Perfect Order Rate)
- Inventory optimization theory: ABC/Pareto analysis, Safety Stock, Reorder Point, EOQ
- Statistical forecasting: moving averages and back-tested forecast accuracy (MAPE)
- Advanced Excel: `SUMPRODUCT`, `AVERAGEIF`, structured Tables, cross-sheet live formulas, dynamic Z-score-driven modeling

---

## 📌 Notes

- All KPIs and analytical outputs are **formula-driven**, not static values — this workbook is designed to be a reusable, auditable template that can be repointed at new raw data.
- The **Reorder EOQ Planner**'s demand variability is calculated from **real 12-month order history per SKU**, not an assumed distribution, making the safety stock and reorder point figures defensible for real business use.
- The **Demand Forecast**'s MAPE is back-tested against actual historical results (Apr–Dec 2025), not asserted — giving a transparent measure of how much to trust the Jan 2026 forecast.

---
