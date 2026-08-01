# NZ Road Crash Data Analysis

This project examines the dataset from the Crash Analysis System (CAS) and aims to anwser the following question: What factors are associated with severe road crashes in New Zealand, and how can this information support road safety decision-making?

---

## Overview

This project investigates patterns in New Zealand road crashes using public CAS data. The analysis focuses on crash severity, geography, road environment, weather, lighting, road-user involvement, and predictive modelling.

The intended audience is transport analysts, road safety teams, local government decision-makers, and policy analysts interested in evidence-based road safety interventions.

---

## Problem

Road safety agencies need to understand where and why severe crashes occur so that resources can be targeted effectively. This project analyses crash patterns to identify conditions and road-user groups associated with serious and fatal crashes.

---

## Objectives

- Clean and prepare the CAS road crash dataset for analysis.
- Identify geographic, environmental, and road-user factors associated with severe crashes.
- Compare crash severity patterns across regions, urban/rural areas, speed limits, weather, and lighting conditions.
- Build simple classification models to explore which factors best predict severe crashes.
- Communicate findings through visualisations, summary insights, and recommendations.

---

## Dataset

**Source**

- New Zealand Transport Agency / Waka Kotahi Crash Analysis System open data.
- https://opendata-nzta.opendata.arcgis.com/datasets/NZTA::crash-analysis-system-cas-data-1/explore?location=-6.014562%2C0.000000%2C2.00
- Place the downloaded file in `data/raw/` before running the project.

**Time Period**

- 2000–2025

**Records**

- 910,524 crash records

**Variables**

- Crash severity
- Year
- Region and territorial authority
- Urban/rural classification
- Speed limit
- Road surface and road character
- Weather and lighting conditions
- Vehicle and road-user involvement
- Injury counts
- NZTM coordinates


**Notes**

- Raw data is not modified directly.
- Cleaned and analysis-ready datasets are saved in `data/processed/`.
- Severe crashes are defined as fatal or serious crashes.


---

## Project Workflow

```text
Acquire data
      ↓
Assess data quality
      ↓
Clean data
      ↓
Exploratory analysis
      ↓
Geographic and environmental analysis
      ↓
Road-user analysis
      ↓
Predictive modelling
      ↓
Findings and recommendations
```

---

## Methodology

### 1. Data Acquisition

The raw Crash Analysis System dataset was downloaded from the Waka Kotahi open data portal and stored locally in `data/raw`

---

### 2. Data Quality Assessment

The dataset was assessed for missing values, duplicate record, inconsistent data types, unusual values and variables that required further intepretation or feature engineeering before analysis.

---

### 3. Data Cleaning

Cleaning included selecting core analytical variables, backfilling missing regions where possible using territorial authority mappings, converting road user counts into binary involvement indicators and preparing a modelling dataset.

---

### 4. Exploratory Analysis

EDA examined crash severity distribution, numerical correlations, regional patterns, road environment variables, weather, lighting, and road-user involvement.

---

### 5. Statistical Analysis / Machine Learning

Simple binary classification models were trained to predict whether a crash was severe. Severe crashes were defined as fatal or serious crashes. Model performance was evaluated using metrics appropriate for class imbalance, including precision, recall, F1-score, and ROC AUC.

---


## Key Findings

- Crash severity is influenced by multiple interacting factors, rather than a single dominant cause.
- Higher speed limit roads were associated with a greater likelihood of fatal and serious crashes.
- Rural roads generally exhibited higher crash severity than urban roads.
- Poor lighting conditions (night, limited street lighting) increased the risk of severe crashes.
- Adverse weather and road surface conditions contributed to increased crash severity, although their effect was smaller than speed and road environment.
- The types of road users involved (pedestrians, motorcycles, etc.) were important predictors of severe outcomes.
- Random Forest outperformed Logistic Regression, demonstrating that non-linear relationships were present within the data.
- Feature importance analysis identified variables such as speed limit, road characteristics, lighting, weather, and vehicle involvement as the strongest predictors of severe crashes.

---

## Recommendations (if needed)

Based on the analysis:

- Recommendation 1
- Recommendation 2
- Recommendation 3

---



## Future Improvements

- Improvement 1
- Improvement 2
- Improvement 3

---

