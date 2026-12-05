# Supply Chain & Logistics Optimization Decision Support System (DSS)

An end-to-end, Excel-based **Decision Support System (DSS)** designed to optimize supplier selection using **Total Cost of Ownership (TCO)**, minimize regional distribution costs across multiple warehouses, evaluate demand sensitivity (+30% stress test), and visualize executive-level KPIs.

---

## 🎯 Project Objectives
- **Supplier Selection (TCO & Performance):** Evaluate and select optimal suppliers for critical components (`PRC-101`, `PRC-202`) by balancing unit costs, quality/performance metrics, and total ownership costs rather than relying solely on purchase price.
- **Regional Logistics Optimization:** Dynamically assign regional demand across central and regional warehouses (**Gebze Ana Depo** vs. **İzmir Bölge Deposu**) to achieve minimum unit shipping costs.
- **Risk & Sensitivity Analysis (+30% Stress Test):** Simulate supply chain resilience and budget impact under a sudden +30% surge in regional demand.
- **Executive Reporting:** Consolidate operational outputs into a clean, gridline-free **Managerial Dashboard** for rapid decision-making.

---

## 📂 Workbook Architecture
1. **`TCO ve Performans`:** Evaluates vendor quotes, defect/performance penalties, and calculates TCO to flag primary (`En Uygun`) and backup (`Alternatif`) suppliers.
2. **`Sevkiyat ve Talep`:** Stores baseline regional demand, risk parameters, and the unit transportation cost matrix between depots and regions.
3. **`Lojistik_Optimizasyon`:** Core calculation engine using dynamic lookup and conditional logic (`INDEX/MATCH`, `MIN`, `IF`) to select optimal depots, compute baseline monthly budgets, and model +30% stress test scenarios.
4. **`Yonetici_Dashboard`:** High-level executive view featuring:
   - **KPI Cards:** Total Monthly Logistics Budget, +30% Stress Test Budget, and Warehouse Region Allocation Counts.
   - **Supplier Summary:** Winning suppliers per part code.
   - **Regional Cost Breakdown & Chart:** Comparative regional cost distribution table and column chart.

---

## 🛠️ Tools & Excel Techniques Used
- **Dynamic Lookups & Logic:** `INDEX/MATCH`, nested `IF`, `MIN`, `COUNTIF` (`EĞERSAY`), `SUM` (`TOPLA`)
- **Modeling Concepts:** Total Cost of Ownership (TCO), Network Flow / Depot Allocation, Sensitivity & Stress Testing
- **Data Visualization:** KPI Summary Cards, Structured Financial Tables, Column Charts
