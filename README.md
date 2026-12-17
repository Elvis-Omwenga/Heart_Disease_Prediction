# Heart_Disease_Prediction
Predicting heart disease using clinical and medical data through exploratory data analysis and machine learning classification models.

Using the UCI Cleveland Heart Disease dataset, this project aims to predict the presence of heart disease based on patients' clinical and medical attributes.
- Imported the Heart Disease dataset using Python and ucimlrepo.
- Extracted the features and target variables.
- Combined the features and target into a single pandas DataFrame.
- Inspected the dataset structure, dimensions, and data types.
- Converted the original target variable into a binary classification variable:
  - 0: No heart disease.
  - 1:  Presence of heart disease

**Tools**

Python, Pandas, NumPy, ucimlrepo.

**Missing value inspection and handling them appropriately**

Inspected the dataset for missing observations using Pandas. Identified 4 missing values in ca and 2 in thal. Used Scikit-learn's SimpleImputer with the most frequent strategy to handle the missing categorical values.
