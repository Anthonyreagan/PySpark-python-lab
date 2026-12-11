# PySpark-python-lab
# Breast Cancer Analysis with PySpark

## Overview
This project explores the Breast Cancer Wisconsin Diagnostic dataset using PySpark and pandas. The goal is to understand the structure of the data, check the balance between malignant and benign diagnoses, and calculate summary statistics that could help oncologists identify patterns in clinical features.

## Dataset
- **File:** `breast_cancer.csv`
- **Records:** 569 patient samples
- **Target column:** `diagnosis` (`M` = malignant, `B` = benign)
- **Features:** measurements such as `radius_mean`, `texture_mean`, `perimeter_mean`, `symmetry_mean` and `fractal_dimension_mean`

## Tools Used
- Python
- PySpark (data loading, schema inspection, summary statistics)
- pandas and NumPy (calculations)
- Matplotlib (visualization)
- Jupyter Notebook in VS Code

## What the Notebook Does
1. Creates a Spark session named "Breast Cancer Analysis" and confirms it is running.
2. Loads the CSV into a PySpark DataFrame and converts it to a pandas DataFrame.
3. Displays the schema and first rows, and gets the number of rows and columns.
4. Selects the 50th row and reads its `radius_mean` value.
5. Counts malignant and benign diagnoses and calculates their difference.
6. Plots the relative frequency of each diagnosis as a bar chart.
7. Uses `describe()` for summary statistics and computes the difference between the maximum `fractal_dimension_mean` and the minimum `symmetry_mean`.
8. Calculates the product of the average radius, texture and perimeter for benign cases.
9. Calculates the average radius-to-perimeter ratio for malignant cases.
10. Stops the Spark session and verifies that it is closed.

## Key Results
| Measure | Result |
|---|---|
| Radius mean of the 50th row | 13.49 |
| Malignant minus benign count | -145 (212 malignant, 357 benign) |
| Relative frequency of malignant cases | 0.3726 |
| Range difference (fractal dimension max vs. symmetry min) | 0.0086 |
| Product of benign mean radius, texture and perimeter | 16990.72 |
| Mean radius-to-perimeter ratio (malignant) | 0.15 |

## Key Insight
The dataset is moderately imbalanced: about 63% of cases are benign and 37% are malignant. This should be considered before building any predictive model.

## How to Run
1. Install the requirements: `pip install pyspark pandas numpy matplotlib`
2. Install Java 17 or 21 (required by PySpark).
3. Place `breast_cancer.csv` in the same folder as the notebook.
4. Open the notebook and run all cells from top to bottom.

## Notes
- The Spark session is stopped in the last step.
- Author: [Your Name]
- Course: [Course / Module name]
