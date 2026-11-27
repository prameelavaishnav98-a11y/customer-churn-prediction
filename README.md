# Customer Churn Prediction & Retention Intelligence

## Project Overview

Customer Churn Prediction & Retention Intelligence is a Machine Learning-based project designed to predict customers who are likely to leave a company.

The project uses customer data to identify churn patterns, predict churn probabilities, classify customers into different risk categories, and recommend suitable retention strategies.

An interactive Power BI dashboard is also developed to visualize customer churn insights and support data-driven business decisions.

## Project Objectives

- Analyze customer behavior and churn patterns.
- Predict customer churn using Machine Learning algorithms.
- Identify high-risk, medium-risk, and low-risk customers.
- Recommend customer retention strategies.
- Visualize insights through an interactive Power BI dashboard.
## Technologies Used

### Programming Language
- Python

### Libraries
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

### Tools
- Jupyter Notebook
- Visual Studio Code
- Power BI
- Git & GitHub

## Machine Learning Models

The following machine learning algorithms were implemented and evaluated:

1. Logistic Regression
2. Random Forest Classifier
3. Decision Tree Classifier
4. Neural Network (MLP Classifier)

## Model Performance

| Model | ROC-AUC Score | PR-AUC Score |
|---|---:|---:|
| Logistic Regression | 0.8412 | 0.6306 |
| Random Forest | 0.8386 | 0.6465 |
| Decision Tree | 0.8254 | 0.6030 |
| Neural Network | 0.8411 | 0.6196 |

Random Forest was used for customer risk scoring and retention recommendations.
## Customer Risk Classification

Customers are categorized into three risk levels based on their predicted churn probability.

| Risk Category | Number of Customers | Recommended Action |
|---|---:|---|
| High Risk | 2,179 | Priority retention call |
| Medium Risk | 1,378 | Offer loyalty benefits |
| Low Risk | 3,486 | Regular engagement |

**Total Customers Analyzed:** 7,043

## Power BI Dashboard

The project includes a three-page interactive Power BI dashboard.

### Page 1 – Executive Overview
- Total customer count
- High, medium, and low-risk customer KPIs
- Customer risk distribution
- Interactive slicers

### Page 2 – Customer Risk Analysis
- Customer risk by contract
- Customer risk by tenure
- Customer risk by payment method
- Customer risk by monthly charges

### Page 3 – Customer Retention Strategy
- Retention action distribution
- Risk-based retention strategy
- High-risk customer details

## Project Outcome

This project demonstrates how Machine Learning can help businesses identify customers at risk of churn and develop targeted retention strategies using data-driven insights.
## Dashboard Preview

### 1. Executive Overview
![Executive Overview](visualizations/executive_overview.png)

### 2. Customer Risk Analysis
![Customer Risk Analysis](visualizations/customer_risk_analysis.png)

### 3. Customer Retention Strategy
![Customer Retention Strategy](visualizations/customer_retention_strategy.png)
## Project Structure

```text
customer-churn-prediction/
│
├── dataset/
│   └── raw/
│       └── Telco-Customer-Churn.csv
│
├── models/
│   └── random_forest_churn_model.pkl
│
├── notebooks/
│   └── Customer_Churn_Analysis.ipynb
│
├── outputs/
│   └── customer_churn_risk_scores.csv
│
├── powerbi/
│   └── Customer_Churn_Dashboard.pbix
│
├── .gitignore
└── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/prameelavaishnav98-a11y/customer-churn-prediction.git
```

2. Open the project folder in Visual Studio Code.

3. Install the required Python libraries used in the notebook:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

4. Open the Jupyter Notebook:

```text
notebooks/Customer_Churn_Analysis.ipynb
```

5. Run the notebook cells to explore the data and perform customer churn analysis.

6. Open the Power BI dashboard:

```text
powerbi/Customer_Churn_Dashboard.pbix
```

## Conclusion

The Customer Churn Prediction & Retention Intelligence project combines Machine Learning and Power BI to transform customer data into meaningful business insights.

It helps identify customers who are likely to churn and provides actionable retention recommendations.

---

## Author

**Pramela Vaishnav**

B.Tech – Information Technology

GitHub: [prameelavaishnav98-a11y](https://github.com/prameelavaishnav98-a11y)

---

⭐ If you find this project useful, feel free to explore the repository!