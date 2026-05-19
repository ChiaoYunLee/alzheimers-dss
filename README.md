# Dementia Prediction Decision Support System

> A clinical decision support system (DSS) that predicts individual Alzheimer's risk from demographic, lifestyle, and clinical data, and generates personalized lifestyle recommendations to guide preventive care.

## Table of Contents
1. [Background and Overview](#1-background-and-overview)
2. [Data Overview](#2-data-overview)
3. [Executive Summary](#3-executive-summary)
4. [Key Findings](#4-key-findings)
5. [Recommendations](#5-recommendations)
6. [Project Structure and Quickstart](#6-project-structure-and-quickstart)
7. [Limitations and Caveats](#7-limitations-and-caveats)


## 1. Background and Overview

Dementia affects over 55 million people worldwide, with Alzheimer's disease accounting for approximately 70% of all cases. Despite growing awareness of the condition, diagnosis most commonly occurs at moderate or severe stages, when intervention options are significantly less effective. Studies estimate that up to 35% of dementia cases are linked to modifiable risk factors including obesity, physical inactivity, depression, smoking, and social isolation, pointing to a critical window for preventive action before cognitive decline begins.

Primary care providers are the most realistic point of intervention, yet they are typically constrained by limited consultation time, insufficient training in cognitive assessment, and a lack of tools that integrate clinical history with behavioral and lifestyle data. Existing screening approaches tend to be fragmented and reactive, relying on subjective judgment or general tools that do not synthesize multiple risk dimensions into actionable guidance.

This project addresses that gap by developing a Decision Support System (DSS) that:

1. Predicts an individual patient's Alzheimer's risk from a holistic set of demographic, genetic, clinical, and lifestyle inputs.
2. Explains the key drivers of that risk using SHAP values.
3. Generates personalized, actionable lifestyle recommendations tied to each patient's specific risk profile.
4. Delivers these outputs through a clinician-facing Streamlit interface connected to a PostgreSQL patient database.


## 2. Data Overview

**Primary source:** [Alzheimer's Prediction Dataset (Global)](https://www.kaggle.com/) via Kaggle, containing 74,283 records from 20 countries. The analysis was scoped to United States records, from which 1,000 patients were randomly sampled.

The flat dataset was normalized into five relational tables in PostgreSQL: Patient, Physician, Visit, PatientTest, Lifestyle, and Diagnosis.

### Key Feature Groups

| Category | Features |
|---|---|
| **Demographic** | Age, gender, education level, income level, employment status, marital status, urban vs. rural living |
| **Genetic and Family History** | APOE-ε4 allele status, family history of Alzheimer's |
| **Clinical** | BMI, diabetes, hypertension, cholesterol level, cognitive test score |
| **Lifestyle** | Physical activity level, dietary habits, sleep quality, alcohol consumption, smoking status, stress level, depression level |
| **Environmental** | Air pollution exposure, social engagement level |
| **Target** | `alzheimers_diagnosis`: binary (Yes / No) |

### Preprocessing Steps

- Dropped the `country` column after filtering to U.S. records.
- Continuous features (age, education level, BMI, cognitive test score) standardized using StandardScaler.
- Categorical features encoded using OneHotEncoder with `drop='first'` to avoid multicollinearity.
- Feature selection guided by a combined Pearson correlation and Cramér's V analysis; the top 10 most predictive variables were retained: age, genetic risk factor, family history, depression level, sleep quality, air pollution exposure, dietary habits, physical activity level, social engagement level, and alcohol consumption.
- Dataset split into training and test sets at the patient level to prevent leakage.


## 3. Executive Summary

By combining a logistic regression classifier with SHAP-based explainability and a rule-based recommendation engine, the DSS produces individualized risk scores and targeted lifestyle guidance for each patient encounter.

**Key result:**

> The logistic regression model achieved a **recall of 0.784** on the held-out test set, selected as the optimal model for a clinical context where minimizing false negatives (missed high-risk patients) is the priority.

### Model Comparison

Seven classifiers were trained and evaluated, with model selection based on recall rather than accuracy given the clinical cost of missed diagnoses:

| Model | Recall |
|---|---|
| **Logistic Regression (selected)** | **0.784** |
| LDA | 0.773 |
| AdaBoost | 0.649 |
| Random Forest | varies by tuning |
| Decision Tree | varies by tuning |
| Gradient Boosting | varies by tuning |
| Extra Trees | varies by tuning |

Logistic regression was also preferred for its coefficient interpretability, which supports clinical explanation of individual predictions.

### What-If Scenarios

Two patient pairs from the report illustrate how the model integrates modifiable factors:

**Sara vs. Alice (both 68-year-old females, same education)**
- Sara: high physical activity, low depression, high social engagement. Risk score: 0.34 (Low Risk).
- Alice: sedentary lifestyle, medium depression, family history of Alzheimer's. Risk score: 0.60 (High Risk).

**Max vs. Matt (both 55-year-old males, similar clinical profiles)**
- Max: low social engagement. Risk score: 0.18 (Low Risk, higher of the two).
- Matt: high social engagement. Risk score: 0.13 (Low Risk).

The contrast between Max and Matt demonstrates that the model places meaningful weight on social isolation as a predictor, even when clinical variables are comparable.


## 4. Key Findings

### 4.1 Predictive Features

Correlation analysis (Pearson for continuous variables, Cramér's V for categorical) identified the strongest predictors of Alzheimer's diagnosis:

- **Age** is the most discriminating continuous feature. Diagnosed patients average 78.8 years compared to 68.1 for non-diagnosed patients, producing a clearly shifted density distribution.
- **Genetic risk factor (APOE-ε4)** and **family history** show the largest categorical differences between groups: 30.4% vs. 12.8% for genetic risk, and 37.0% vs. 25.7% for family history, in diagnosed vs. non-diagnosed patients respectively.
- **Depression level, sleep quality, physical activity, dietary habits, social engagement, air pollution exposure, and alcohol consumption** were retained as the modifiable lifestyle predictors, selected for both their predictive association and their actionability for intervention.
- **BMI, education level, and cognitive test score** showed weaker or inconsistent associations and were not included in the final model.

### 4.2 SHAP Explainability

Each prediction is accompanied by a SHAP waterfall chart showing the contribution of each feature to the individual patient's risk score. This enables the clinician to understand not just the overall risk level but which specific factors are driving it, supporting transparent, patient-centered counseling.

### 4.3 Sensitivity Analysis

Single-feature perturbation analysis confirmed that the model responds appropriately to clinically meaningful changes:

- Changing a patient's age from 61 to 78 meaningfully increases predicted risk, consistent with age being the strongest continuous predictor.
- Adding a positive genetic risk factor to an otherwise low-risk patient produces a substantial risk increase, reflecting the model's appropriate weighting of APOE-ε4.
- Improvements in modifiable factors (e.g., social engagement from Low to High, dietary habits from Unhealthy to Healthy) produce measurable risk reductions, validating the recommendation engine's basis.

### 4.4 System Components

The DSS is built around four integrated components:

- **PostgreSQL database:** centralized, structured storage for patient demographic, clinical, and lifestyle data across six normalized tables (Patient, Physician, Visit, PatientTest, Lifestyle, Diagnosis).
- **Risk prediction engine:** logistic regression model (recall 0.784) trained on the top 10 predictive features; serialized via joblib for deployment.
- **Recommendation generator:** rule-based engine that maps each patient's specific risk profile to personalized, clinician-ready action items across 12 modifiable factors.
- **Streamlit interface:** two-mode application supporting a Clinician Dashboard (patient search, risk assessment, SHAP explanation, recommendations) and a Patient Portal.


## 5. Recommendations

**For clinical implementation**

- Deploy the DSS as a supplementary tool at the point of care in primary care settings, positioned as decision support rather than a replacement for clinical judgment. This framing is essential for provider adoption and aligns with responsible AI principles in clinical environments.
- Prioritize follow-up for patients flagged as High Risk (probability > 0.7), beginning with lifestyle counseling focused on the modifiable factors identified by SHAP as the primary drivers for that individual.
- Use the SHAP waterfall output during patient consultations to explain the risk score in plain language, supporting shared decision-making and improving patient engagement with lifestyle recommendations.

**For system development**

- Validate the model on real-world clinical data before broader deployment. The current model was trained and tested on a synthetic dataset, and performance may differ across clinical populations.
- Extend the patient data model to support longitudinal tracking over multiple visits, enabling the DSS to detect changes in risk trajectory over time rather than producing point-in-time assessments.
- Integrate with FHIR-based EHR systems to enable automated data ingestion and reduce manual data entry burden on clinicians.

**For policy and governance**

- Establish a steering committee including clinical champions, IT staff, and a physician sponsor before deployment to manage adoption risks including resistance, misuse, and workflow mis-specification.
- Define clear liability policies clarifying that DSS outputs are advisory, consistent with FDA Software as a Medical Device (SaMD) guidance, to protect both clinicians and institutions.
- Prioritize deployment in under-resourced primary care settings, where access to specialist referral is limited and a structured risk assessment tool offers the greatest incremental value.


## 6. Project Structure and Quickstart

```
Project/
├── ML_pipeline.ipynb              # EDA, model training, SHAP analysis, sensitivity testing
├── final_project_ui.py            # Streamlit DSS interface (Clinician Dashboard + Patient Portal)
├── Final_Project_UI/
│   └── model.pkl                  # Serialized logistic regression model (joblib)
├── Datasets/
│   ├── alzheimers_prediction_dataset_usa_lc.csv   # Full filtered dataset (U.S. records)
│   ├── training_dataset_lc.csv                    # Training split
│   └── testing_dataset_lc.csv                     # Test split
├── .env                           # Database credentials (not committed)
└── requirements.txt               # Python dependencies
```

**1. Install dependencies**
```bash
pip install -r requirements.txt
```

**2. Configure the database**

Create a `.env` file in the project root with the following variables:
```
DB_NAME=your_database_name
DB_USER=your_username
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
```

**3. Run the ML pipeline**
```bash
jupyter notebook ML_pipeline.ipynb
```

The notebook runs in order: data loading, EDA (univariate, bivariate, and correlation analysis), model training and comparison, SHAP explainability, and sensitivity analysis.

**4. Launch the DSS interface**
```bash
streamlit run final_project_ui.py
```

Select Clinician Dashboard to search for a patient and run a risk assessment, or Patient Portal for a patient-facing view.


## 7. Limitations and Caveats

| Issue | Note |
|---|---|
| Synthetic dataset | The model was trained and tested entirely on synthetic data; real-world clinical performance has not been validated. |
| No EHR integration | The current deployment requires manual data entry; automated ingestion from EHR systems is not yet implemented. |
| Point-in-time assessment | The data model captures individual visits independently; longitudinal risk trajectory analysis across visits is not supported in the current version. |
| Social determinants coverage | While the model includes social engagement, income, and education, other social determinants (e.g., neighborhood environment, caregiver burden) are not captured. |
| U.S.-only scope | The analysis was filtered to U.S. records from a global dataset; generalizability to other healthcare contexts has not been assessed. |
| Liability and regulatory status | The DSS is a prototype and has not been evaluated under FDA Software as a Medical Device (SaMD) or equivalent regulatory frameworks. It should not be used for clinical decision-making without further validation. |

*For academic and research purposes only.*