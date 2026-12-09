# ML-Project-
DS230 Machine Learning – Final Project Phase 1: Hotel Booking Data Analysis, Cleaning, Feature Engineering, and Preprocessing Pipelines.
 Intelligent Hospitality Analytics
 DS230 – Machine Learning | Final Project – Phase 1
Fall 2026/2027

Introduction

The hospitality industry generates large amounts of booking data that can provide valuable insights into customer behavior, booking patterns, and hotel performance.

This project focuses on analyzing hotel booking data from two types of hotels: **Resort Hotel (H1)** and **City Hotel (H2)**. The dataset contains 119,390 booking records and 31 features.

The main purpose of this phase is to explore and understand the data, identify quality issues, apply suitable preprocessing techniques, and prepare reliable datasets for future machine learning tasks.

The project also investigates different preprocessing strategies and evaluates their effects on classification and regression tasks.

 📊 Dataset

- Resort Hotel (H1): 40,060 records.
- City Hotel (H2): 79,330 records.
- Combined dataset: 119,390 records.
- Number of features: 31.
 Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

Algorithms & Models Used

The project uses the following machine learning models as diagnostic estimators to compare preprocessing strategies:

1. Logistic Regression
- Used for the booking cancellation classification task.
- Target variable: `IsCanceled`.
- Evaluated using Macro F1-score.

2. Ridge Regression
- Used for the Average Daily Rate (ADR) regression task.
- Target variable: `ADR`.
- Evaluated using Mean Absolute Error (MAE).

3. Unsupervised Learning Preparation
- Prepared numerical and categorical feature representations.
- Compared Euclidean distances and nearest-neighbor overlap.
- Prepared the data for future clustering analysis without fitting a clustering model in this phase.

 Data Preparation Techniques

The following techniques were implemented and compared:

- Exploratory Data Analysis (EDA).
- Missing Value Imputation.
- Outlier Detection and IQR-based Capping.
- One-Hot Encoding and Ordinal Encoding.
- StandardScaler and MinMaxScaler.
- RobustScaler (Independent Learning).
- Feature Engineering.
- Correlation and Redundancy Analysis.
- Pipeline and ColumnTransformer.
- GridSearchCV for preprocessing optimization.

 Project Scope

This phase focuses on data understanding, cleaning, transformation, feature engineering, and building reusable preprocessing workflows. The models are used to investigate preprocessing choices rather than to deliver final predictive solutions.

 Team Collaboration

All team members collaborated throughout the project. We worked together on the code, data analysis, experiments, testing, and reviewing the results. Tasks were completed through shared discussions and teamwork rather than completely separate individual assignments.

 Team Members

- Mahmoud Hussen Allobani
- Abdulrahman Abdullah Qawas
- Raneem Ibrahim Etoom

---

**Jordan University of Science and Technology**  
**Instructor:** Dr. Mostafa Z. Ali

DS230 – Machine Learning | Fall 2026/2027
