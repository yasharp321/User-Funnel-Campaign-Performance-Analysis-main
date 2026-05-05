# 📊 E-Commerce Analytics Dashboard

> **End-to-end product analytics project** analyzing user behavior, marketing ROI, and customer retention for an e-commerce platform using SQL, Python, and Power BI.


## 🎯 Project Overview

This project demonstrates **professional product analytics capabilities** by analyzing:
- **Conversion Funnel** - Where users drop off in the purchase journey
- **Marketing ROI** - Which campaigns deliver real returns
- **Customer Retention** - Do users come back after first purchase?

### Key Metrics
- 📊 **10,000 users** across 5 countries
- 🎯 **38,280 events** tracked (visits, cart additions, purchases)
- 💰 **$670K revenue** from 8 marketing campaigns
- 📈 **40% conversion rate** from visit to purchase

---

## 🎯 Project Overview

This project demonstrates end-to-end product analytics capabilities using **event-based user data** to answer critical business questions:

- **Where are users dropping in the funnel?**
- **Which marketing campaigns deliver real ROI?**
- **Do users come back or churn after first purchase?**

### Business Context

We analyze a fictional shopping app/website where:
1. Users arrive from various marketing channels (Google Ads, Facebook, Instagram, Email, Organic)
2. Users browse products (visit)
3. Users add items to cart
4. Users complete purchases

---

## 📁 Project Structure

```
product-analytics-project/
├── README.md                          # This file
├── data/                              # Generated datasets (CSV)
│   ├── users.csv                      # User demographics & acquisition
│   ├── events.csv                     # User actions (visits, carts, purchases)
│   └── campaigns.csv                  # Marketing campaign details
├── scripts/                           # Data generation
│   └── generate_data.py               # Python script to create realistic data
├── sql/                               # Analysis queries
│   ├── 01_funnel_analysis.sql         # Conversion funnel metrics
│   ├── 02_campaign_performance.sql    # Campaign ROI & efficiency
│   ├── 03_retention_churn.sql         # Cohort retention & churn
│   └── 04_combined_metrics.sql        # Aggregated views for Power BI
├── powerbi/                           # Visualization
│   └── product_analytics_dashboard.pbix  # Interactive dashboard
└── insights/                      # Final analysis

```

---

## 📊 Datasets

### 1. **users.csv** (10,000 rows)
User demographic and acquisition information.

| Column | Description | Example |
|--------|-------------|---------|
| `user_id` | Unique user identifier | 1, 2, 3... |
| `signup_date` | Date user signed up | 2025-07-15 |
| `device` | Device type | mobile, desktop, tablet |
| `country` | User country | USA, UK, Canada, India, Australia |
| `acquisition_source` | Campaign ID that acquired user | 1-8 |

### 2. **events.csv** (~100,000 rows)
Event-level user actions tracking the customer journey.

| Column | Description | Example |
|--------|-------------|---------|
| `event_id` | Unique event identifier | 1, 2, 3... |
| `user_id` | User who performed action | 1, 2, 3... |
| `event_date` | Timestamp of event | 2025-07-15 14:23:00 |
| `event_name` | Type of action | visit, add_to_cart, purchase |
| `product_id` | Product involved (if applicable) | Electronics_42 |
| `campaign_id` | Associated campaign | 1-8 |
| `revenue` | Revenue generated (purchases only) | 149.99 |

### 3. **campaigns.csv** (8 rows)
Marketing campaign information.

| Column | Description | Example |
|--------|-------------|---------|
| `campaign_id` | Unique campaign identifier | 1, 2, 3... |
| `campaign_name` | Campaign name | Google Search - Brand |
| `channel` | Marketing channel | Google Ads, Facebook, Email |
| `cost` | Monthly campaign cost (USD) | 15000 |

---



## 🛠️ Technologies Used

| Component | Technology |
|-----------|-----------|
| Data Generation | Python (pandas, numpy, faker) |
| Data Storage | CSV / SQL Database |
| Analysis | SQL (T-SQL compatible) |
| Visualization | Power BI Desktop |
| Documentation | Markdown |

---

## 🚀 Future Enhancements (Not Yet Implemented)

1. **Extend Analysis**
   - Add product category analysis
   - Implement RFM segmentation
   - Build predictive churn model

2. **Automation**
   - Schedule data refresh
   - Automate report distribution
   - Set up alerts for KPI thresholds

3. **Advanced Features**
   - A/B test analysis framework
   - Customer journey mapping
   - Attribution modeling

---


---



