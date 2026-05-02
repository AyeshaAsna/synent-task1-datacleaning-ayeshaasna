# synent-task1-datacleaning-ayeshaasna
Data cleaning on Titanic dataset including handling missing values, duplicates, and formatting columns. Outputs a cleaned dataset and report.
# Task 1: Data Cleaning (Titanic Dataset)

## Problem Statement
Clean and preprocess the Titanic dataset by handling missing values, duplicates, and formatting inconsistencies.

## Dataset
- Titanic dataset (CSV)
- Contains passenger details such as age, fare, class, etc.

## Approach
- Removed duplicate rows
- Handled missing values:
  - Numerical → median
  - Categorical → mode
- Converted data types
- Renamed columns to snake_case

## Results
- Cleaned dataset saved
- Missing values handled
- Report generated

## How to Run
```bash
python task1.py
