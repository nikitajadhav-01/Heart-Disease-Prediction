# Heart Disease Prediction using Machine Learning

## Project Overview
This project predicts the presence of heart disease using patient health-related features and Machine Learning classification algorithms.

## Dataset
- Dataset: Cleveland Heart Disease Dataset
- Total Records: 303
- Input Features: 13
- Target: Heart Disease (0 = No Disease, 1 = Disease)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Data Preprocessing
- Checked missing values
- Handled missing values using median
- Checked duplicate records
- Converted target into binary classification
- Applied StandardScaler
- Train-test split (80:20)

## Machine Learning Models
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Model Evaluation

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 86.89% | 81.25% | 92.86% | 86.67% |
| Decision Tree | 73.77% | 67.65% | 82.14% | 74.19% |
| Random Forest | 90.16% | 84.38% | 96.43% | 90.00% |

## Best Model
Random Forest Classifier

- Accuracy: 90.16%
- Precision: 84.38%
- Recall: 96.43%
- F1 Score: 90.00%

## Project Files
- Heart_Disease_Prediction.ipynb
- heart_disease.data
- heart_disease_model.pkl
- heart_disease_columns.pkl
- heart_disease_scaler.pkl
- README.md
- requirements.txt

## Disclaimer
This project is for educational purposes only and is not intended for medical diagnosis.

## Author
Machine Learning Project
