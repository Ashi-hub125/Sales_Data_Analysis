📊 **Sales Data Analysis Project**
--
🧠 Overview
-
This project analyzes detailed sales data to uncover insights such as regional performance, revenue trends, and product-wise sales growth.
It includes data cleaning, analysis, and visualization using Python (Pandas, Matplotlib).

📂 Dataset Information
-
**File:** sales_data_detailed.csv

**Rows:** 1200

**Columns:** Date, Region, Product, Category, Units Sold, Discount, Revenue, Cost, Sales

Contains random null values for *Discount, Units Sold, and Revenue.*

🧹 Data Cleaning Steps
-
 - Filled missing values using mode() for numerical columns.

 - Removed outliers where discount > 50%.

 - Replaced negative sales with zero.

 - Stored the cleaned dataset as cleaned_sales.csv.

📈 Key Analysis
-
 - Count of records by Region

 - Revenue filtering (₹50,000–₹150,000 range)

 - Profit margin calculation by region

 - Revenue growth (2023–2024)

 - Top 10 products by total revenue

 - Monthly sales trend

 - Units sold per product category

📊 Visualizations
-
**Bar Chart:** Total revenue by region

**Line Chart:** Monthly sales trend

**Bar Chart:** Top 10 products by revenue

⚙ Technologies Used
-
Python🐍

Pandas🐼

Matplotlib📊

Jupyter Notebook🗒️

Git & GitHub🔗

👩🏻‍💻 Author
Ashika Sadhik Batcha
