# 🏥 Healthcare Appointment Analytics & No-Show Prediction

## 📌 Project Overview

Missed medical appointments reduce healthcare efficiency, increase revenue loss, and disrupt workforce planning. 

This project applies statistical analysis and machine learning to examine appointment patterns, identify key drivers of no-show behavior, and evaluate predictive modeling performance within a virtual clinical dataset.

The goal: transform raw healthcare data into actionable operational insights.

---

## 🎯 Business Problem

The clinic experiences:
- 10.39% overall no-show rate
- $123,391 in revenue loss due to missed appointments
- Uneven service growth trends
- Seasonal fluctuations in attendance

This analysis answers:

- Which patient groups are most likely to miss appointments?
- Are insurance or demographic factors statistically significant?
- Which services drive the most revenue — and risk?
- Can we predict no-show events in advance?

---

## 🛠 Methodology

### 1️⃣ Data Preparation
- Multi-table dataset integration
- Datetime feature engineering (Year, Month)
- Missing value handling
- Categorical encoding
- Feature scaling

### 2️⃣ Exploratory Data Analysis
- Demographics (age, gender, income, chronic conditions)
- Service utilization trends
- Revenue distribution by service
- Regional appointment rates
- Monthly seasonality patterns
- No-show segmentation by:
  - Age group
  - Insurance type
  - Service type
  - Region

### 3️⃣ Statistical Testing
- Chi-Square Test for Insurance vs No-Show
- Result: p-value = 0.7  
  → No statistically significant relationship

### 4️⃣ Predictive Modeling
- Logistic Regression (No-show prediction)
- Linear Regression (2-year service forecast)

---

## 📊 Key Findings

### 🔹 Service & Revenue Insights
- Routine exams account for 30.56% of visits
- Glaucoma management generates the highest revenue ($270K)
- Contact lens fit shows strongest growth (3.97% CAGR)
- Routine exams show negative growth (-1.30%)

### 🔹 No-Show Patterns
- Overall no-show rate: 10.39%
- Children: Highest no-show rate (11.9%)
- Seniors: Lowest (9.6%)
- Insurance not statistically significant
- Urban_B & Rural_D show higher non-attendance

### 🔹 Financial Impact
- $123,391 lost due to no-shows
- Glaucoma management accounts for highest revenue loss

---

## 🤖 Model Performance

### Logistic Regression
- Accuracy: 50%
- ROC-AUC: 0.461
- Performance impacted by:
  - Class imbalance
  - Synthetic dataset limitations

### Forecasting (Myopia Control)
- Predicted appointments for 2028–2029
- Limited reliability due to short time series (5 years)

---

## 📈 Strategic Implications

- Implement targeted reminders for pediatric appointments
- Protect high-revenue services from attendance variability
- Adjust staffing based on seasonal demand
- Improve feature engineering for stronger predictive modeling

---

## 🧰 Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- SciPy
- Matplotlib
- Seaborn
- Plotly

---

## 🚀 What This Project Demonstrates

- End-to-end healthcare analytics workflow
- Statistical reasoning in healthcare data
- Revenue impact analysis
- Predictive modeling evaluation
- Translating data into operational recommendations

---

## 👨🏽‍⚕️ About Me

With a background in Optometry and advanced data analytics training, I specialize in transforming clinical data into actionable healthcare intelligence.

---

⭐ If you found this project interesting, feel free to connect or share feedback!
