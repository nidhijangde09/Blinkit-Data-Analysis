# 🛒 Blinkit Data Analysis & Power BI Dashboard

![Blinkit Header](overview.png)

An end-to-end data analytics and visualization project focused on **Blinkit** (India's leading quick-commerce delivery platform). This project processes and analyzes multi-dimensional quick-commerce datasets—covering orders, product inventory, customer feedback, marketing campaigns, and delivery logistics—visualized through an interactive multi-page **Power BI Report**.

---

## 📌 Project Overview

Quick commerce relies on hyper-fast delivery, optimized inventory management, efficient marketing spend, and high customer satisfaction. 

This project aims to deliver actionable business intelligence across critical operational pillars of Blinkit:
- **Sales & Revenue Tracking:** Order values, payment methods, transaction distributions, and order completion metrics.
- **Inventory & Supply Chain:** Stock level monitoring, shelf life tracking, reorder points, and category-wise margin optimization.
- **Delivery Performance:** SLA compliance, delivery partner efficiency, distance vs time analysis, and root causes for delivery delays.
- **Marketing Performance:** Channel efficiency, campaign ROI/ROAS, impressions, click-through rates, and conversion analysis.
- **Customer Insights & Feedback:** Sentiment analysis, rating distributions, segment behavior, and feedback categorizations.

---

## 📊 Dashboard Preview & Pages

The Power BI report ([`Blinkit Report.pbix`](Blinkit%20Report.pbix)) includes the following interactive views:

### 1. Home / Executive Overview
Provides a high-level summary of major KPIs across sales, delivery, inventory, and customer metrics.
![Home Overview](Home.png)

### 2. Sales Overview
Deep-dive into order volumes, order totals by payment channel (Card, Cash, UPI, Wallet), and daily/monthly temporal trends.
![Sales Overview](Sales%20Overview.png)

### 3. Customer Analytics
Demographic and behavioral breakdown of customer segments, total orders per customer, average order value (AOV), and geographic area distributions.
![Customer Analytics](Customer.png)

### 4. Inventory Management
Analysis of stock metrics, product shelf-life (days), min/max stock thresholds, MRP vs Price analysis, and category margin percentages.
![Inventory Analytics](Inventory.png)

### 5. Marketing Performance
Evaluates ad spend, revenue generated, ROAS (Return on Ad Spend), conversion rates, and channel efficacy across Push Notifications, Social Media, Search, etc.
![Marketing Performance](Marketing.png)

### 6. Feedback & Sentiment Analysis
Customer ratings, sentiment breakdown (Positive, Neutral, Negative), and feedback categorizations (App Experience, Delivery Speed, Product Quality).
![Customer Feedback](Feedback.png)

---

## 📂 Project Structure & Datasets

```
Blinkit-Data-Analysis/
├── Blinkit Report.pbix                 # Power BI Master File
├── Blinkit_Orders.csv                  # Transactional order records & payment modes
├── Blinkit_Products.csv                # Product catalog, MRP, sale price & margin %
├── Blinkit_customers.csv               # Customer profiles, segment & order statistics
├── Blinkit_customer_feedback.csv       # Ratings, sentiment & categorized feedback text
├── Blinkit_delivery_performance.csv    # Delivery times, distance (km), delay reasons
├── Blinkit_inventory.csv               # Current stock levels, warehouse inventory stats
├── Blinkit_inventory_New.csv           # Updated inventory records
├── Blinkit_marketing_performance.csv   # Ad campaigns, impressions, clicks, spend & ROAS
├── Category_Icons.csv                  # Category metadata and visual mapping
├── *.png                               # Dashboard visual exports
└── README.md                           # Documentation
```

### Key Data Schemas:

| Dataset | Description / Key Columns |
| :--- | :--- |
| **Orders** | `order_id`, `customer_id`, `delivery_partner_id`, `order_total`, `payment_method`, `delivery_status`, `store_id`, `Year/Quarter/Month/Day` |
| **Products** | `product_id`, `product_name`, `brand`, `category`, `mrp`, `price`, `margin_percentage`, `shelf_life_days`, `min/max_stock_level` |
| **Customers** | `customer_id`, `customer_name`, `customer_segment`, `address`, `area`, `pincode`, `avg_order_value`, `total_orders` |
| **Feedback** | `feedback_id`, `customer_id`, `order_id`, `rating`, `sentiment`, `feedback_category`, `feedback_text` |
| **Delivery** | `delivery_partner_id`, `order_id`, `delivery_time_minutes`, `distance_km`, `delivery_status`, `reasons_if_delayed` |
| **Marketing** | `campaign_id`, `campaign_name`, `channel`, `impressions`, `clicks`, `conversions`, `spend`, `revenue_generated`, `roas`, `target_audience` |

---

## 📈 Key Insights & Business Value

1. **Payment Preference:** Digital transactions (UPI, Cards, Wallets) constitute a major chunk of order totals, allowing targeted payment gateway promotions.
2. **Delivery Delay Analysis:** Tracking on-time vs delayed orders provides clear visibility into specific bottlenecks and delivery partner metrics.
3. **Marketing ROI:** High-ROAS channels (such as targeted App Push Notifications) yield superior revenue per ad spend compared to broader awareness campaigns.
4. **Inventory Health:** Alert mechanisms for items approaching minimum stock thresholds prevent stock-outs on fast-moving consumer goods (FMCG).
5. **Customer Experience:** Sentiment tracking highlights areas of concern (e.g. app experience vs product freshness), giving product teams immediate feedback loops.

---

## 🛠️ Tools & Technologies Used

- **Data Visualization & Dashboarding:** Power BI Desktop
- **Data Modeling & DAX:** Custom calculated measures, columns, and date dimension tables
- **Data Source / ETL:** CSV files, Power Query transformations
- **Repository:** GitHub ([mahimayadav04/Blinkit-Data-Analysis](https://github.com/mahimayadav04/Blinkit-Data-Analysis))

---

## 🚀 How to Open & Explore

1. Clone or download this repository:
   ```bash
   git clone https://github.com/mahimayadav04/Blinkit-Data-Analysis.git
   ```
2. Open **Power BI Desktop**.
3. Open the file [`Blinkit Report.pbix`](Blinkit%20Report.pbix).
4. If prompted to refresh data paths, point the data sources to the local CSV directory.

---

## 📄 License & Attribution

- **Repository:** [https://github.com/mahimayadav04/Blinkit-Data-Analysis](https://github.com/nidhijangde09/Blinkit-Data-Analysis)
- Dataset created/processed for Quick-Commerce Data Analysis educational & portfolio purposes.
