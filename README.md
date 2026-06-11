# 🍕 Pizza Sales Analysis & KPI Dashboard

An end-to-end data analysis and visualization project designed to monitor, analyze, and optimize pizza sales performance. This repository includes Python-based data analysis (Jupyter Notebook), SQL scripts for query-level data extraction, and an interactive Power BI dashboard for visual reporting.

---

## 📊 Interactive Power BI Dashboard

The project features a multi-page interactive Power BI dashboard (`FMCG Sales Dashboard.pbix`) that provides deep insights into sales performance, customer behavior, and product metrics.

### 1. Home Page Dashboard
This page provides a high-level overview of sales trends, daily/monthly ordering patterns, category performance, and size breakdowns.

![Pizza Sales Dashboard - Home Page](Images%20and%20Files/pizza_sales_dashboard_home.png)

### 2. Best & Worst Sellers Dashboard
This page highlights product performance, ranking the top 5 and bottom 5 pizzas based on revenue, quantities sold, and total orders.

![Pizza Sales Dashboard - Best & Worst Sellers](Images%20and%20Files/pizza_sales_dashboard_sellers.png)

---

## 📈 Key Performance Indicators (KPIs)

Based on the raw dataset containing **48,620 transactions** over the course of the year:

*   **Total Revenue:** `$817.86K`
*   **Total Orders:** `21,350`
*   **Total Pizzas Sold:** `49,574`
*   **Average Order Value:** `$38.31`
*   **Average Pizzas Per Order:** `2.32`

---

## 💡 Key Business Insights

### Busiest Days & Times
*   **Weekly Trend:** Orders are highest on weekends, particularly **Friday and Saturday evenings**.
*   **Monthly Trend:** Order volumes peak during **July and January**.

### Sales & Product Performance
*   **Category Performance:** The **Classic Category** contributes the most to sales, total orders, and overall revenue.
*   **Size Performance:** **Large (L)** size pizzas are the top revenue contributors.
*   **Most Popular Ingredients:** **Garlic** and **Tomatoes** are the most frequently used ingredients across all orders.

### Top & Bottom Performers
*   🏆 **Top Seller (Revenue):** **The Thai Chicken Pizza** (Contributing ~$43K in revenue).
*   🏆 **Top Seller (Quantity & Orders):** **The Classic Deluxe Pizza** (Selling over 2.5K units and generating over 2.3K orders).
*   ⚠️ **Worst Seller (All Metrics):** **The Brie Carre Pizza** (Contributes the least to revenue, quantity, and total orders).

---

## 📂 Project Structure

*   📁 **[Images and Files](file:///c:/Users/raman/OneDrive/Documents/pizza_project/Images%20and%20Files)**: Contains dashboard assets, screenshots, and visual designs.
    *   `pizza_sales_dashboard_home.png`: Home page visualization.
    *   `pizza_sales_dashboard_sellers.png`: Product ranking page visualization.
*   📁 **[downloaded data](file:///c:/Users/raman/OneDrive/Documents/pizza_project/downloaded%20data)**: Contains source data files.
    *   [pizza_sales.csv](file:///c:/Users/raman/OneDrive/Documents/pizza_project/downloaded%20data/pizza_sales.csv): Raw dataset (48,620 rows).
    *   [pizza_sales_excel_file.xlsx](file:///c:/Users/raman/OneDrive/Documents/pizza_project/downloaded%20data/pizza_sales_excel_file.xlsx): Raw dataset in Excel format.
    *   [Business Requirements Document.docx](file:///c:/Users/raman/OneDrive/Documents/pizza_project/downloaded%20data/Business%20Requirements%20Document.docx): Details on project objectives and specifications.
*   📄 **[Pizza_Sales_Analysis.ipynb](file:///c:/Users/raman/OneDrive/Documents/pizza_project/Pizza_Sales_Analysis.ipynb)**: Jupyter Notebook containing data import, cleaning, and exploratory data analysis using Pandas, Matplotlib, and Seaborn.
*   📄 **[SQL Queries For Pizza Sales.docx](file:///c:/Users/raman/OneDrive/Documents/pizza_project/SQL%20Queries%20For%20Pizza%20Sales.docx)**: Word document detailing backend SQL queries used to calculate key metrics, trends, and product rankings.
*   📄 **[FMCG Sales Dashboard.pbix](file:///c:/Users/raman/OneDrive/Documents/pizza_project/FMCG%20Sales%20Dashboard.pbix)**: The fully interactive Power BI dashboard file.

---

## 🛠️ Tech Stack & Tools Used
*   **Data Analysis:** Python (Pandas, NumPy)
*   **Data Visualization:** Python (Matplotlib, Seaborn, Plotly), Power BI
*   **Database Querying:** SQL (Metrics validation, trends calculation)
*   **Version Control:** Git & GitHub
