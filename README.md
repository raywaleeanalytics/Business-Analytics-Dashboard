# 📊 Business Analytics Dashboard

Welcome to the **Business Analytics Dashboard** — an interactive Streamlit application that helps businesses analyze **sales, purchases, inventory, and profit** in one unified view.

## 🚀 What This Dashboard Does

This dashboard turns raw CSV data into **clear business insights**.
Upload your data, apply filters, and instantly explore performance, stock health, and profitability — no technical skills required.

---

## 🧪 Quick Demo (Dry Run)

### 📥 Step 1: Download Sample Data

Use these CSV files:

* `products.csv`
* `purchases.csv`
* `sales.csv`

### 🚀 Step 2: Open the App

Launch the dashboard using the link above.

### 📂 Step 3: Upload Files

Upload the following in their respective sections:

* products.csv
* purchases.csv
* sales.csv

### 📅 Step 4: Select Date Range

Choose the time period you want to analyze.


### 📊 Step 5: View Insights

The dashboard automatically displays:

* ✅ Key KPIs (Revenue, Profit, ROI)
* 📉 Purchase vs Sales analysis
* 📦 Understocked & Overstocked products
* 💡 Smart product recommendations
* 📍 Location-wise performance breakdown

---

## 🔍 Project Overview

This is a **data-driven analytics dashboard** built with **Python, Streamlit, and Plotly**, designed to support faster and smarter business decisions.

It provides:

* Top-performing products by profit
* Profit distribution across categories
* Real-time inventory health monitoring
* Automated recommendations based on stock and sales trends
* Downloadable reports for further analysis

---

## ⚙️ Key Features

* Upload CSV files (`products`, `sales`, `purchases`)
* Filter data by:

  * Date range
  * Store location
  * Product category
* Interactive charts using **Plotly**
* Color-coded stock status tables
* Business recommendations for restocking or clearance
* Download filtered reports as CSV
* Clean, responsive UI built with Streamlit

---

## 🔧 How It Works

* Uploaded CSV files are processed and cleaned
* Date fields are converted for accurate filtering
* Sidebar filters allow selection of:

  * Date range
  * Store locations
  * Product categories
* Backend logic calculates:

  * Revenue, profit, ROI
  * Units sold
  * Stock status (under / over / optimal)

### Visual Outputs Include:

* 📊 Top 10 products by profit
* 🥧 Profit distribution by category
* 📦 Stock status tables with color highlights
* 💡 Business recommendations for inventory actions

---

## 🛠 Tech Stack

**Programming Language**

* Python 3.8+

**Libraries**

* Streamlit — Interactive dashboard
* Pandas — Data processing
* Plotly Express — Visualizations
* NumPy — Numerical operations
* Base64 — CSV download functionality
