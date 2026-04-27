# Machine Learning for Injury Risk Prediction

**Author:** Talitha Canabarra Quigg  

---

## Overview

This project applies machine learning techniques to predict whether a football player is likely to suffer an injury in the next season.

It follows an end-to-end data science workflow, including exploratory analysis, preprocessing, model development, evaluation, and interpretability.

The goal is to demonstrate how predictive models can support **injury prevention and performance optimisation** in sports analytics.

---

## Project Objective

Develop a predictive model to classify athletes based on injury risk using physiological, performance, and behavioural data.

This type of analysis can support:
- Preventive training strategies  
- Load management decisions  
- Risk-aware athlete monitoring  

---

## Dataset

- Source: Kaggle (University Football Injury Dataset)  
- Size: 800 athletes, 19 features  
- Balanced target variable  

### Features include:
- Physical: Age, Height, Weight  
- Performance: Sprint speed, agility  
- Recovery: Sleep, stress  
- Training: Matches played, training hours  

**Target:**
- `Injury_Next_Season` (0 = No, 1 = Yes)

---

## Workflow

### 1. Exploratory Data Analysis
- Distribution analysis  
- Outlier detection  
- Correlation matrix  
- Class balance verification  

### 2. Data Preprocessing
- Removal of redundant feature (BMI)  
- Numerical scaling (StandardScaler)  
- Categorical encoding (OneHotEncoder)  
- Missing value imputation  
- Stratified train/test split (80/20)  

### 3. Model Development

Three models were trained and optimised using cross-validation:

- Random Forest  
- Support Vector Machine (SVM)  
- K-Nearest Neighbours (KNN)  

Hyperparameter tuning:
- GridSearchCV  
- Stratified K-Fold (k=5)  

Primary metric:
- **F1-score**

---

## Results

| Model           | Accuracy | F1-score | ROC AUC |
|----------------|----------|----------|--------|
| Random Forest  | 0.95     | 0.949    | 0.994  |
| SVM            | 0.96     | 0.956    | 0.996  |
| KNN            | 0.93     | 0.929    | 0.990  |
| Neural Network | 0.98     | 0.981    | 0.998  |

### Key Insights
- SVM achieved the best performance among classical models  
- Random Forest provided strong interpretability and stability  
- Neural networks captured more complex non-linear relationships  

---

## Feature Importance

Key predictors of injury risk:
- Stress level  
- Balance score  
- Reaction time  
- Sleep duration  
- Age and height  

These results are consistent with known factors related to fatigue and recovery.

---

## Model Explainability

SHAP (SHapley Additive Explanations) was used to:
- Identify global feature importance  
- Explain individual predictions  

This improves model transparency and supports real-world applicability.

---

## Neural Network Benchmark

A simple feedforward neural network was implemented using TensorFlow/Keras.

- Early stopping used to prevent overfitting  
- Achieved highest overall performance  
- Demonstrated ability to capture non-linear interactions  

---

## Technologies Used

- Python  
- pandas, numpy  
- matplotlib, seaborn  
- scikit-learn  
- SHAP  
- TensorFlow / Keras  

---

## How to Run

```bash
git clone https://github.com/your-username/ml-injury-risk-prediction.git
cd ml-injury-risk-prediction
pip install -r requirements.txt