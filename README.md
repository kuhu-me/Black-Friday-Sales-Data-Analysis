# 🛍️ Black Friday Sales Data Analysis

## 📌 Project Overview

This project performs an in-depth analysis of a Black Friday sales dataset to understand **customer behavior, product trends, and revenue patterns**. The goal is to extract meaningful insights that can help businesses improve marketing strategies, inventory planning, and decision-making.

---

## 🎯 Objectives

* Analyze customer demographics (Age, Gender, Marital Status, City)
* Identify high-value customer segments
* Study product category performance
* Understand purchasing behavior and spending patterns
* Detect and analyze outliers
* Generate actionable business insights

---

## 📂 Dataset Description

The dataset contains transactional data with the following key features:

* **User_ID** → Unique customer identifier
* **Product_ID** → Unique product identifier
* **Gender** → Male/Female
* **Age** → Age group of customer
* **Occupation** → Customer occupation
* **City_Category** → A, B, C
* **Stay_In_Current_City_Years** → Years in current city
* **Marital_Status** → 0 (Unmarried), 1 (Married)
* **Product_Category_1,2,3** → Product categories
* **Purchase** → Amount spent (Target Variable)

---

## 🔍 Exploratory Data Analysis (EDA)

### ✔️ Univariate Analysis

* Purchase distribution is **right-skewed**
* Most customers belong to **26–35 age group**
* Male customers dominate the dataset

### ✔️ Bivariate Analysis

* Males have higher average purchase than females
* Age group **26–35 contributes highest revenue**
* City Category **B generates maximum sales**

### ✔️ Multivariate Analysis

* Gender + Age → Males (26–35) are top spenders
* City + Gender → City B males contribute most
* Product Category + Age → Spending varies across categories

---

## 📦 Product Insights

* Categories **1, 5, and 8** are most popular
* Category **1 generates highest total revenue**
* Category **10 has highest average purchase (premium products)**
* Demand is concentrated in a few categories

---

## 👥 Customer Insights

* High-frequency users contribute significantly to revenue
* Males consistently spend more across all segments
* Marital status has minimal impact on purchasing behavior

---

## 🏙️ City Insights

* City Category **B is the most profitable region**
* Followed by **C and A**
* Customer distribution varies across cities

---

## ⚠️ Outlier Analysis

* Outliers represent **high-value customers and products**
* These are not errors but **important business contributors**
* Removing them may reduce model accuracy and insights

---

## 📊 Visualizations Used

* Bar Charts
* Box Plots
* Violin Plots
* Heatmaps
* Distribution Plots

Libraries used:

* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Plotly**

---

## 🧠 Key Findings

* Male customers, especially **age 26–35**, drive most revenue
* A small number of products dominate sales
* Spending behavior is influenced more by **gender than marital status**
* Sales follow a **skewed distribution with high-value outliers**

---

## 💡 Business Recommendations

* Target **male customers aged 26–35** for marketing campaigns
* Focus on high-performing categories (**1, 5, 8**)
* Promote premium categories (like **Category 10**) for higher margins
* Optimize operations in **City Category B**
* Retain and engage **high-value customers (VIP users)**

---

## 🚀 Future Work

* Build predictive models for purchase amount
* Perform customer segmentation
* Implement recommendation systems
* Develop interactive dashboards

---

## 📌 Conclusion

This analysis highlights that **customer demographics, product categories, and city segmentation** play a crucial role in determining sales. Businesses can leverage these insights to optimize strategies, improve customer targeting, and maximize revenue.

---

## 🙌 Author

**Kuhu Mourya**

---
