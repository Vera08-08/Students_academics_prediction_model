# Student Performance Prediction Using Machine Learning

## Project Overview

This project explores the use of machine learning techniques to predict students' final mathematics grades using demographic, family, social, and academic-related characteristics.

The project uses the Student Performance dataset and applies data analysis, visualization, preprocessing, and regression algorithms to investigate factors associated with students' academic performance.

## Objectives

- Explore and understand student performance data.
- Identify patterns and relationships between student characteristics and final grades.
- Prepare categorical and numerical data for machine learning.
- Develop and compare regression models.
- Evaluate model performance using appropriate regression metrics.
- Examine feature importance and prediction errors.

## Dataset

**Dataset:** Student Performance Dataset (Mathematics)

- Number of students: 395
- Original attributes: 33
- Target variable: `G3` (final mathematics grade)
- Grade scale: 0–20

The dataset contains information about students' demographics, family backgrounds, study habits, social activities, and academic performance.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Methodology

### 1. Data Exploration
Examined dataset structure, summary statistics, categorical variables, numerical variables, and grade distributions.

### 2. Data Analysis and Visualization
Investigated relationships between student characteristics and final grades using statistical analysis and visualizations.

### 3. Data Preprocessing
- Separated predictors and target variable.
- Applied one-hot encoding to categorical features.
- Prepared numerical features.
- Split the dataset into training and testing sets using an 80:20 ratio.

The previous grades `G1` and `G2` were excluded to investigate final-grade prediction using other student characteristics.

### 4. Model Development

Two regression algorithms were implemented:

- Linear Regression
- Random Forest Regressor

### 5. Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### 6. Hyperparameter Tuning

GridSearchCV with five-fold cross-validation was used to optimize the Random Forest model.

### 7. Model Interpretation

Feature importance analysis, residual analysis, and prediction error investigation were performed to understand model behaviour.

## Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 3.40 | 4.20 | 0.1415 |
| Original Random Forest | 3.00 | 3.79 | 0.2977 |
| Tuned Random Forest | 3.02 | 3.80 | 0.2944 |

The original Random Forest model achieved the best performance on the test set.

### Key Findings

- Random Forest outperformed Linear Regression on the test set.
- Absences and previous academic failures were the two most important features in the original Random Forest model.
- 48 out of 79 test predictions were within three grade points of the actual grades.
- Hyperparameter tuning did not improve test-set performance.

## Limitations

- The dataset contains a relatively small number of observations.
- The model's predictive performance remains modest.
- Extreme student grades were sometimes difficult to predict accurately.
- The analysis identifies predictive relationships, not causal relationships.
- Excluding previous grades may limit predictive performance.

## Conclusion

This project demonstrates how machine learning can be applied to student academic performance analysis.

Although the Random Forest model performed better than Linear Regression, the results indicate that predicting final academic grades using demographic, family, social, and other student characteristics remains challenging.

Further experimentation with additional features, alternative algorithms, and model evaluation techniques could improve predictive performance.

## Project Structure

```text
Students_academics_prediction_model/
│
├── notebooks/
│   └── student_performance.ipynb
│
├── student-mat.csv
│
├── README.md
│
└── requirements.txt
```

## Author

**Vera Boateng**

GitHub: [Vera08-08](https://github.com/Vera08-08)

*An ongoing learning project in data analysis and machine learning.*
