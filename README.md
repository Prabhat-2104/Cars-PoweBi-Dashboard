# 🚗 Car Sales Dashboard – Power BI

## 📌 Project Overview

This project is a **Power BI Dashboard** for analyzing car sales, revenue, and inventory trends.
It provides insights into **overall sales, dealer performance, car models, revenue, and inventory management**.

The dataset used: **Car_Automobile_Sales.csv**

---

## 🎯 Key Features

### 1. **Overall Sales Trend**

* Total Cars Sold over the last **3 years**.
* Monthly sales trends visualized using **line charts**.

### 2. **Dealer-wise Performance**

* Comparison of sales performance across all dealers.
* Identification of **best-performing dealer** and **lowest-performing dealer**.

### 3. **Car Model Analysis**

* Best-selling car model.
* Model with the **highest unsold stock**.

### 4. **Revenue Insights**

* Total revenue analyzed by **Year, Month, Dealer, and Car Model**.
* Car model contributing the **highest revenue**.

### 5. **Inventory Analysis**

* Ratio of **Sold vs Unsold cars**.
* Months with **unusually high unsold inventory**.

### 6. **KPIs (Key Performance Indicators)**

* ✅ Total Cars Produced
* ✅ Total Cars Sold
* ✅ Unsold Inventory %
* ✅ Total Revenue
* ✅ Average Revenue per Car Sold

### 7. **Year-over-Year Growth**

* Comparison of **2023 vs 2024 vs 2025** in terms of **Sales and Revenue**.

### 8. **Advanced DAX (Optional)**

* Cumulative sales measure (running totals).
* Profitability measure assuming a fixed margin % on revenue.

---

## 📊 Dataset Columns (Car_Automobile_Sales.csv)

The dataset includes (example fields):

* `Year`
* `Month`
* `Dealer`
* `Car_Model`
* `Produced_Cars`
* `Sold_Cars`
* `Price_per_Car`

---

## ⚙️ DAX Measures Used

```DAX
-- Total Cars Produced
Total Cars Produced = SUM(Car_Automobile_Sales[Produced_Cars])

-- Total Cars Sold
Total Cars Sold = SUM(Car_Automobile_Sales[Sold_Cars])

-- Unsold Cars
Unsold Cars = SUM(Car_Automobile_Sales[Produced_Cars]) - SUM(Car_Automobile_Sales[Sold_Cars])

-- Unsold Inventory %
Unsold Inventory % = DIVIDE([Unsold Cars], SUM(Car_Automobile_Sales[Produced_Cars]), 0) * 100

-- Total Revenue
Total Revenue = SUMX(Car_Automobile_Sales, Car_Automobile_Sales[Sold_Cars] * Car_Automobile_Sales[Price_per_Car])

-- Average Revenue per Car Sold
Avg Revenue per Car Sold = DIVIDE([Total Revenue], [Total Cars Sold], 0)

-- Cumulative Sales
Cumulative Sales = CALCULATE([Total Cars Sold], FILTER(ALLSELECTED(Car_Automobile_Sales[Month]), Car_Automobile_Sales[Month] <= MAX(Car_Automobile_Sales[Month])))

-- Profitability (Assume 20% margin)
Profitability = [Total Revenue] * 0.2
```

---

## 📈 Visuals in Dashboard

* **Line Charts** → Monthly/Yearly Sales Trends
* **Bar Charts** → Dealer Performance, Car Model Analysis
* **Donut Charts** → Sold vs Unsold Cars
* **Cards/KPIs** → Total Cars Produced, Sold, Revenue, Unsold %
* **Matrix Table** → Revenue by Year, Month, Dealer, and Car Model

---

## 🚀 How to Run

1. Download this repository.
2. Open the Power BI file (`Car_Sales_Dashboard.pbix`).
3. Load the dataset (`Car_Automobile_Sales.csv`).
4. Refresh and interact with the visuals.

---

## 📌 Insights You Can Get

* 📊 Sales trends and seasonality.
* 🏆 Best-performing dealers and models.
* 📉 Inventory inefficiencies (high unsold cars).
* 💰 Revenue contributions by model and dealer.
* 📈 Year-over-Year growth patterns.
* 📦 Profitability estimation with margins.

---

## 🛠 Tools Used

* **Power BI Desktop**
* **DAX (Data Analysis Expressions)**
* **CSV Dataset (Car_Automobile_Sales.csv)**

---

## 🤝 Contribution

Feel free to fork this repo, open issues, and submit PRs to improve the dashboard.

---


