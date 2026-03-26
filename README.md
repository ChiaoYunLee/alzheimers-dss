# Alzheimer's Risk Assessment Decision Support System

A machine learning-powered Decision Support System (DSS) for early dementia risk assessment, built with a Streamlit web interface and PostgreSQL database.

## Overview

Early detection of Alzheimer's disease is critical for improving patient outcomes, yet clinical decision-making is often limited by time and data complexity. This system assists clinicians by predicting a patient's dementia risk based on lifestyle and clinical factors, and provides personalized recommendations to support care decisions.

## Features

- **Clinician Dashboard** — view and manage patient records, track assessment history
- **Patient Portal** — submit risk assessments and receive personalized lifestyle recommendations
- **ML-based risk prediction** — trained on Alzheimer's data using top predictive features
- **PostgreSQL integration** — stores patient assessments and results persistently

## Project Structure

```
alzheimers_dss/
├── ML pipeline.ipynb              # EDA, feature selection, and model training
├── Datasets/
│   └── alzheimers_preprocess.ipynb        # Data preprocessing notebook
└── Final_Project_UI/
    ├── final_project_ui.py        # Streamlit application
    ├── model.pkl                  # Trained ML model
    └── .streamlit/config.toml     # Streamlit configuration
```


## ML Pipeline

The model was trained on the [Alzheimer's Prediction Dataset (Kaggle)](https://www.kaggle.com/datasets/ankushpanday1/alzheimers-prediction-dataset-global) using the following workflow:

**EDA findings:**
- Age is the strongest predictor — diagnosed patients averaged 78.8 years vs. 68.1 for non-diagnosed
- Genetic risk factor and family history show the largest differences between groups (30.4% vs. 12.8% and 37.0% vs. 25.7% respectively)
- BMI and education level show minimal association with diagnosis

**Top 10 features selected** (via Pearson correlation and Cramér's V):
age, family_history, depression_level, sleep_quality, air_pollution_exposure, dietary_habits, physical_activity_level, social_engagement_level, alcohol_consumption, BMI

## Tech Stack

- **Frontend:** Streamlit
- **Database:** PostgreSQL (psycopg2)
- **ML & Analysis:** scikit-learn, pandas, matplotlib, seaborn, altair

*For academic and research purposes only. This tool is not intended for clinical diagnosis.*