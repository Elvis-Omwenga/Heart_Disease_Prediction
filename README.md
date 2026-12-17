# Heart_Disease_Prediction
1. Predicting heart disease using clinical and medical data through exploratory data analysis and machine learning classification models.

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

**2. Classification I: Benchmark Scikit-learn Models**

**Model Selection and Training**
- Built two baseline classification models: Logistic Regression and Decision Tree.
- Applied stratified 10-fold cross-validation to train and evaluate both models.

**Evaluation Metrics**
Evaluated model performance using five metrics:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

**Cross-Validation Results**

| Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Accuracy | 0.835 | 0.689 |
| Precision | 0.844 | 0.665 |
| Recall | 0.791 | 0.676 |
| F1-score | 0.814 | 0.664 |
| ROC-AUC | 0.906 | 0.688 |

*Values represent the mean scores across the 10 folds.*

**Visualisation**
- Extracted individual metric scores from each cross-validation fold.
- Used boxplots to compare the distributions of the five evaluation metrics for both models.
- Examined the median scores, variability, and potential outliers across folds.

**Interpretation**
- Logistic Regression outperformed Decision Tree across all five evaluation metrics.
- Logistic Regression demonstrated more consistent performance across the cross-validation folds.
- Decision Tree exhibited greater variability, suggesting sensitivity to different training and validation splits.
- Logistic Regression achieved higher precision than recall, while Decision Tree had slightly higher recall than precision.
- The results indicate a better overall balance of classification performance with Logistic Regression.

**Conclusion**
Logistic Regression was the stronger baseline classifier, achieving an average accuracy of **83.5%** and ROC-AUC of **0.906**, compared with **68.9%** and **0.688**, respectively, for Decision Tree.
