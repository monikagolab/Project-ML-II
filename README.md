# Machine Learning in Finance II: Final Project
**Authors:** Monika Gołąb 449696 & Igor Bąk 454200

---

## 1. Project Overview

This project was completed as part of the **Machine Learning in Finance II** course during the Winter Semester 2026/2027.

The objective is to apply machine learning techniques to two real-world prediction problems using flight-related datasets. The project consists of two complementary tasks:
1. **Flight Delay Prediction** – a binary classification problem
2. **Flight Price Prediction** – a regression problem

---

## 2. Classification: Flight Delay Prediction

**Objective:** Predict whether a flight will arrive at its destination at least 15 minutes late.

The task is formulated as a **binary classification problem**, where the target variable indicates whether a flight experienced an arrival delay.

### Models Used
- CatBoost
  
### Evaluation Metrics

---

## 3. Regression: Flight Price Prediction

**Objective:** Predict the ticket price of a domestic flight based on its characteristics.

The task is formulated as a **regression problem**, where the target variable is the flight ticket price.

### Models Used

- Baseline (average price of the cabin class)
-  LightGBM
-  Neural Network (TBD)

### Evaluation Metrics
- RMSE
- MAE
- MAPE
- R²

### Results (test set)

| Model | R² | RMSE (INR) | MAE (INR) | MAPE |
|---|---|---|---|---|
| Baseline | 0.880 | 7,879 | 4,889 | 43.7% |
| LightGBM | 0.990 | 2,324 | 1,097 | 6.7% |
| Neural Network | – | – | – | – |

---

## 4. Project Structure

```text
Project-ML-II/
│
├── README.md
│
├── dataset_Classification/
│   └── Jan_2019_ontime.csv
│   └── Jan_2020_ontime.csv
│
└── dataset_Regression/
│   └── economy.csv
│   └── business.csv
│
└── classification.ipynb
│
│
└── regression.ipynb
