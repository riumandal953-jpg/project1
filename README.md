# 🛍️ Customer Shopping Behavior Analysis

A complete Data Analytics project that explores customer shopping behavior using **Python, MySQL, and Power BI**. The project analyzes transactional data to identify customer purchasing patterns, product preferences, subscription trends, and business insights that support data-driven decision-making.

---

## 📌 Project Overview

This project analyzes **3,900 customer shopping transactions** across multiple product categories. The objective is to transform raw transactional data into meaningful business insights through data cleaning, SQL analysis, and interactive Power BI visualizations.

---

## 📊 Dataset Information

- **Total Records:** 3,900
- **Total Columns:** 18

### Dataset Features

- **Customer Demographics**
  - Age
  - Gender
  - Location
  - Subscription Status

- **Purchase Details**
  - Item Purchased
  - Category
  - Purchase Amount
  - Season
  - Size
  - Color

- **Shopping Behavior**
  - Discount Applied
  - Previous Purchases
  - Purchase Frequency
  - Review Rating
  - Shipping Type

---

## 🛠️ Technologies Used

- 🐍 Python
- 📊 Pandas
- 🧮 NumPy
- 🗄️ MySQL
- 📈 Power BI
- 💻 Jupyter Notebook

---

## 🔄 Data Preprocessing

The dataset was cleaned and prepared using Python.

### Data Cleaning

- Imported dataset using Pandas
- Explored the dataset using `info()` and `describe()`
- Handled missing values in the **Review Rating** column using the median rating for each product category
- Renamed columns to **snake_case**
- Removed redundant columns
- Performed data consistency checks

### Feature Engineering

- Created **Age Group** categories
- Created **Purchase Frequency (Days)** feature

---

## 📈 SQL Business Analysis

The cleaned dataset was imported into PostgreSQL to answer important business questions.

### Analysis Performed

- Revenue by Gender
- High-Spending Discount Users
- Top 5 Highest Rated Products
- Shipping Type Comparison
- Subscribers vs Non-Subscribers Analysis
- Discount-Dependent Products
- Customer Segmentation
- Top 3 Products per Category
- Repeat Buyers vs Subscription Status
- Revenue by Age Group

---

## 📊 Power BI Dashboard

An interactive **Power BI Dashboard** was developed to visualize customer shopping behavior and business performance.

### Dashboard Features

- 📈 Sales & Revenue Trends
- 👥 Customer Demographics
- 🛍️ Product Category Performance
- 💳 Subscription Analysis
- 🚚 Shipping Type Insights
- 🎯 Customer Segmentation
- 📦 Purchase Behavior
- 📊 Interactive Filters & Slicers

### Dashboard Preview

<p align="center">
  <img src="images/powerbi-dashboard.png" alt="Customer Shopping Behavior Analysis Dashboard" width="100%">
</p>
<img width="718" height="344" alt="Screenshot 2026-07-19 003041" src="https://github.com/user-attachments/assets/200e23d7-49de-49e7-a725-eb78c907deae" />

> **Note:** Save the dashboard screenshot as **`images/powerbi-dashboard.png`** inside your repository.

---

## 💡 Business Recommendations

- Increase subscription adoption through exclusive offers.
- Launch customer loyalty programs.
- Optimize discount strategies.
- Promote top-rated products.
- Focus marketing on high-value customer segments.

---

## 📂 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Dataset/
├── Python/
│   ├── Data Cleaning
│   ├── Feature Engineering
│   └── Exploratory Data Analysis
│
├── SQL/
│   └── Business Queries
│
├── Power BI/
│   └── Dashboard.pbix
│
├── images/
│   └── powerbi-dashboard.png
│
├── README.md
└── Customer Shopping Behavior Analysis.pdf
```

---

## 🚀 Project Highlights

- ✅ End-to-End Data Analytics Project
- ✅ Data Cleaning & Feature Engineering with Python
- ✅ Business Analysis using MYSQL
- ✅ Interactive Power BI Dashboard
- ✅ Business Recommendations
- ✅ Real-world Retail Dataset

---

## 👩‍💻 Author

**Sonam Mandal**

📧 **Email:** riumandal953@gmail.com

🔗 **GitHub:** https://github.com/riumandal953-jpg

💼 **LinkedIn:** https://www.linkedin.com/in/riya-mandal-436451230

---

## ⭐ Support

If you found this project helpful, please consider giving this repository a **⭐ Star** on GitHub. It helps others discover the project and motivates further improvements.
