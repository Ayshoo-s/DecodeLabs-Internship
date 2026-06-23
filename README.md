# DecodeLabs-Internship

# E-Commerce Data Analytics Project

## 📌 Project Overview
This project showcases a complete end-to-end structed data analytics executed on an e-commerce order dataset containing 1,200 transaction records. The project covers programmatic data cleaning and transformation using colab, relational database performance querying via MySQL, and a comprehensive exploratory analytics deep dive and interactive dashboard built in Microsoft Excel.

---

### Data Sources
Sales Data: The primarydataset used for this analysis in the ![My Data Analytics Project 1 and 2](my_data_analytics_project_1_and_2.xlsx) file, containing sheets with raw datsets, cleaned datasets, pivot tables, calculations, visualizations, and summary. as well as detailed information about each sale made by the company.

## Tools
- Google Colab
- Excel
- MySQL Workbench8.0


### Data Cleaning & Preprocessing

 In the initial preparation phase, I performed the following tasks;
1. Data import and inspection.
2. Handling missing values.
Data cleaning and formatting.
![Google Colab Dataset Upload](colab_datasets_upload.png)
![Google Colab Data Cleaning Process](colab_cleaning.png)


### Exploratory Data Analysis

EDA involved exploring the sales data to answer key questions, such as:
- What are the peak sales periods?
- What is the overall sales trend?
- Which products are the top sales?
- What are the top marketing sources? 

### Data Analysis

![product_groupings](product_groupings.png)


Include some interesting code?features worked with

```sql
SELECT
Product,
    COUNT(`ï»¿OrderID`) AS total_orders,
    sum(Quantity) as total_unit_sold,
    SUM(TotalPrice) AS total_revenue,
    AVG(TotalPrice) AS average_order_value
FROM orders
group by Product
order by total_revenue desc;
```


#### Results/Findings:

The analysis results are summarized as follows:
1. The company’s sales peaked in 2023 but declined in 2024 and 2025, largely due to high cancellation and return rates, combined with a large proportion of transactions being driven by discounts and promotions.
2. The product category CHAIR is the best performing category in terms of sales and revenue.
3. The company faces high cancellation and return rates from their customers which leads to dissatisfaction or fulfillment issues.
4. Marketing channels like **Instagram and Facebook** drive strong acquisition but also show higher cancellation/return rates, while **Google and Email** are more effective for retention.

### Recommendations

Based on the analysis, we recommed the following status:
1. The company should limit blanket discounts and instead use other targeted promotions like rewards, or personalized offers.
2. use social media for awareness, and retention channels for repeat purchases.
3. Encourage repeat purchases through points systems, exclusive deals, or early access to new products.
4. Invest in faster shipping, better product quality checks, and clearer return policies to reduce churn.

### References
1. YouTube
2. Telegram

