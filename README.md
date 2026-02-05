# Predicting Heart Failure Mortality

This project focuses on using clinical records to predict mortality in patients with heart failure. By analyzing physiological markers and lifestyle factors, the project implements machine learning models to identify high-risk patients and support clinical decision-making.

## Project Overview
Heart failure is a critical health condition where the heart cannot pump enough blood to meet the body's needs. This project leverages the "Heart Failure Clinical Records" dataset to determine which clinical features (such as serum creatinine, ejection fraction, and age) are most predictive of survival.

This project utilizes an optimized XGBoost classifier to calculate the probability of a DEATH_EVENT. To make this actionable, the output is transformed into a Heart Failure Risk Score that categorizes patients into three tiers:
* **Low Risk ($P < 0.2$):** Routine monitoring.
* **Medium Risk ($0.2 \leq P < 0.7$):** Increased clinical surveillance.
* **High Risk ($P \geq 0.7$):** Immediate medical intervention.

---

## Project Structure

### Data Preprocessing & Exploratory Analysis
The initial phase focuses on understanding the clinical data:
* **Exploratory Data Analysis (EDA):** Investigating the distribution of survival rates across demographics (Age, Gender) and pre-existing conditions (Diabetes, High Blood Pressure).
* **Correlation Analysis:** Identifying which medical markers have the strongest relationship with mortality.
* **Data Preparation/Engineering**	Stratified splitting and feature scaling.

### Machine Learning & Prediction
The core of the project involves building a predictive pipeline:
* **Model Building:**	Establishing a benchmark with Logistic Regression and Random Forest , Implementing an optimized XGBoost classifier.
* **Precision-Recall Threshold Tunning:**	Find the "Optimal Clinical Threshold" that maximizes Recall while keeping an acceptable level of Precision.
* **Risk Stratification:**	Mapping probabilities to actionable Low, Medium, and High Risk tiers.
* **Explanations:**	Utilizing Permutation Importance. Utilizing SHAP values for global and local clinical transparency.
* **Fairness & Bias Audit:**	Conducting a Fairness Audit as a final check for demographic equity.

---


## Dataset Variables

The clinical dataset includes features that contribute to the target prediction:
* **Demographics:** (e.g., age, sex).
* **Clinical Measurements:** (e.g., ejection fraction, blod pressure).
* **Laboratory Results:** (e.g., serum creatinine, serum sodium, CPK levels).
* **Comorbidities:** (e.g., diabetes, anaemia, smoking status).
* **Target:** DEATH_EVENT
  * **DEATH_EVENT = 0:** Patient survived
  * **DEATH_EVENT = 1:** Patient died


---

## How to Run

To replicate the analysis and predictions, follow these steps:

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/nour-abuhassira/Predicting-Heart-Failure-Mortality.git](https://github.com/nour-abuhassira/Predicting-Heart-Failure-Mortality.git)
   cd Predicting-Heart-Failure-Mortality
2. **Install Required Libraries:**
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn
3. **Execute the Notebook:**
  Open and run Predicting Heart Failure Mortality.ipynb to view the data insights and machine learning results.
