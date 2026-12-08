# 🚗 Week-12 Task – Automobile Analytics Dashboard

## 📌 Project Overview

This project focuses on automobile data analysis using Microsoft Power BI. It includes data cleaning, missing value handling, feature engineering, DAX calculations, and interactive dashboard development.

## 📂 Dataset Details

- **Dataset:** `Automobile_data.csv`
- **Table Name:** `Automobile_Clean`
- **Total Records:** 205
- **Total Original Columns:** 26

## 🛠️ Tools Used

- Microsoft Power BI
- Power Query Editor
- DAX
- CSV Dataset

## 📊 Dashboard Preview

<img width="885" height="499" alt="Screenshot 2026-12-08 225742" src="https://github.com/user-attachments/assets/1157530b-e6c3-4d3a-a191-f8588a89f092" />


## 🧹 1. Data Cleaning and Transformation

- Replaced `?` values with null values.
- Handled missing numerical values using median.
- Handled missing categorical values using mode.
- Retained missing values in the price column.
- Changed columns to appropriate data types.
- Created a Vehicle ID using an index column.
- Renamed the query to `Automobile_Clean`.

### Missing Value Handling

| Column | Method | Value |
|---|---|---|
| normalized-losses | Median | 115 |
| num-of-doors | Mode | four |
| bore | Median | 3.31 |
| stroke | Median | 3.29 |
| horsepower | Median | 95 |
| peak-rpm | Median | 5200 |
| price | Retained null values | — |

## ⚙️ 2. Feature Engineering – Calculated Columns

Created the following calculated columns using DAX:

1. Power-to-Weight Ratio
2. Engine Size Category
3. Fuel Efficiency Category
4. Vehicle Volume
5. Cylinder Count
6. Engine Size per Cylinder

## 📐 3. DAX Measures

- Avg Price
- Avg Horsepower
- Avg Engine Size
- Avg Highway MPG
- Total Vehicles

## 📈 4. Dashboard Visualizations

1. **KPI Cards:** Average Price, Average Horsepower, Average Engine Size, Average Highway MPG.
2. **Scatter Chart:** Analyzes the relationship between horsepower, price, and engine size.
3. **Matrix:** Compares automobile details by body style and drive wheels.
4. **Bar Chart:** Compares average price by automobile make.
5. **Donut Chart:** Displays fuel type distribution.
6. **Interactive Slicers:** Make, Body Style, Drive Wheels, and Fuel Type.

## 🎨 5. Dashboard Theme

| Element | Colour Code |
|---|---|
| Visual Background | `#08243B` |
| KPI Background | `#0B304B` |
| Primary Teal | `#00D5C5` |
| Secondary Aqua | `#62D6C6` |
| Gold | `#F4B942` |
| Main Text | `#FFFFFF` |
| Secondary Text | `#D5E5F0` |
| Borders and Gridlines | `#12617A` |

## 🎯 6. Project Objectives

- Clean and transform automobile data.
- Handle missing values.
- Perform feature engineering using DAX.
- Analyze automobile prices and engine performance.
- Compare fuel efficiency and vehicle characteristics.
- Develop an interactive Power BI dashboard.

## 📁 7. Project Files

- `Automobile_data.csv` – Original dataset.
- `Automobile_Analytics.pbix` – Power BI dashboard.
- `Automobile_Dashboard.png` – Dashboard screenshot.

## ✅ Final Outcome

Developed an interactive Automobile Analytics Dashboard using Microsoft Power BI to explore automobile pricing, engine specifications, fuel efficiency, and vehicle characteristics.
