# E-Commerce Sales Data Analysis using Python

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of an e-commerce sales dataset using Python. The main objective is to analyze sales performance, customer purchasing behavior, product demand, payment preferences, and order trends to generate meaningful business insights.

The project includes data exploration, data cleaning, business analysis, and data visualization using Python libraries.

## Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values and duplicate records.
- Clean inconsistent text formats and invalid data.
- Perform Exploratory Data Analysis (EDA).
- Analyze sales, products, categories, cities, and payment methods.
- Identify monthly sales trends and order patterns.
- Create visualizations and a consolidated sales dashboard.
- Generate meaningful business insights.

## Dataset Information

- **Total Records:** 1,000
- **Total Columns:** 13
- **Dataset Type:** Synthetic E-Commerce Orders Dataset

### Dataset Columns

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| customer_name | Customer name |
| email | Customer email |
| phone | Customer phone number |
| city | Customer city |
| order_date | Order date |
| product | Product name |
| category | Product category |
| quantity | Units ordered |
| price | Unit price |
| discount_pct | Discount percentage |
| payment_method | Payment method |
| status | Order status |

## Tools and Technologies

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations and missing-value handling
- **Matplotlib** – Data visualization
- **Jupyter Notebook** – Development environment

## Project Workflow

1. Data Loading and Exploration
2. Data Understanding
3. Data Cleaning
   - Handling missing values
   - Removing duplicate records
   - Standardizing customer names
   - Cleaning email and phone columns
   - Handling invalid dates and numerical values
   - Standardizing payment methods and order statuses
4. Exploratory Data Analysis
5. Business Question Analysis
6. Data Visualization
7. Dashboard Creation
8. Business Insights and Recommendations

## Business Questions

The project answers 15 business questions:

1. Which category has the highest number of orders?
2. Which product generates the highest total revenue?
3. Which city has the highest number of orders?
4. Which payment method is most preferred by customers?
5. What is the monthly sales revenue?
6. Which order status is most common?
7. Which product has the highest average selling price?
8. Which month has the highest number of orders?
9. Which city generates the highest revenue?
10. What is the Average Order Value (AOV)?
11. Which category generates the highest revenue?
12. What is the order cancellation rate?
13. Which products are most frequently ordered?
14. How do discount levels relate to revenue?
15. Which payment method generates the highest revenue?

## Key Business Insights

The following findings were obtained from the analysis:

| Metric | Result |
|---|---:|
| Total Orders | 1,000 |
| Total Gross Revenue | ₹12,024,797.51 |
| Average Order Value | ₹12,024.80 |
| Cancellation Rate | 10.30% |
| Highest Order Category | Accessories |
| Highest Payment Revenue | UPI |

### Important Findings

- Accessories recorded the highest category-wise order count, with 616 orders among records with known categories.
- UPI was the most preferred payment method and generated the highest gross revenue.
- Delivered was the most common order status, with 591 records.
- The order cancellation rate was 10.30%.
- Sales performance was analyzed across months, cities, products, and categories.

## Data Visualization and Dashboard

A consolidated E-Commerce Sales Dashboard was created using Matplotlib.

The dashboard includes four KPI metrics:

- Total Orders
- Total Revenue
- Average Order Value
- Cancellation Rate

It also includes four visualizations:

- Category-wise Order Count – Bar Chart
- Monthly Sales Revenue – Line Chart
- Payment Method Distribution – Pie Chart
- Order Status Distribution – Bar Chart



*Adjust the filenames and folders to match the files you actually upload.*

## How to Run This Project

1. Clone this repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder.

3. Install the required libraries.

```bash
pip install pandas numpy matplotlib jupyter
```

4. Open Jupyter Notebook.

```bash
jupyter notebook
```

5. Open `E-commerce Sales Data Analysis.ipynb`.

6. Update the dataset file path if required and run the notebook cells in order.

## Important Notes and Limitations

- The dataset is synthetic and intended for learning and portfolio purposes.
- Some missing values remain in the final cleaned dataset and are documented.
- Gross revenue is calculated as quantity × price, before discounts.
- Average Order Value is an estimate because some records contain incomplete sales information.
- Discount comparisons should be interpreted carefully and do not establish a causal relationship.

## Conclusion

This project provided practical experience in the end-to-end Exploratory Data Analysis workflow using Python.

Through Pandas and NumPy, the dataset was inspected and cleaned. Business questions were answered using data analysis techniques, and Matplotlib was used to create visualizations and a consolidated dashboard.

The project demonstrates how raw e-commerce data can be transformed into meaningful business insights to support data-driven decision-making.

---

**Project:** E-Commerce Sales Data Analysis  
**Domain:** Data Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Jupyter Notebook
