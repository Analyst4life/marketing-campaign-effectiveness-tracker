# Marketing Campaign Effectiveness Tracker (Beginner to Early Intermediate Level)

## Overview
This project is a Python-based data analysis of marketing campaign performance using Google Colab. It examines customer response behavior by comparing customers who responded to a campaign versus those who did not. The goal is to identify patterns in customer segments and generate insights that can improve targeting and campaign effectiveness.

---

## Dataset
Source: Kaggle – Marketing Data  
https://www.kaggle.com/datasets/jackdaoud/marketing-data  

The dataset contains customer demographic and behavioral data such as income, spending habits, recency of purchases, education, marital status, and responses to marketing campaigns.

---

## Tools Used
- Python  
- Pandas  
- Matplotlib  
- Google Colab  

---

## Project Workflow

### 1. Data Loading
The dataset (CSV file) was downloaded from Kaggle and uploaded from a local MacBook Pro desktop into Google Colab. It was then loaded into a Pandas DataFrame for analysis.

### 2. Data Exploration
Initial exploration was performed to understand the structure of the dataset, data types, summary statistics, and overall data quality.

### 3. Data Validation
The dataset was checked for missing values using `.isnull().sum()`. No missing values were found, confirming the dataset was already clean.

---

## Key Analysis

### Customer Segmentation
Customers are divided into two groups:
- Responders (Response = 1)
- Non-Responders (Response = 0)

### KPI Analysis
Key metrics include:
- Total number of customers
- Campaign response rate
- Average customer income
- Total accepted previous campaigns

### Behavioral Comparison
Group-by analysis is used to compare key behaviors between both groups:
- Income
- Total spending (MntTotal)
- Recency of purchases

---

## Visualizations
The project includes simple bar charts to visualize:
- Campaign response distribution
- Average income by response group
- Previous campaign acceptance totals
- Behavioral differences between responders and non-responders

---

## Key Insights
- Responders have higher average income compared to non-responders  
- Responders show higher total spending behavior  
- Non-responders have higher recency, indicating lower engagement  
- Higher income, higher spending, and more recent activity are associated with higher campaign response rates  

---

## Recommendations
- Focus marketing efforts on high-income and high-spending customers  
- Re-engage customers with high recency values  
- Improve campaign personalization for low-response segments  
- Use behavioral insights to refine marketing strategy  

---

## How to Run
1. Download the dataset from Kaggle  
   https://www.kaggle.com/datasets/jackdaoud/marketing-data  

2. Upload the CSV file from your local computer into Google Colab  

3. Load the dataset in Python:
   ```python
   df = pd.read_csv("your_file_name.csv")

## Project Outcome

This project demonstrates foundational Python data analysis skills, including data validation, customer segmentation, aggregation, visualization, and insight generation. The analysis provides actionable understanding of customer response behavior to support improved marketing campaign targeting and decision-making.
   
