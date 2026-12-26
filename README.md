# Student Grade Prediction Using Machine Learning

## Project Overview
This project predicts students' final academic grades using machine learning techniques. It also identifies students who may need additional academic support based on their predicted grades.

## Internship
Pynexia Tech – Machine Learning Internship  
Week 1 Project

## Dataset
- Source: [UCI Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance)
- Subject: Mathematics
- Total records: 395
- Total features: 33
- Target variable: G3 (Final Grade)

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Data Preprocessing
- Checked missing values and duplicate records.
- Separated numerical and categorical features.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.
- Split the dataset into 80% training and 20% testing data.

## Machine Learning Algorithms
1. Linear Regression
2. Ridge Regression
3. Decision Tree Regression

## Model Evaluation

| Model | R2 Score | RMSE |
|---|---:|---:|
| Linear Regression | 0.7241 | 2.3784 |
| Ridge Regression | 0.7257 | 2.3715 |
| Decision Tree | 0.6568 | 2.6527 |

Ridge Regression achieved the best performance with an R2 score of 0.7257 and RMSE of 2.3715.

## Student Support Identification

Students with predicted final grades below 10 out of 20 were flagged as potentially requiring academic support.

- Test students: 79
- Students flagged for support: 39
- Support classification accuracy: 84.81%
- Recall for students actually scoring below 10: 100%

This is a threshold-based early-warning approach using regression predictions.

## Conclusion
The project demonstrates how machine learning can predict student academic performance and help identify students who may benefit from additional academic guidance.

## Project Notebook
[Open Student Grade Prediction Notebook](Student_Grade_Prediction.ipynb)

## Author
Harith V N
