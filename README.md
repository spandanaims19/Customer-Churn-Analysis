### **Project Title: Telco Customer Churn Analysis**

#### **Project Overview**
This project presents a comprehensive Exploratory Data Analysis (EDA) on a Telco customer dataset to identify the key drivers of customer churn. The primary objective was to move beyond raw data to uncover actionable insights that can inform business strategy for customer retention. The analysis involved a structured workflow, beginning with data loading and preparation, followed by an in-depth univariate and bivariate analysis of various customer attributes.

#### **Methodology & Technical Execution**

1.  **Data Loading & Preparation:** The initial phase involved loading the dataset using the `pandas` library. A preliminary data quality assessment was performed to understand the structure, data types, and completeness of the dataset. For clarity in visualization, categorical features like 'SeniorCitizen' were mapped from numerical values (0/1) to more descriptive string labels ('No'/'Yes').

2.  **Exploratory Data Analysis (EDA):** A systematic EDA was conducted to investigate the relationship between customer churn and several key factors:
    * **Demographics:** Analysis of `SeniorCitizen` status revealed its impact on customer churn.
    * **Contractual Obligations:** The `Contract` length (Month-to-month, One year, Two year) was analyzed, identifying it as a critical variable in predicting churn.
    * **Payment Behavior:** The `PaymentMethod` was scrutinized to understand how different payment types correlate with customer attrition.
    * **Service Subscriptions:** A granular analysis was performed across a suite of nine service-related columns, including `InternetService`, `OnlineSecurity`, `TechSupport`, and others, to pinpoint which services (or lack thereof) contribute most to churn.

3.  **Data Visualization:** The analysis heavily leveraged the `seaborn` and `matplotlib` libraries to create a variety of insightful visualizations to communicate findings effectively:
    * **Count Plots:** These were used extensively for initial univariate analysis, providing a clear view of the distribution of churned vs. retained customers for a single categorical variable (e.g., Payment Method).
    * **Stacked Bar Charts & 100% Stacked Bar Charts:** To better understand the proportional impact of a variable, stacked bar charts were implemented. This technique was particularly effective in visualizing the percentage of churn within each category (e.g., showing the churn rate for Senior Citizens vs. Non-Seniors), providing a more nuanced view than raw counts alone.
    * **Subplots (Faceted Plots):** To efficiently compare churn across multiple service features simultaneously, a 3x3 grid of count plots was generated. This faceting approach allowed for a quick, side-by-side comparison, making it easy to spot trends and patterns across different customer services.

#### **Key Findings & Conclusions**

The analysis successfully distilled several critical insights from the data:

* **Contract Type is Paramount:** Customers on `Month-to-month` contracts exhibit a significantly higher propensity to churn compared to those on one or two-year contracts, highlighting the importance of long-term commitments for retention.
* **Payment Method Matters:** Customers using `Electronic check` as their payment method churn at a much higher rate than those using automated payment methods, suggesting friction in this payment process.
* **Service Ecosystem Drives Loyalty:** There is a strong negative correlation between churn and the adoption of value-added services. Customers without `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, and `TechSupport` are considerably more likely to churn, indicating that a robust service ecosystem is key to retention.
* **Fiber Optic Churn Anomaly:** A notable finding was the high churn rate among customers with `Fiber optic` internet service, which warrants further investigation into potential issues with service quality, pricing, or customer expectations for this specific offering.

This project successfully demonstrates a full cycle of data analysis, from initial data wrangling to the generation of strategic, data-driven recommendations for reducing customer churn.
```eof
