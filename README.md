# User Churn Analytics

### Predicting User Churn in a Music Streaming Platform

## 1. Project Overview

This project explores user churn prediction in a simulated music streaming platform using machine learning, statistical modelling and behavioural analytics.

The objective is to identify users who are likely to cancel their subscriptions based on historical interactions, engagement patterns, subscription status and activity levels.

The project combines exploratory data analysis, feature engineering, probabilistic risk modelling and machine learning to develop a data-driven churn prediction framework.

## 2. Project Objectives

- Understand user behaviour and identify key indicators of churn.
- Investigate the relationship between platform interactions and cancellation probability.
- Develop meaningful user-level features from event-level data.
- Build and evaluate machine learning models for churn prediction.
- Generate predictions for the Kaggle competition.
- Maintain a reproducible and interpretable analytical workflow.

## 3. Repository Structure

```text
User-Churn-Analytics-/
│
├── Documents/
│   └── Project documentation and reports
│
├── Notebooks/
│   └── Data analysis, feature engineering,
│       modelling and evaluation notebooks
│
├── data/
│   ├── processed/
│   │   └── Processed datasets
│   ├── example_submission.csv
│   ├── user_churn_snapshots.csv
│   ├── train.parquet  [Download required]
│   └── test.parquet   [Download required]
│
├── submissions/
│   └── Generated prediction files
│
├── .gitignore
└── README.md
```

| Directory | Description |
|---|---|
| `Documents/` | Supporting project documentation, reports and presentations. |
| `Notebooks/` | Jupyter notebooks containing the analytical and machine learning workflow. |
| `data/` | Input datasets and engineered user-level features. |
| `data/processed/` | Intermediate and processed datasets. |
| `submissions/` | Prediction files generated for the Kaggle competition. |

## 4. Dataset Availability

The original datasets are provided through the Kaggle competition.

Unfortunately, due to GitHub's individual file size limit of 100 MiB, we are unable to include the original training and testing datasets directly in this repository. We apologise for the inconvenience.

| Dataset | Approximate size | Availability |
|---|---:|---|
| `train.parquet` | 568 MB | Kaggle |
| `test.parquet` | 135 MB | Kaggle |
| `example_submission.csv` | 32 KB | Included |
| `user_churn_snapshots.csv` | 21 MB | Included |

**Kaggle Project:** [Download the original datasets](INSERT_KAGGLE_PROJECT_LINK_HERE)

After downloading the datasets, please place `train.parquet` and `test.parquet` inside the `data/` directory, as indicated in the repository structure.

The original datasets have been intentionally excluded using `.gitignore` to comply with GitHub's file size restrictions.

## 5. Methodology

The project follows a structured machine learning workflow:

```text
Raw Event-Level Data
         │
         ▼
Exploratory Data Analysis
         │
         ▼
Data Preprocessing
         │
         ▼
User-Level Feature Engineering
         │
         ▼
Statistical Risk Modelling
         │
         ▼
Machine Learning & Validation
         │
         ▼
Final Churn Predictions
```

The approach investigates behavioural patterns, subscription characteristics and cancellation-related interactions to estimate individual user churn risk.

Particular attention is given to temporal consistency, target construction, validation methodology and model interpretability.

## 6. Getting Started

### Clone the repository

```bash
git clone https://github.com/Megha673/User-Churn-Analytics-.git
cd User-Churn-Analytics-
```

### Download the datasets

Download the original training and testing datasets from the Kaggle competition link provided above and place them in the `data/` directory.

### Set up the Python environment

Creating a virtual environment is recommended:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the Python dependencies required by the notebooks.

### Run the notebooks

Open the `Notebooks/` directory using Jupyter Notebook, JupyterLab or VS Code.

Follow the analytical workflow from data exploration and preprocessing through feature engineering, model training, evaluation and prediction generation.

## 7. Results and Documentation

The `Documents/` directory contains supporting project documentation explaining the methodology, mathematical formulation, experimental findings and conclusions.

The `submissions/` directory contains the generated prediction files for the Kaggle competition.

## 8. Reproducibility

This repository is organised to support transparency and reproducibility. The notebooks, processed datasets and supporting documentation are intended to provide a clear understanding of the analytical decisions and modelling workflow.

Access to the original Kaggle datasets is required to reproduce the complete pipeline from raw data.

---

*Developed as part of an academic Python for Data Science project, combining statistical reasoning, machine learning and behavioural analytics to investigate user churn.*
