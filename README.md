# SmartDemand-AI

**An End-to-End Machine Learning Project for Retail Demand Forecasting**

## Overview

SmartDemand-AI is a machine learning project focused on retail demand forecasting using historical grocery sales data.

The project aims to analyze historical sales patterns, identify factors influencing product demand, and develop predictive models that can forecast future sales across multiple stores and product families.

The ultimate goal is to build a practical forecasting solution that can support better inventory planning, demand estimation, and data-driven business decisions.

## Business Problem

Accurate demand forecasting is an important challenge in retail.

Overestimating demand can lead to excess inventory and increased storage costs, while underestimating demand can result in stockouts, lost sales, and poor customer experiences.

SmartDemand-AI explores how historical sales, promotional activities, store characteristics, transactions, holidays, and external economic indicators can be used to improve demand forecasting.

## Dataset

The project uses the **Store Sales - Time Series Forecasting** dataset from Kaggle, based on sales data from Corporación Favorita, an Ecuadorian grocery retailer.

The dataset contains historical sales information across multiple stores and product families, along with additional information that may influence demand.

For a detailed explanation of the dataset, its files, and columns, see [DATASET.md](<DATASET.md>).

**Dataset source:** [Kaggle – Store Sales: Time Series Forecasting](<https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data>)

## Results

The goal is to forecast daily sales 16 days ahead, for each store and product family.

**LightGBM reduced the average error (RMSE) by about 45% compared with a simple baseline.** The baseline predicts each day's sales using a 7-day average of sales from at least 16 days earlier.

To check that the result wasn't luck, I tested on three separate 16-day periods. Each time, a new model was trained only on data from before the test period.

| Test period (2017) | Baseline RMSE | LightGBM RMSE | Error reduction |
| --- | --- | --- | --- |
| 29 June – 14 July | 428.10 | 211.67 | 51% |
| 15 July – 30 July | 413.08 | 229.81 | 44% |
| 31 July – 15 August | 328.12 | 207.40 | 37% |
| **Average** | **389.77** | **216.29** | **45%** |

### Model comparison

All models below were tested on the same period, 31 July – 15 August 2017. Lower RMSE is better.

| Model | RMSE | R² |
| --- | --- | --- |
| Baseline (7-day average) | 328.12 | – |
| Linear Regression | 279.20 | 0.950 |
| LightGBM, 12 features | 274.15 | 0.952 |
| **LightGBM, with store and product family added, and more trees** | **207.40** | **0.972** |

### Observations

- **Past sales matter most.** Sales from 21 days earlier and the 7-day average were the two most important features.
- **Everyday food is the easiest to forecast.** For PRODUCE, GROCERY I and DAIRY, the average error is only 9–11% of average sales.
- **Some families are hard to forecast.** For SCHOOL AND OFFICE SUPPLIES, the average error is about 91% of average sales, so those forecasts shouldn't be relied on.

### Limitations

- All three test periods are in summer 2017, so the model hasn't been tested on busy seasons such as Christmas.
- The model settings were chosen using the last test period, so that score may be slightly optimistic.

See the [model training and evaluation notebook](notebooks/03_model_training_and_evaluation.ipynb) for the full work.

## Project Objectives

- Perform exploratory data analysis (EDA) to understand sales patterns and distributions.
- Investigate temporal, promotional, geographical, and economic factors affecting demand.
- Prepare and consolidate data from multiple sources.
- Engineer meaningful features for time-series forecasting.
- Develop and compare machine learning models.
- Evaluate model performance using time-based validation.
- Build a dashboard for visualizing forecasts and business insights.
- Explore deployment and MLOps practices for a reproducible ML workflow.

## Technology Stack

| Category | Technologies |
| --- | --- |
| Programming | Python |
| Data manipulation | Pandas, NumPy |
| Data visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, LightGBM |
| Data storage | CSV, Parquet |
| Development | Jupyter Notebook, VS Code |
| Version control | Git, GitHub |

Additional technologies will be introduced as the project progresses.

## Repository Structure

``` text
SmartDemand-AI/
│
├── data/
│   ├── raw/                 # Original datasets
│   └── processed/           # Consolidated and processed data
│
├── notebooks/
│   ├── 01_data_exploration_and_consolidation.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_model_training_and_evaluation.ipynb
│
├── README.md
├── DATASET.md
├── requirements.txt
└── .gitignore
```

Raw and processed datasets are excluded from version control because of their size. Refer to DATASET.md for instructions on obtaining the original data.

## Development Roadmap

The project is being developed incrementally, with an emphasis on understanding each stage rather than simply training a model.

- [x] Dataset exploration and initial analysis
- [x] Data consolidation and integration
- [x] Feature engineering
- [x] Data preprocessing and preparation
- [x] Machine learning model development
- [x] Model evaluation and comparison
- [ ] Forecast visualization dashboard
- [ ] API development
- [ ] Experiment tracking and model management
- [ ] Cloud deployment and MLOps

## Current Status

**Current phase: Model Training and Evaluation Completed**

The data has been explored and consolidated, features have been created, and the models have been trained and compared on three separate time periods.

The consolidated dataset contains 3,000,888 records and 21 columns. After adding the features and removing rows without enough sales history, the modelling dataset contains 2,961,684 records and 25 columns.

The next stage is to create forecasts for the Kaggle test period (16–31 August 2017), followed by a dashboard to visualize them.

## Project Philosophy

This project emphasizes:

- Reproducible data preparation.
- Proper time-series validation and prevention of data leakage.
- Meaningful feature engineering.
- Model evaluation based on business-relevant metrics.
- Clean, modular, and maintainable code.
- Progressive development toward an end-to-end machine learning system.

---

**Project:** SmartDemand-AI  
**Status:** In Development  
**Language:** Python