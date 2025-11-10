# 🤖 AI in Software Engineering — Group Project

**Group Members**

* George Omondi Alando — Group Leader
* Maureen Gathoni
* Francis Promise
* Bill Clinton Onyango
* Erick Midida
* Abraham Sitori

---

# 🤖 AI Project Report  
## Predicting Student Dropout Rates & Hospital Readmission Risk  
### By: Maureen Gathoni  

---

## 🧩 Part 1: General AI Problem (Predicting Student Dropout Rates)

### 1️⃣ Problem Definition 

**Problem Statement:**  
An AI system that predicts the likelihood of students dropping out within the next academic year.

**Objectives**
1. Predict students at risk of dropping out early.  
2. Enable institutions to take preventive actions (counseling, financial aid).  
3. Reduce overall student dropout rates through data-driven interventions.

**Stakeholders**
- University administration (academic and retention departments).  
- Students and student support counselors.

**Key Performance Indicator (KPI)**
- **AUC-ROC Score** — measures the model’s ability to rank students by dropout risk.

---

### 2️⃣ Data Collection & Preprocessing 

**Data Sources**
1. Student Information System (SIS): academic history, GPA, attendance.  
2. Learning Management System (LMS): logins, assignment submissions, participation rate.

**Potential Bias**
- **Socioeconomic bias:** Students from lower-income backgrounds may be overrepresented as “at risk,” leading to unfair targeting.

**Preprocessing Steps**
1. Handle missing data using imputation and missing-value indicators.  
2. Encode categorical variables (e.g., course, program) and normalize numeric data.  
3. Engineer features such as GPA trends, attendance rate, and submission timeliness.

---

### 3️⃣ Model Development 

**Chosen Model:** Random Forest  
**Justification:**  
Performs well with mixed data, handles missing values, provides feature importance, and reduces overfitting compared to single trees.

**Data Split**
- 70% Training  
- 15% Validation  
- 15% Testing

**Hyperparameters to Tune**
1. `n_estimators` – controls ensemble size for performance stability.  
2. `max_depth` – limits tree growth to avoid overfitting.

---

### 4️⃣ Evaluation & Deployment 

**Evaluation Metrics**
- **AUC-ROC:** Evaluates overall ranking ability.  
- **F1 Score:** Balances precision and recall for imbalanced dropout data.

**Concept Drift**
- Occurs when relationships between features and target change over time (e.g., due to new teaching policies).  
- **Monitoring:** Track performance over time and retrain periodically.

**Technical Challenge**
- **Scalability:** Real-time scoring for large student populations; solved by deploying through scalable APIs (e.g., FastAPI + Docker).

---

## 🏥 Part 2: Case Study — Hospital Readmission Prediction (40 pts)

### Problem Scope 
**Problem:** Predict patient readmission within 30 days post-discharge.  
**Objectives**
1. Identify high-risk patients before discharge.  
2. Support clinicians with actionable insights.  
3. Reduce hospital readmission rates and costs.

**Stakeholders**
- Clinicians and discharge planners.  
- Hospital administration and quality management teams.

---

### Data Strategy 

**Data Sources**
1. **Electronic Health Records (EHR):** diagnoses, vitals, labs, medications.  
2. **Claims & Demographics:** insurance type, past admissions, comorbidity index.

**Ethical Concerns**
1. **Patient Privacy:** Sensitive PHI must be protected under HIPAA.  
2. **Algorithmic Bias:** Unequal predictions for specific demographics could lead to unfair care.

**Preprocessing & Feature Engineering Pipeline**
1. De-identify patient data to remove PHI.  
2. Merge datasets by patient ID and admission timestamp.  
3. Handle missing lab values with imputation and add missingness flags.  
4. Engineer features:
   - Prior admission count  
   - Comorbidity index  
   - Polypharmacy indicator  
   - Discharge disposition  
   - Follow-up appointment status  
5. Normalize continuous variables and encode categorical data.  
6. Time-based train/validation/test split to prevent data leakage.

---

### Model Development 

**Chosen Model:** Gradient Boosting (XGBoost or LightGBM)  
**Justification:**  
High accuracy, handles missing values, interpretable via feature importance, and performs well on structured medical data.

**Hypothetical Confusion Matrix**

|                       | Predicted Readmit | Predicted Not Readmit |
|------------------------|------------------:|-----------------------:|
| **Actual Readmit**     | 120 (TP)          | 30 (FN)                |
| **Actual Not Readmit** | 40 (FP)           | 810 (TN)               |

**Precision:** 120 / (120 + 40) = **0.75**  
**Recall:** 120 / (120 + 30) = **0.80**  
**F1 Score:** ≈ **0.77**

---

### Deployment 

**Integration Steps**
1. Validate model using retrospective data and clinician review.  
2. Package model as a REST API using Docker + FastAPI.  
3. Integrate with hospital EHR for automatic risk scoring at discharge.  
4. Display risk levels and key features via clinician dashboard.  
5. Log predictions and feedback for retraining.  
6. Continuous monitoring of performance and drift.

**Compliance (HIPAA)**
- Data encryption (TLS in transit, AES-256 at rest).  
- Role-based access control and audit logs.  
- Business Associate Agreements (BAAs) with cloud vendors.  
- Routine compliance audits and developer HIPAA training.

---

### Optimization 
**Overfitting Solution:**  
Apply **early stopping** and **regularization** (L1/L2 penalties) during training. Use k-fold cross-validation to generalize performance.

---

## 💭 Part 3: Critical Thinking 

### Ethics & Bias 

**Impact of Biased Data**
- Underrepresented groups may receive inaccurate risk predictions → worsened care or missed follow-ups.  

**Mitigation Strategy**
- Use **reweighting** or **fairness constraints** to balance class distributions, and monitor fairness metrics (e.g., equalized odds) across demographics.

---

### Trade-offs 

**Interpretability vs Accuracy**
- Complex models (deep learning, ensembles) may be more accurate but are hard to explain.  
- Interpretable models (logistic regression, shallow trees) are easier for clinician trust and regulatory approval.  
- Healthcare often favors interpretability with explainable tools (e.g., SHAP values).

**Limited Computational Resources**
- Use lightweight models like **Logistic Regression** or **Random Forests** with fewer trees.  
- Perform **batch scoring** instead of real-time prediction to save resources.

---

## 🪞 Part 4: Reflection & Workflow Diagram 

### Reflection 

**Most Challenging Step:**  
Data cleaning and feature alignment — medical datasets have high missingness and inconsistent formats.

**Improvements with More Resources:**  
- Collect more labeled data from multiple hospitals.  
- Automate ETL pipelines and improve data governance.  
- Perform external validation for generalization.

---



