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

**Exploratory Data Analysis**

- Examined the distribution of the target variable to understand the representation of patients with and without heart disease.
- Created histograms with Kernel Density Estimation (KDE) curves to explore the distributions of five numerical features: age, resting blood pressure, serum cholesterol, maximum heart rate achieved, and ST depression ('oldpeak').
- Used Seaborn and Matplotlib to generate and arrange visualisations in a subplot grid.
- Inspected the distributions for skewness, spread, concentration of observations, and potential outliers.

**Skewness and Outlier Analysis**

- Calculated skewness for five numerical features using `scipy.stats.skew()`.
- Identified positive skewness in resting blood pressure (0.706), serum cholesterol (1.136), and ST depression (1.270).
- Identified negative skewness in age (-0.209) and maximum heart rate achieved (-0.537).
- Applied the IQR method to detect potential outliers:
  - Age: 0
  - Resting blood pressure: 9
  - Serum cholesterol: 5
  - Maximum heart rate achieved: 1
  - ST depression: 5
- Retained the flagged observations for further investigation.
