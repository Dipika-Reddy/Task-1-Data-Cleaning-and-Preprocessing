%%writefile README.md
# Task 1 - Data Cleaning & Preprocessing

## AI & ML Internship - Elevate Labs

**Author:** R. Dipika Reddy

## Objective

To clean and preprocess the Titanic dataset and prepare
it for machine learning applications.

## Dataset

[Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Implementation

1. Dataset loading and exploration.
2. Missing value identification and visualization.
3. Duplicate record detection.
4. Removal of unnecessary features.
5. Median and mode imputation.
6. Binary encoding and one-hot encoding.
7. Outlier detection and removal using IQR.
8. Standardization and normalization using Pandas.
9. Target variable distribution analysis.
10. Correlation analysis.
11. Data validation and export.

## Results

| Metric | Before | After |
|---|---:|---:|
| Records | 891 | 721 |
| Columns | 12 | 10 |
| Missing Values | 866 | 0 |
| Categorical Columns | 5 | 0 |

- Potential outliers removed: 170
- Percentage of records removed: 19.08%
- Standardization and normalization were implemented
  using mathematical formulas without Scikit-learn.

## Visualizations

### Missing Values Before Cleaning

![Before Cleaning](screenshots/missing_values_before.png)

### Missing Values After Cleaning

![After Cleaning](screenshots/missing_values_after.png)

### Outlier Removal Comparison

![Outliers](screenshots/outlier_comparison.png)

### Feature Scaling Comparison

![Scaling](screenshots/feature_scaling.png)

### Survival Distribution

![Survival](screenshots/survival_distribution.png)

### Correlation Heatmap

![Correlation](screenshots/correlation_heatmap.png)

## Output Files

- cleaned_titanic.csv
- standardized_titanic.csv
- normalized_titanic.csv

## How to Run

1. Clone or download this repository.
2. Install dependencies using:
   pip install -r requirements.txt
3. Launch Jupyter Notebook using:
   jupyter notebook
4. Open Preprocessing.ipynb and run all cells.

## Learning Outcomes

- Data cleaning and exploration.
- Missing value handling.
- Categorical feature encoding.
- Outlier detection and removal.
- Feature scaling.
- Data visualization.

## Conclusion

The Titanic dataset was cleaned and preprocessed
successfully using Python and its data analysis libraries.

The resulting datasets contain numerical features with
no missing values and are suitable for further analysis.

Outlier removal was performed for demonstration.
In real-world ML applications, genuine observations
should be carefully evaluated before removal, and
preprocessing should be fitted on training data only.
