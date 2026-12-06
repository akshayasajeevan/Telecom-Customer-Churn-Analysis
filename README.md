# Telecom Customer Churn Analysis

## 📌 Project Overview

Telecom Customer Churn Analysis is a data analytics project using Python and Power BI to understand customer behavior, identify churn patterns, and generate insights that support customer retention.

The project combines data cleaning, exploratory data analysis (EDA), data visualization, and interactive dashboard development to understand factors associated with customer churn.

## 🎯 Project Objectives

- Analyze telecom customer data and understand customer behavior.
- Identify customer churn patterns.
- Explore factors associated with customer retention.
- Analyze churn based on contract, payment method, internet service, and tenure.
- Generate business insights and recommendations to reduce customer loss.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Jupyter Notebook | Development and analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Power BI | Interactive dashboards and business reporting |
| CSV & Excel | Data storage and handling |

## 📂 Project Structure

```text
Telecom-Customer-Churn-Analysis/
│
├── cleaned_data/
│   ├── telecom_churn_cleaned.csv
│   └── telecom_churn_cleaned.xlsx
│
├── data/
│   ├── Telecom Churn raw csv.csv
│   └── Telecom Churn raw excel.xlsx
│
├── images/
│   ├── Churn Distribution.png
│   ├── Churn Rate by Payment Method.png
│   ├── Churn by Contract Type.png
│   ├── Churn by Internet Service.png
│   ├── Customer Signup Trend.png
│   ├── Monthly Charges Distribution.png
│   ├── Monthly Charges vs Churn.png
│   ├── Numerical Feature Correlation.png 
│   ├── Power BI-Dashboard.png
│   ├── Tenure Distribution.png
│   └── Tenure vs Churn.png
│
├── presentation/
│   ├── Telecom_Customer_Churn_Analysis_Final_PPT.pdf
│   └── Telecom_Customer_Churn_Analysis_Final_PPT.pptx
│
├── README.md
├── Telecom Customer Churn Analysis.ipynb
├── Telecom Customer Churn Analysis.pbix
└── requirements.txt
```

## 📊 Dataset Information

The dataset contains telecom customer information, including:

- Customer details
- Internet and service information
- Contract type and payment methods
- Customer tenure
- Monthly and total charges
- Signup dates
- Customer churn status

Both raw and cleaned datasets are available in CSV and Excel formats.

## 🔄 Project Workflow

**1. Data Loading & Inspection**
- Loaded the dataset using Pandas.
- Examined data shape, columns, data types, and missing values.

**2. Data Cleaning & Preprocessing**
- Handled missing values using median imputation.
- Removed duplicate records.
- Standardized categorical values.
- Cleaned numerical columns containing currency symbols and commas.
- Converted date columns into datetime format.
- Removed unnecessary columns.

**3. Outlier Detection & Handling**
- Applied the IQR method to identify outliers.
- Removed outliers from tenure and monthly charges.

**4. Data Transformation**
- Created tenure groups.
- Extracted signup year and month.
- Prepared data for further analysis.

**5. Exploratory Data Analysis (EDA)**
- Analyzed customer churn distribution.
- Explored customer behavior and service patterns.
- Examined relationships between customer features.

**6. Data Visualization**
- Created charts using Matplotlib and Seaborn to identify important patterns and insights.

## 📈 Key Findings & Insights

- The cleaned dataset contains **19,712 customers**, with a churn rate of **7.97%**.
- The highest number of customer signups occurred in **2023**.
- The highest churn rate by signup year was recorded in **2024 (8.47%)**.
- **August** recorded the highest monthly churn rate (9.41%), while April had the lowest (7.25%).
- The **two-year contract** had the highest churn rate among contract types (8.15%), although differences were small.
- Fiber optic customers had a churn rate of **8.07%**, slightly higher than DSL customers (7.85%).
- Electronic check accounted for **45.1% of all churned customers**.
- The established tenure group recorded the highest churn rate (8.78%).
- Median monthly charges were the same for churned and retained customers (70.18).
- Male and female customers showed nearly identical churn rates, while senior customers and customers with dependents showed slightly higher rates.

*Note: These findings describe patterns in the analyzed dataset and do not establish cause-and-effect relationships.*

## 💡 Business Recommendations

Based on the analysis, the following recommendations may help improve customer retention:

1. **Customer Engagement:** Introduce personalized offers and regular customer engagement activities.
2. **Payment Experience:** Review payment options and simplify payment processes.
3. **Service Quality:** Monitor internet service quality and customer satisfaction.
4. **Customer Retention:** Strengthen customer relationship management and retention strategies.
5. **Pricing Strategy:** Review pricing plans and provide suitable options based on customer needs.
6. **Continuous Monitoring:** Regularly monitor churn patterns to identify changes in customer behavior.
7. **Customer Tenure:** Pay attention to established customers, as this group showed the highest churn rate in the analysis.

## 📊 Python Visualizations

The following charts highlight selected insights from the Python analysis.

**1. Customer Signup Trend**

<img src="images/Customer%20Signup%20Trend.png" width="450">

**2. Churn by Contract Type**

<img src="images/Churn%20by%20Contract%20Type.png" width="450">

**3. Monthly Charges vs Churn**

<img src="images/Monthly%20Charges%20vs%20Churn.png" width="450">

Additional visualizations are available in the `images/` folder.

## 📊 Power BI Dashboard & Business Insights

An interactive Power BI dashboard was developed to present customer churn insights through key performance indicators, interactive filters, and visual reports.

### Dashboard Preview

<img src="images/Power%20BI-Dashboard.png" width="750">

### Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Customers | 19,712 |
| Churn Rate | 7.97% |
| Churned Customers | 1,571 |
| Retained Customers | 18,141 |

### Interactive Filters

- Contract
- Internet Service
- Payment Method

### Dashboard Visualizations

1. Churn by Contract Type
2. Churn by Payment Method
3. Churn by Tenure Group
4. Customer Distribution by Internet Service
5. Monthly Customer Signup Trend
6. Churn Rate by Internet Service

**Power BI Report**

[Download Power BI Dashboard (.pbix)](Telecom%20Customer%20Churn%20Analysis.pbix)

## 📑 Project Presentation

- [View Final Presentation (PDF)](presentation/Telecom_Customer_Churn_Analysis_Final_PPT.pdf)
- [Download PowerPoint (PPTX)](presentation/Telecom_Customer_Churn_Analysis_Final_PPT.pptx)

## ⚙️ Installation & Requirements

**1. Clone the repository**

```bash
git clone https://github.com/akshayasajeevan/Telecom-Customer-Churn-Analysis.git
```

**2. Navigate to the project folder**

```bash
cd Telecom-Customer-Churn-Analysis
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Open the Jupyter Notebook**

```bash
jupyter notebook
```

Open `Telecom Customer Churn Analysis.ipynb` to explore the analysis.

## 📝 Conclusion

This project demonstrates practical skills in data cleaning, exploratory data analysis, data visualization, and dashboard development using Python and Power BI.

The analysis identifies customer churn patterns and explores factors associated with customer retention. The findings and recommendations provide useful insights to support data-driven business decisions.

## 👩‍💻 Author

**Akshaya S**

B.Sc. Computer Science Graduate | Entry-Level Data Analyst

- GitHub: [akshayasajeevan](https://github.com/akshayasajeevan)
