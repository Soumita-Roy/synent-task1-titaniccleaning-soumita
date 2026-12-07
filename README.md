# Task 1: Titanic Dataset Cleaning & Preprocessing

## Problem Statement
The raw Titanic dataset contains missing values, unstandardized column names, and incorrect data types that prevent accurate analysis or machine learning modeling. The goal of this project is to clean and preprocess the dataset into an analysis-ready format.

## Dataset Details
- **Source:** Titanic Dataset (Kaggle)
- **Original Size:** 891 rows, 12 columns
- **Cleaned Size:** 891 rows, 11 columns

## Approach
1. **Handled Missing Values:** Imputed missing `Age` values using the median (28) and `Embarked` values using the mode (`S`). Dropped the `Cabin` column because over 75% of its values were missing.
2. **Removed Duplicates:** Verified and removed duplicate entries to ensure data integrity.
3. **Converted Data Types:** Converted `Age` from float to integer and `Survived` from integer (`0`/`1`) to boolean (`True`/`False`).
4. **Renamed Columns:** Renamed `Pclass`, `SibSp`, and `Parch` to `Passenger_Class`, `Siblings_Spouses`, and `Parents_Children` for readability.

## Results
Produced a clean, zero-null dataset (`cleaned_titanic.csv`) ready for exploratory data analysis and predictive modeling.
# synent-task1-titaniccleaning-soumita
