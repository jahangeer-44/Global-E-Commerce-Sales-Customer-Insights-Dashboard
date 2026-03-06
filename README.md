# Global E-Commerce Sales & Customer Insights Dashboard

## 📊 Project Overview

This is a **comprehensive data validation and analytics project** built using **Tableau**. The project analyzes global e-commerce transaction data to provide actionable insights into sales performance, customer demographics, product categories, and payment patterns across multiple countries and time periods.

The dashboard enables stakeholders to monitor sales trends, identify high-performing categories, and understand customer purchasing behavior through interactive visualizations and data-driven insights.

---

## 📁 Project Structure

```
Global E-Commerce Sales & Customer Insights Dashboard/
├── ecommerce_transactions.csv      # Raw transaction dataset
├── sales-transaction.twbx          # Tableau dashboard (packaged workbook)
└── README.md                         # This file
```

---

## 📈 Dataset Overview

### File: `ecommerce_transactions.csv`

The dataset contains **e-commerce transaction records** with comprehensive customer and sales information.

#### Data Dimensions:
- **Scope**: Global e-commerce transactions across multiple countries
- **Time Period**: 2023 - 2025
- **Records**: Multiple transaction entries with detailed attributes

#### Key Fields:

| Field | Description | Data Type | Example |
|-------|-------------|-----------|---------|
| **Transaction_ID** | Unique identifier for each transaction | Integer | 1, 2, 3, ... |
| **User_Name** | Customer name | Text | Ava Hall, Sophia Hall |
| **Age** | Customer age | Integer | 18-68 years |
| **Country** | Customer location | Text | USA, India, Brazil, Germany, Japan, France, Canada, UK, Australia, Mexico |
| **Product_Category** | Type of product purchased | Text | Clothing, Beauty, Books, Sports, Electronics, Home & Kitchen, Grocery, Toys |
| **Purchase_Amount** | Transaction value | Decimal | $11.33 - $966.50+ |
| **Payment_Method** | Payment type used | Text | Credit Card, Debit Card, UPI, PayPal, Net Banking, Cash on Delivery |
| **Transaction_Date** | Date of transaction | Date | DD-MM-YYYY format |

---

## 📊 Dashboard Overview

### File: `sales-transaction.twbx`

This is a **Tableau packaged workbook** containing interactive visualizations and analytics. The dashboard provides:

#### Key Dashboard Components:

1. **Sales Summary Metrics**
   - Total Revenue: $25,157,989.65
   - Total Orders
   - Average Transaction Value
   - Customer Count: 100+

2. **Geographical Analysis**
   - Sales performance by country (USA, India, Canada, France, Germany, Brazil, UK, Japan, Australia, Mexico)
   - Country-wise revenue contribution visualization

3. **Product Category Performance**
   - Revenue breakdown by product category:
     - Sports: $3,195,335.90
     - Toys: $3,185,652.36
     - Books: $3,181,897.30
     - Clothing: $3,171,225.96
     - Electronics: $3,133,965.04
     - And more...

4. **Payment Method Analysis**
   - Distribution of transactions by payment type
   - Cash on Delivery: $4,276,269.38
   - Credit Card: $4,150,547.15
   - Debit Card: $4,234,776.21
   - And more...

5. **Temporal Trends**
   - Monthly sales patterns
   - Seasonal revenue analysis
   - Year-over-year performance tracking

---

## 🎯 Project Features

### Data Validation Elements:
✅ **Comprehensive Data Cleaning** - Removed duplicates and validated data integrity  
✅ **Multi-dimensional Analysis** - Cross-tabulation by country, category, and payment method  
✅ **Quality Checks** - Verified data consistency across all transaction records  
✅ **Aggregated Summaries** - Summary statistics for deeper insights  

### Interactive Dashboard Features:
✅ **Filters & Drill-Downs** - Explore data by country, product, or time period  
✅ **Real-Time Insights** - Quickly identify trends and anomalies  
✅ **Visual Storytelling** - Easy-to-understand charts and graphs  
✅ **Export Capabilities** - Generate reports for presentations  

---

## 💡 Key Insights & Metrics

### Global Performance:
- **Total Revenue**: $25.16 Million
- **Active Customers**: 100+ unique customers
- **Transaction Range**: Dates spanning 2023-2025
- **Supported Regions**: 10 countries across 3 continents

### Product Performance:
Sports, Toys, and Books are the **top revenue-generating categories**, each exceeding $3.1M in sales.

### Geographic Insights:
USA, Brazil, Canada, France, and Germany show the **strongest sales performance** with each contributing over $2.4M in revenue.

### Payment Preferences:
Cash on Delivery and Credit Card are the **most popular payment methods**, indicating diverse customer payment preferences across regions.

---

## 🚀 How to Use

### Opening the Dashboard:

1. **Install Tableau** (if not already installed)
   - Download Tableau Reader (free) or Tableau Desktop from [tableau.com](https://www.tableau.com)

2. **Open the Dashboard**
   - Locate the file `sales-transaction.twbx`
   - Double-click to open in Tableau Reader or Tableau Desktop

3. **Interact with the Visualizations**
   - Use filters to explore specific countries, categories, or time periods
   - Hover over charts for detailed information
   - Click on charts to drill down into specific data points


## 🔍 Data Quality Assurance

This project includes:
- ✅ **Validation of categorical fields** (Countries, Product Categories, Payment Methods)
- ✅ **Verification of numerical values** (Age ranges, Purchase Amounts)
- ✅ **Date consistency checks** across all transactions
- ✅ **Duplicate detection and removal**
- ✅ **Summary statistics validation** matching aggregated totals

---

## 📅 Project Information

- **Project Type**: Data Validation & Analytics Dashboard
- **Platform**: Tableau
- **Data Period**: 2023 - 2025
- **Last Updated**: March 2026

---
