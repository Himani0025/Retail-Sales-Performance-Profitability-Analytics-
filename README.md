# End-to-End Retail Sales Performance & Customer Analytics

##  Project Overview
This project focuses on analyzing large-scale retail transaction data to uncover actionable business insights related to sales performance, product contribution, customer behavior, and geographic trends.

The goal was to transform raw transactional data into meaningful dashboards that support data-driven decision-making for business stakeholders.

---

## Dataset
- **Source:** Kaggle – Online Retail Dataset 
- **Dataset Link:** https://www.kaggle.com/datasets/online-retail-dataset
- **Size:** 500,000+ rows  
- **Columns:**  InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country  

*Note:* The dataset is not uploaded to GitHub due to file size limitations.  
Instructions to reproduce the project are provided.

---

## Data Cleaning & Transformation (SQL)
Performed using **MySQL Workbench**:

- Removed cancelled orders (InvoiceNo starting with 'C')
- Removed records with zero or negative quantity
- Removed invalid unit prices
- Created a calculated column:
  - **Revenue = Quantity × UnitPrice**

---

## Business Analysis Performed (SQL)
- Top 10 products by revenue
- Revenue by country
- Total number of orders
- Average revenue per order

---

## Power BI Dashboards
Connected MySQL database to Power BI and created **4 interactive dashboards**:

### Page 1: Executive Summary
- Total Revenue
- Total Orders
- Average Revenue per Order
- Monthly Sales Trend
- Revenue by Country (Map)

### Page 2: Product Performance
- Top products by revenue
- Quantity vs revenue analysis
- Product-level performance table

### Page 3: Customer Analytics
- Revenue contribution by customers
- Customer distribution
- Customer behavior insights

### Page 4: Business Insights & Risk
- Identification of low-performing products
- Country-wise revenue comparison
- Business risk indicators

*(Dashboard screenshots are provided in the repository)*

---

## Tools & Technologies Used
- **SQL (MySQL Workbench)** – Data cleaning & analysis  
- **Power BI** – Data modeling & dashboard creation  
- **Excel** – Data validation  
- **GitHub** – Project documentation & version control  

---

## Key Insights
- A small number of products contribute to a large share of total revenue
- Certain countries generate higher revenue consistently
- Data cleaning significantly improved the accuracy of revenue metrics
- Dashboards enable quick identification of business opportunities and risks

---

## Business Value
This project helps stakeholders:
- Identify revenue-driving products
- Understand geographic sales distribution
- Monitor overall business performance
- Support strategic decision-making using data

---

## How to Reproduce This Project
1. Download the dataset from Kaggle or from the link I shared above
2. Import it into MySQL Workbench
3. Run the SQL queries provided in the **SQL-Queries** folder
4. Connect MySQL to Power BI
5. Recreate dashboards using the provided logic

---

## Author
**Himani Sharma**  
Aspiring Data Analyst | SQL | Power BI | Analytics
