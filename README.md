# Heart-Disease-Prediction-Using-Machine-Learning

## 1. Project Overview

This project aims to predict the presence of heart disease using machine learning classification algorithms. It uses patient medical data to develop predictive models and compare their performance in identifying patients with and without heart disease.

The main objective is to evaluate different machine learning approaches and identify the model that achieves the best predictive performance.

## 2. Dataset Description

The project uses the UCI Heart Disease Dataset (UCI ID: 45).

**Dataset Information:**
- Total Records: 303
- Input Features: 13
- Target Variable: Heart Disease
- Classification Type: Binary Classification

The original target variable was converted into two classes:
- Class 0: No Heart Disease
- Class 1: Heart Disease

## 3. Data Preparation

The data preparation process included:

- Handling missing values using median imputation.
- Checking for duplicate records.
- Identifying potential outliers using the IQR method.
- Applying feature scaling using StandardScaler.
- Performing Exploratory Data Analysis (EDA).

## 4. Dataset Splitting

The dataset was divided into three subsets:

- Training Set: 70% (212 records)
- Validation Set: 15% (45 records)
- Testing Set: 15% (46 records)

## 5. Machine Learning Models

Three classification models were implemented:

1. Logistic Regression
2. Random Forest
3. Neural Network

These models were selected to compare traditional machine learning algorithms with a neural network approach.

## 6. Model Training and Hyperparameter Optimization

The models were trained using the training dataset, while the validation dataset was used to monitor their performance.

GridSearchCV with 5-fold cross-validation was applied to optimize the Random Forest model.

The selected hyperparameters were:

- n_estimators = 200
- max_depth = 5
- min_samples_split = 2

## 7. Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

### Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 86.96% | 82.61% | 90.48% | 86.36% |
| Random Forest | 89.13% | 86.36% | 90.48% | 88.37% |
| Neural Network | 80.43% | 75.00% | 85.71% | 80.00% |

**Best Performing Model:** Random Forest achieved the highest overall performance among the three models, with an accuracy of 89.13% and an F1-score of 88.37%.

## 8. Tools and Technologies

The following tools and libraries were used:

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## 9. Project Files

The repository contains the Jupyter Notebook used for data preparation, exploratory data analysis, model development, training, and evaluation.

## 10. Project Team

This project was developed by:

1. Dhawa Alqahtani
2. Rawan Alshahrani
3. Hams Alhajri

## 11. Course Information

- Course: DS-471
- Project Title: Heart Disease Prediction Using Machine Learning

## 12. Conclusion

The project demonstrated the application of machine learning techniques to heart disease prediction. Among the three evaluated models, Random Forest achieved the best overall predictive performance.

Future improvements may include using larger datasets, testing additional machine learning algorithms, and optimizing the Neural Network architecture to improve its performance.

**Note:** This project is for academic purposes only and is not intended to replace professional medical diagnosis.
