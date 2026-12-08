# 📊 SaaS Customer Retention & Revenue Risk Intelligence System

🚀 **Live Demo:** [Try SaaS Customer Retention](https://saas-customer-retention-project.streamlit.app/)

💻 **GitHub Repository:** [View Source Code](https://github.com/coder-priyanka01/SaaS-Customer-Retention-Project)

An end-to-end machine learning and business analytics platform designed to predict customer churn, identify potential revenue risks, and support proactive customer retention strategies.

The project combines XGBoost-based churn prediction, SQL data processing, revenue risk analysis, and interactive dashboards to transform SaaS customer data into actionable business insights.

## 🚀 Key Features

- **Customer Churn Prediction:** Predict customer churn probability using a trained XGBoost Classifier.
- **Revenue at Risk Analysis:** Estimate potential revenue loss based on customer churn probability.
- **Customer Risk Segmentation:** Categorize customers into Low, Medium, and High risk groups.
- **SQL Data Processing:** Clean, standardize, and structure SaaS transactional data using MySQL.
- **Power BI Dashboard:** Explore churn patterns, revenue risks, industry-wise analysis, and monthly trends.
- **Interactive Web Application:** Generate churn predictions and explore revenue risk through Streamlit.
- **Business Intelligence:** Connect machine learning predictions with financial metrics to support retention decisions.

## 🏗️ System Architecture

The project is organized into four major layers:

1. **Data Layer:** Loads SaaS transactional data from CSV and performs data cleaning and standardization using MySQL.
2. **Machine Learning Layer:** Uses an XGBoost Classifier to generate customer churn probabilities.
3. **Revenue Intelligence Layer:** Converts churn probabilities into revenue-at-risk estimates and customer risk categories.
4. **Analytics Layer:** Uses SQL and Power BI to analyse and visualize business performance.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** XGBoost, Scikit-learn
- **Database:** MySQL
- **Query Language:** SQL
- **Model Persistence:** Joblib
- **Dashboard:** Microsoft Power BI
- **Web Framework:** Streamlit

## 🤖 Machine Learning Model

| Component | Technique |
|---|---|
| Customer Churn Prediction | XGBoost Classifier |
| Prediction Probability | `predict_proba()` |
| Model Deployment | Joblib |
| Feature Management | Preserved feature order using `model_features.pkl` |

The trained model generates churn probabilities rather than only binary predictions. These probabilities are further used by the revenue intelligence layer.

## 💰 Revenue Risk Intelligence

The system translates machine learning predictions into a business-focused financial metric.

**Revenue at Risk = Sales × Churn Probability**

**Example:**

- Sales: $10,000
- Churn Probability: 70%
- Revenue at Risk: $7,000

Customers are also categorized into three actionable risk levels:

| Risk Category | Churn Probability |
|---|---|
| Low Risk | Below 35% |
| Medium Risk | 35%–65% |
| High Risk | Above 65% |

## 📊 Power BI Dashboard

The interactive Power BI dashboard provides insights into:

- Overall Customer Churn Rate
- Revenue at Risk Summary
- High, Medium, and Low Risk Segmentation
- Industry-wise Churn Analysis
- Monthly Churn Trends
- Revenue vs. Churn Probability

## 🌐 Streamlit Application

The Streamlit application provides an interactive interface for:

- Generating customer churn predictions.
- Viewing churn probabilities.
- Identifying customer risk categories.
- Calculating potential revenue at risk.
- Exploring machine learning-based retention insights.

**Live Application:** [Open SaaS Customer Retention App](https://saas-customer-retention-project.streamlit.app/)

## 📂 Project Structure

```text
SaaS-Customer-Retention-Project/
│
├── Churn_app/
│
├── PowerBi Dashboard for saas model/
│
├── Sql for SaaS model/
│
├── SaaS-Sales.csv
│
├── SaaS_Customer_Retention_&_Revenue_Risk_Intelligence_System.ipynb
│
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/coder-priyanka01/SaaS-Customer-Retention-Project.git
```

### 2. Open the project folder

```bash
cd SaaS-Customer-Retention-Project
```

### 3. Install dependencies

Install the required Python libraries based on the application setup.

### 4. Run the application

Navigate to the `Churn_app` folder and run its Streamlit application:

```bash
streamlit run app.py
```

## 📈 How It Works

1. The system loads SaaS transactional data for analysis.
2. Data is cleaned and standardized using SQL and MySQL.
3. The trained XGBoost model generates customer churn probabilities.
4. Churn probabilities are converted into revenue-at-risk estimates.
5. Customers are classified into different risk categories.
6. Power BI and Streamlit present the results through interactive analytics and predictions.

## 🎯 Project Objective

The objective of this project is to demonstrate how machine learning, SQL, and business intelligence can work together to identify customer churn risks, understand potential revenue loss, and support proactive customer retention strategies.

## 👩‍💻 Author

**Priyanka Kumari**

Aspiring Data Analyst | Python Developer | Machine Learning Enthusiast

- **GitHub:** [@coder-priyanka01](https://github.com/coder-priyanka01)
- **Project Repository:** [SaaS Customer Retention Project](https://github.com/coder-priyanka01/SaaS-Customer-Retention-Project)

---

⭐ If you find this project interesting, feel free to star the repository.

*Built with Python, Machine Learning, SQL, and Business Intelligence.*
