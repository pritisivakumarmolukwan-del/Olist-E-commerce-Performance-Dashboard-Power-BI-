Olist E-commerce Performance Dashboard (Power BI)

An interactive Power BI dashboard analyzing the Olist Brazilian E-commerce public dataset, covering revenue performance, logistics efficiency, and customer retention.

📌 Overview

This dashboard was built to answer three core business questions:

Performance — How is revenue trending, and how does delivery delay affect customer satisfaction?
Logistics — How efficient is delivery across states, and what's the freight-cost burden relative to order value?
Customers — What share of customers are repeat buyers vs. one-time purchasers?
📊 Dashboard Pages
Page	Description
Overview	Total revenue, average review score, average delivery days, delay-bucket vs. review score analysis, revenue by customer city, and a review-score-vs-revenue scatter plot by product category
Logistics	Freight-to-price ratio and on-time delivery rate, broken down by seller/customer state
Customers	Repeat customers vs. total unique customers, customer type breakdown
🛠️ Tools & Techniques
Power BI Desktop for data modeling and visualization
DAX measures including delivery delay buckets, freight-to-price ratio, on-time delivery %, and repeat customer calculations
Data model built on the Olist orders, order items, and products tables with a date dimension table
Interactive slicers (Year, Customer State) for cross-filtering across visuals
📁 Dataset

Olist Brazilian E-Commerce Public Dataset (Kaggle) — includes orders, order items, products, customers, and reviews from 2016-2018.
