# 🛒 E-commerce Customer Behavior Analysis
### Npontu Technologies — Data Science Assignment
**Analyst:** Lawrence Koomson | BSc. Information Technology | University of Cape Coast | 2026
## 👁️ View Full Notebook
📄 [Click here to view the complete analysis](https://github.com/lawrykoomson/npontu-ecommerce-analysis/blob/main/ecommerce_analysis.html)

---

## 📋 Project Overview

This project analyzes synthetic customer activity data from an e-commerce platform to extract actionable business insights. The goal is to help the business improve sales, enhance customer engagement, reduce churn, and personalize the shopping experience using data science techniques.

---

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA) on e-commerce customer data
- Clean and preprocess the dataset for modeling
- Engineer meaningful features from raw customer activity
- Build predictive models to identify churned customers
- Derive actionable business insights and recommendations
- Demonstrate Big Data tool utilization using Elasticsearch architecture

---

## 📁 Project Structure
Npontu_Ecommerce_Analysis/
│
├── ecommerce_analysis.ipynb    # Main Jupyter Notebook (full analysis)
├── eda_visualizations.png      # EDA charts and plots
├── missing_values.png          # Missing values heatmap
├── model_evaluation.png        # Model performance charts
├── business_insights.png       # Business insight visualizations
└── README.md                   # Project documentation

---

## 📊 Dataset

- **Type:** Synthetic dataset generated using Python's Faker library
- **Size:** 1,000 customers × 20 features
- **Features include:**
  - Customer demographics (age, gender, location)
  - Purchase history (n_purchases, total_spent, avg_order_value)
  - Browsing behaviour (pages_visited, time_spent_mins, cart_abandonment_rate)
  - Loyalty metrics (loyalty_points, is_premium_member)
  - Product preferences (fav_category, fav_product)
  - Churn label (inactive 180+ days = churned)

---

## 🔧 Methodology

### 1. Exploratory Data Analysis (EDA)
- Dataset shape, data types, and statistical summary
- Missing values identification and heatmap visualization
- Distribution analysis across key variables

### 2. Data Cleaning
- Median imputation for missing numerical values
- Duplicate record removal
- Data type validation and correction

### 3. Feature Engineering
- **CLV Score** — Customer Lifetime Value composite metric
- **Engagement Score** — Browsing and interaction intensity
- **Spending Segment** — Low / Medium / High / Premium tiers
- **Age Group** — Generational customer segments
- **Tenure Days** — Customer relationship duration
- **Purchase Frequency** — Purchases per month
- **Encoded Variables** — Gender, location, category (Label Encoding)

### 4. Predictive Modeling
| Model | Accuracy | ROC-AUC |
|-------|----------|---------|
| Random Forest Classifier | **100.0%** | **1.0000** |
| Logistic Regression | 97.7% | 0.9989 |

- **Best Model:** Random Forest Classifier
- **Validation:** 5-Fold Cross Validation (100.0% ± 0.0%)
- **Train/Test Split:** 80% / 20% (stratified)

### 5. Big Data Tool — Elasticsearch
- Selected for real-time customer activity indexing
- Supports sub-second aggregations across millions of records
- Horizontal scalability for production e-commerce workloads
- Sample document structure and aggregation queries documented

---

## 💡 Key Business Insights

| # | Insight | Finding |
|---|---------|---------|
| 1 | **Highest Churn Location** | Accra — 57.7% churn rate |
| 2 | **Premium vs Regular Churn** | Regular: 53.2% vs Premium: 50.1% |
| 3 | **High-Value Customers at Risk** | Top 25% spenders churning |
| 4 | **Top Revenue Category** | Fashion — GHS 2,408.37 avg spend |
| 5 | **Key Churn Predictors** | days_since_last_purchase, clv_score, total_spent |

---

## ✅ Business Recommendations

1. **Win-Back Campaigns** — Target high-value churned customers (top 25% spenders inactive 180+ days) with personalised offers
2. **Expand Premium Benefits** — Premium members churn less; incentivise upgrades to reduce overall churn rate
3. **Focus on Fashion & Electronics** — Highest revenue categories deserve priority marketing investment
4. **Early Churn Detection** — Implement Elasticsearch alerts for customers inactive 90+ days before reaching 180-day threshold
5. **Personalised Re-engagement** — Use favourite category data to send targeted product recommendations via email

---

## 🛠️ Technology Stack

| Tool | Purpose |
|------|---------|
| Python 3.13 | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computing |
| Matplotlib & Seaborn | Data visualization |
| Scikit-learn | Machine learning models |
| Faker | Synthetic data generation |
| Elasticsearch | Big data architecture (simulated) |
| VS Code + Jupyter | Development environment |
| GitHub | Version control and submission |

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/lawrykoomson/npontu-ecommerce-analysis.git

# Navigate to project folder
cd npontu-ecommerce-analysis

# Install required libraries
pip install pandas numpy matplotlib seaborn scikit-learn faker

# Open the notebook
jupyter notebook ecommerce_analysis.ipynb

---

## 👤 About the Analyst

**Lawrence Koomson**
- 🎓 BSc. Information Technology — Data Science & Analytics | Data Engineering
- 🏫 University of Cape Coast, Ghana (2026)
- 🔗 [LinkedIn](https://www.linkedin.com/in/lawrence-koomson-689774266)
- 💻 [GitHub](https://github.com/lawrykoomson)
- 📧 koomsonlawrence64@gmail.com

---

## 📄 Submission Details

- **Company:** Npontu Technologies Ltd
- **Role:** Intelligent Systems & Security Officer (Data Science & Analytics)
- **Assignment:** Analyzing Customer Behavior for E-commerce Insights
- **Submission Date:** May 2026
