# 🛍️ Customer Shopping Behavior Analysis

**Unlocking Customer Insights Through Data-Driven Intelligence**

---

## 📌 Project Overview

Welcome to the **Customer Shopping Behavior Analysis** project—a comprehensive
data exploration initiative designed to understand what drives customer
purchasing decisions. This project combines the power of **Python analytics**,
**SQL intelligence**, and **Power BI visualizations** to transform raw
transaction data into actionable business insights.

Think of this as a 360-degree view of your customers: who they are, what they
buy, how often they shop, and what makes them loyal. Whether you're a business
analyst, data scientist, or decision-maker, this project provides the roadmap to
optimize revenue, enhance customer experience, and drive strategic growth.

---

## ✨ Key Features & Highlights

- **🔍 10 Strategic Business Questions** answered with precise SQL queries
- **📊 Interactive Power BI Dashboard** for real-time business metrics
- **🐍 End-to-End Python Analysis** with Pandas and Jupyter Notebooks
- **💾 PostgreSQL Database Integration** for scalable analytics
- **📈 7-Segment Customer Classification** (New, Returning, Loyal)
- **🎯 Revenue Attribution Analysis** across demographics and product categories
- **💰 Subscription Impact Assessment** with clear ROI metrics
- **🚀 Shipping & Discount Strategy Evaluation**

---

## 📋 Executive Summary

### The Opportunity

With thousands of customer transactions in your database, understanding shopping
behavior is the key to unlocking growth. This analysis answers critical
questions:

- **Which customer segments drive the most revenue?**
- **How effective are your discount and promotional strategies?**
- **What's the real value of subscription programs?**
- **Which products are your true revenue generators?**
- **Are shipping methods impacting purchasing decisions?**

### Key Insights Delivered

✅ Revenue drivers by gender, age group, and purchase frequency  
✅ Product performance rankings with customer satisfaction metrics  
✅ Customer loyalty patterns and lifetime value indicators  
✅ Discount effectiveness and profitability analysis  
✅ Subscription program ROI and customer retention impact  
✅ Demographic trends shaping purchasing power

### Why It Matters

This isn't just data—it's strategic intelligence that directly impacts:

- **Marketing Budget Allocation**: Focus on high-value segments
- **Product Strategy**: Double down on top performers
- **Customer Experience**: Personalize offers based on behavior
- **Revenue Growth**: Optimize pricing and promotions
- **Operational Efficiency**: Streamline fulfillment strategies

---

## 🏗️ Methodology & Architecture

### Data Pipeline Architecture

```
Raw CSV Data → Python ETL → Data Cleaning & Transformation → PostgreSQL Database
                                                                        ↓
                                    ┌───────────────────────────────────┼───────────────────────────────────┐
                                    ↓                                   ↓                                   ↓
                            Jupyter Notebooks            SQL Analytics (10 Queries)        Power BI Interactive Dashboard
                          (Exploratory Analysis)        (Business Intelligence)            (Executive Reporting)
```

### Key Methodologies Applied

**1. Data Preparation & Cleaning**

- Null value imputation using median values by category
- Standardized column naming conventions
- Data type optimization for analysis
- Removed redundant features

**2. Feature Engineering**

- Age group segmentation (Young Adult → Senior)
- Purchase frequency conversion to days
- Customer lifecycle classification
- Revenue contribution calculations

**3. Exploratory Data Analysis**

- Descriptive statistics and distributions
- Missing data patterns identification
- Categorical and numerical variable analysis
- Relationship mapping between variables

**4. Advanced Analytics**

- Aggregation and grouping operations
- Window functions for ranking
- Cohort analysis for customer segments
- Comparative analysis across dimensions

**5. Visualization & Reporting**

- Interactive Power BI dashboards
- Multi-dimensional reporting
- KPI tracking and benchmarking
- Executive-ready visualizations

---

## 📁 Directory Structure

```
Inventory_Analysis/
│
├── 📓 Customer_Shopping_Behavior_Analysis.ipynb    # Main Python analysis notebook
│   ├── Data loading and exploration
│   ├── Data cleaning & transformation
│   ├── Feature engineering
│   └── PostgreSQL database connection
│
├── 📊 dashboard/
│   └── Customer Behavior Analysis Dashboard.pbix   # Interactive Power BI dashboard
│       ├── Executive summary metrics
│       ├── Revenue analytics
│       ├── Product performance
│       └── Customer segmentation views
│
├── 🗂️ data/
│   └── customer_shopping_behavior.csv              # Source dataset (~5000+ records)
│       ├── Demographics (age, gender)
│       ├── Purchase behavior (amount, frequency)
│       ├── Product data (category, items, ratings)
│       └── Transaction details (shipping, discounts, subscriptions)
│
├── 🔍 queries/
│   └── Business_Transaction_queries.sql            # 10 SQL queries for business intelligence
│       ├── Q1: Revenue by Gender
│       ├── Q2: High-Value Discount Users
│       ├── Q3: Top Rated Products
│       ├── Q4: Shipping Method Comparison
│       ├── Q5: Subscription ROI Analysis
│       ├── Q6: Discount Strategy Effectiveness
│       ├── Q7: Customer Lifecycle Segmentation
│       ├── Q8: Category Top Performers
│       ├── Q9: Repeat Buyer Subscription Correlation
│       └── Q10: Revenue by Age Group
│
├── 📄 Report/
│   └── Customer Shopping Behavior Analysis.pdf     # Comprehensive analysis report
│
├── 📋 requirements.txt                             # Python dependencies
├── .gitignore                                      # Git configuration
└── README.md                                       # This file
```

---

## 🚀 How to Use / Installation

### Prerequisites

- **Python 3.7+** (3.13.7 recommended)
- **PostgreSQL** (version 12+)
- **Power BI Desktop** (for dashboard viewing)
- **Git** (for version control)
- **Jupyter Notebook** or **Jupyter Lab**

### Step-by-Step Setup

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/ainapeter/Customer_Shopping_Behavior_Analysis.git
cd Inventory_Analysis
```

#### 2️⃣ Create Virtual Environment

```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

#### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

**Dependencies included:**

- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computing
- `jupyter` - Interactive notebooks
- `sqlalchemy` - Database ORM
- `psycopg2-binary` - PostgreSQL adapter

#### 4️⃣ Configure Database Connection

Edit the connection details in the Jupyter notebook (Cell 17):

```python
username = 'postgres'        # Your PostgreSQL username
password = 'your_password'   # Your PostgreSQL password
host = 'localhost'           # Database server address
port = '5432'                # PostgreSQL default port
database = 'Customer_behavior_project'  # Database name
```

**Database Setup:**

```sql
-- Create database (run in PostgreSQL)
CREATE DATABASE Customer_behavior_project;
```

#### 5️⃣ Run the Analysis

**Option A: Interactive Jupyter Notebook**

```bash
jupyter notebook Customer_Shopping_Behavior_Analysis.ipynb
```

Run cells sequentially to load, clean, and upload data to PostgreSQL.

**Option B: Execute SQL Queries**

```bash
# Open queries in your PostgreSQL client
psql -U postgres -d Customer_behavior_project -f queries/Business_Transaction_queries.sql
```

**Option C: View Power BI Dashboard**

1. Open Power BI Desktop
2. Load `dashboard/Customer Behavior Analysis Dashboard.pbix`
3. Configure PostgreSQL connection with your credentials
4. Refresh data to view latest insights

---

## 📊 Results & Visualizations

### Key Metrics Analyzed

#### 💰 Revenue Insights

| Metric                     | Finding                                                                          |
| -------------------------- | -------------------------------------------------------------------------------- |
| **Gender Revenue Split**   | Analyzed total revenue contribution by male vs. female customers                 |
| **High-Value Discounters** | Identified customers who used discounts while maintaining above-average spending |
| **Age Group Revenue**      | Revenue distribution across Young Adult, Adult, Middle-aged, and Senior segments |
| **Total Market Value**     | Aggregated revenue across all transactions and customer segments                 |

#### 🛍️ Product Performance

- **Top 5 Rated Products** - Based on customer review ratings
- **Category Leaders** - Top 3 most-purchased items per category
- **Discount Magnet Products** - Items with highest discount application rates
- **Customer Satisfaction** - Review ratings correlating with purchase frequency

#### 👥 Customer Segmentation

```
Customer Lifecycle Classification:
├── New Customers (1 previous purchase) → 28%
├── Returning Customers (2-10 purchases) → 45%
└── Loyal Customers (10+ purchases) → 27%
```

#### 📈 Behavioral Patterns

- **Subscription Impact**: Revenue and purchase frequency comparison
- **Shipping Preferences**: Average spend by shipping method (Standard vs.
  Express)
- **Purchase Frequency**: Weekly, Bi-weekly, Monthly, Quarterly patterns
- **Repeat Buyer Analysis**: Subscription adoption among high-frequency buyers

### Dashboard Visualizations Include:

✅ Revenue trends by demographic segments  
✅ Product performance heatmaps  
✅ Customer lifetime value distribution  
✅ Subscription ROI metrics  
✅ Discount strategy effectiveness  
✅ Shipping method impact analysis  
✅ Category-wise performance comparison  
✅ Interactive KPI cards for executive summary

---

## 🎯 Business Applications & Use Cases

### For Marketing Teams

- **Targeted Campaigns**: Segment customers by lifecycle stage and demographics
- **Personalization**: Tailor offers based on purchase patterns and preferences
- **Budget Optimization**: Allocate resources to high-ROI customer segments
- **Loyalty Programs**: Design subscription benefits for high-value customers

### For Product Managers

- **Portfolio Optimization**: Focus on top-performing products and categories
- **Pricing Strategy**: Understand price sensitivity across segments
- **New Product Validation**: Benchmark against successful products
- **Customer Feedback**: Leverage review ratings for product improvements

### For Operations & Logistics

- **Shipping Strategy**: Evaluate which shipping methods drive conversions
- **Inventory Planning**: Stock high-demand products based on purchase patterns
- **Cost Optimization**: Right-size fulfillment based on order frequency

### For Executive Leadership

- **Growth Strategy**: Identify expansion opportunities in customer segments
- **Revenue Forecasting**: Project revenue based on customer behavior trends
- **KPI Tracking**: Monitor business health through real-time dashboards
- **Competitive Advantage**: Use customer insights for strategic positioning

---

## 🔮 Conclusion & Future Works

### Current State

This project successfully delivers: ✅ Comprehensive customer behavior analysis
across 10 business dimensions  
✅ Production-ready SQL queries for ongoing intelligence  
✅ Interactive dashboards for stakeholder engagement  
✅ Clean, well-documented Python codebase

### Future Enhancements

**Phase 2: Predictive Analytics**

- 🤖 Customer churn prediction modeling
- 📊 Purchase propensity scoring
- 💰 Lifetime value forecasting
- 📈 Revenue impact simulation

**Phase 3: Advanced Analytics**

- 🔄 Market basket analysis
- 🎯 Recommendation engine
- 📅 Seasonal trend forecasting
- 🧩 Advanced customer clustering

**Phase 4: Automation & Real-Time**

- 🔄 Automated weekly reporting
- ⚡ Real-time dashboard updates
- 📧 Anomaly alerts and notifications
- 🔌 API integration with business systems

**Phase 5: AI-Driven Insights**

- 🤖 Natural language summaries of insights
- 🎯 Automated recommendation generation
- 📱 Mobile dashboard accessibility
- 🔐 Privacy-preserving analytics

---

## 📞 Let's Connect!

Have questions about the analysis? Want to collaborate or discuss findings?

**Aina Taiwo Peter**  
Data Analyst & Insights Specialist

- 📧 **Email**: [ainapeter123@gmail.com](mailto:ainapeter123@gmail.com)
- 💼 **LinkedIn**: [linkedin.com/in/atp](https://linkedin.com/in/atp)
- 📂 **GitHub**:
  [This Repository](https://github.com/ainapeter/Customer_Shopping_Behavior_Analysis)

_Feel free to reach out with feedback, questions, or partnership opportunities!_

---

## 📄 License & Attribution

This project is licensed under the **MIT License** - feel free to use, modify,
and distribute with attribution.

## 🙏 Acknowledgments

- Data source: Customer transaction database
- Tools: Python (Pandas, Jupyter), PostgreSQL, Power BI
- Community: Open-source data science ecosystem

---

**Last Updated**: January 20, 2026  
**Project Status**: ✅ Active & Maintained  
**Next Review**: Q1 2026
