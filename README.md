# 🍕 Pizza Sales Analysis & KPI Dashboard

An end-to-end data analysis, query engineering, and visualization project designed to monitor, analyze, and optimize pizza sales performance. This repository details Python-based data cleaning and exploratory analysis (Jupyter Notebook), backend SQL query validation, and an interactive Power BI dashboard for visual reporting.

---

## 🎯 Business Problem & Solutions Gathered

### The Business Problem
A pizza restaurant franchise accumulates large volumes of transactional sales logs (~48,620 transactions annually). However, without structuring, cleaning, and visualizing this data, the management struggles to:
1.  **Monitor Core Performance:** Instantly know key metrics like Total Revenue, Average Order Value, and Sales Volume.
2.  **Optimize Operations:** Schedule staffing and prep inventories efficiently according to peak ordering days and seasonal fluctuations.
3.  **Refine the Menu:** Identify which pizzas are driving sales, which sizes/categories customers prefer, and which underperforming items need modification or removal.

### The Solutions Gathered
*   **Operational Staffing Strategy:** Visualized daily sales show that order volume peaks heavily on **Friday and Saturday evenings**. The recommendation is to optimize staff shifts and kitchen preparedness on these days to decrease service times.
*   **Seasonal Inventory Planning:** Monthly trend analysis revealed peaks in **July and January**. Supplying ingredients and scheduling marketing promotions should align with these seasonal high points.
*   **Product & Menu Strategy:**
    *   **Promotion Focus:** *The Thai Chicken Pizza* (top revenue driver at ~$43K) and *The Classic Deluxe Pizza* (top order count driver at ~2.3K orders) should be featured prominently in marketing campaigns.
    *   **Menu Rationalization:** *The Brie Carre Pizza* is the worst-performing pizza across all metrics (revenue, quantity, and order count) and should be retired or restructured with a new recipe.
*   **Ingredient Optimization:** Text parsing in Python identified **Garlic** (27,422 counts) and **Tomatoes** (26,601 counts) as the most frequently consumed ingredients, indicating they are critical supply-chain items that require strict inventory control.

---

## 🐍 Python Data Wrangling & Exploratory Analysis

The exploratory phase of the project was conducted in Python (`Pizza_Sales_Analysis.ipynb`) to clean the dataset, analyze data distributions, and execute text-level parsing of ingredients.

### Data Wrangling Process:
1.  **Exploration & Profiling:** Inspected dataset structures, checked for missing values, and validated column data types across the **48,620 rows** and **12 columns**.
2.  **Date/Time Processing:** Parsed date strings to standardized datetime formats to extract day names and month names for trend analyses.
3.  **Granular Ingredient Exploding:** The raw dataset stored ingredients as comma-separated text (e.g., `"Sliced Ham, Pineapple, Mozzarella Cheese"`). To identify the most popular ingredients, we split the text, exploded the lists into separate rows, trimmed leading whitespaces, and performed count aggregation:
    ```python
    ingredient_counts = (
        df['pizza_ingredients']
        .str.split(',')
        .explode()
        .str.strip()
        .value_counts()
        .reset_index()
        .rename(columns={'index':'ingredients', 'pizza_ingredients':'counts'})
    )
    ```

### Visualizations Generated in Python:
*   Bar charts representing order volumes across days of the week.
*   Line graphs mapping monthly sales fluctuations.
*   Pie/Donut charts demonstrating category-wise and size-wise distribution.
*   Bar plots ranking individual ingredient frequencies.

---

## 🗄️ SQL Query Development & Database Validation

SQL queries (`SQL Queries For Pizza Sales.docx`) were engineered to extract key transactional metrics directly from the database and perform data validation against the Python script and Power BI dashboards.

### 1. Key Performance Indicators (KPIs)
*   **Total Revenue:**
    ```sql
    SELECT SUM(total_price) AS Total_Revenue 
    FROM pizza_sales;
    ```
*   **Average Order Value (AOV):**
    ```sql
    SELECT SUM(total_price) / COUNT(DISTINCT order_id) AS Avg_order_value 
    FROM pizza_sales;
    ```
*   **Total Pizzas Sold:**
    ```sql
    SELECT SUM(quantity) AS Total_Pizza_Sold 
    FROM pizza_sales;
    ```
*   **Total Orders:**
    ```sql
    SELECT COUNT(DISTINCT order_id) AS Total_orders 
    FROM pizza_sales;
    ```
*   **Average Pizzas Per Order:**
    ```sql
    SELECT CAST(CAST(SUM(quantity) AS DECIMAL(10,2)) / 
           CAST(COUNT(DISTINCT order_id) AS DECIMAL(10,2)) AS DECIMAL(10,2)) AS Avg_pizza_per_order 
    FROM pizza_sales;
    ```

### 2. Trend & Distribution Queries
*   **Daily Trends (Total Orders):**
    ```sql
    SELECT DATENAME(DW, order_date) AS order_day, COUNT(DISTINCT order_id) AS total_orders 
    FROM pizza_sales
    GROUP BY DATENAME(DW, order_date)
    ORDER BY total_orders DESC;
    ```
*   **Monthly Trends (Total Orders):**
    ```sql
    SELECT DATENAME(MONTH, order_date) AS Month_Name, COUNT(DISTINCT order_id) AS total_orders 
    FROM pizza_sales
    GROUP BY DATENAME(MONTH, order_date)
    ORDER BY total_orders DESC;
    ```
*   **Percentage of Sales by Pizza Category:**
    ```sql
    SELECT pizza_category, SUM(total_price) AS category_sales,
           (SUM(total_price) * 100.0) / (SELECT SUM(total_price) FROM pizza_sales) AS percentage_of_total_sales
    FROM pizza_sales
    GROUP BY pizza_category
    ORDER BY category_sales DESC;
    ```
*   **Percentage of Sales by Pizza Size:**
    ```sql
    SELECT pizza_size, CAST(SUM(total_price) AS DECIMAL(10,2)) AS total_sales,
           CAST(SUM(total_price) * 100 / (SELECT SUM(total_price) FROM pizza_sales) AS DECIMAL(10,2)) AS percentage_of_sales
    FROM pizza_sales
    GROUP BY pizza_size
    ORDER BY percentage_of_sales DESC;
    ```

### 3. Product Performance Queries (TOP 5 & BOTTOM 5)
*   **Top 5 Pizzas by Revenue:**
    ```sql
    SELECT TOP 5 pizza_name, SUM(total_price) AS total_revenue 
    FROM pizza_sales 
    GROUP BY pizza_name
    ORDER BY total_revenue DESC;
    ```
*   **Bottom 5 Pizzas by Revenue:**
    ```sql
    SELECT TOP 5 pizza_name, SUM(total_price) AS total_revenue 
    FROM pizza_sales 
    GROUP BY pizza_name
    ORDER BY total_revenue ASC;
    ```
*   **Top 5 Pizzas by Quantity Sold:**
    ```sql
    SELECT TOP 5 pizza_name, SUM(quantity) AS total_quantity 
    FROM pizza_sales 
    GROUP BY pizza_name
    ORDER BY total_quantity DESC;
    ```
*   **Top 5 Pizzas by Total Orders:**
    ```sql
    SELECT TOP 5 pizza_name, COUNT(DISTINCT order_id) AS total_orders 
    FROM pizza_sales 
    GROUP BY pizza_name
    ORDER BY total_orders DESC;
    ```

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
