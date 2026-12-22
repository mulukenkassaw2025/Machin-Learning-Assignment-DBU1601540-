STEP 1: DATA PREPROCESSING
1.1 Reading and Saving the Dataset
Explanation
The diabetes dataset was obtained from the provided URL using Python. The Pandas library was used to read the dataset and save it locally as a CSV file. This ensured that the dataset was available for subsequent analysis and preprocessing steps.
Code
 
1.2 Loading the Dataset
Explanation
The saved dataset was loaded into memory using the Pandas library. The first five observations were displayed using the head() function to examine the dataset's structure, column names, and sample values.
Code
 
1.3 Dataset Inspection
Explanation
The dataset was inspected to determine its dimensions, variable names, data types, and statistical characteristics. This step provided an overview of the dataset and helped identify potential data quality issues before preprocessing.
Code
 
Result
The initial dataset contained the following characteristics:
•	Number of observations: 403
•	Number of original variables: 19
•	Dataset dimensions: 403 × 19
The inspection provided an overview of the dataset's structure and statistical properties.
 

1.4 Handling Missing Values
Explanation
Missing values were identified and examined using Pandas. The initial dataset contained 575 missing values across several variables. To improve data quality and prepare the dataset for analysis, an imputation strategy was applied.
Missing numerical values were replaced with the median of their respective columns, while missing categorical values were replaced with the mode. The median was used for numerical variables because it is less sensitive to extreme values, whereas the mode was used for categorical variables because it represents the most frequently occurring category.



Code
  
Result
A total of 575 missing values were identified in the original dataset. The missing values were handled using median imputation for numerical variables and mode imputation for categorical variables.
1.5 Separating Features and Target Variables
Explanation
After handling missing values, the dataset was divided into independent variables (features) and dependent variables (targets) to prepare it for machine learning.
Two predictive tasks were defined:
1. Regression Task
For regression, the glyhb variable, representing Glycosylated Hemoglobin (GlyHb) concentration, was selected as the target variable. The objective of the regression model is to predict the numerical GlyHb concentration based on the available features.
2. Classification Task
For classification, a binary target variable was created using a GlyHb threshold of 6.5%. Observations with GlyHb values greater than or equal to 6.5% were classified as diabetic (1), while observations with values below 6.5% were classified as non-diabetic (0).
The identifier column was excluded from the feature set because it serves only to identify observations and does not represent a meaningful predictive characteristic.
Code
 
Result
The dataset was prepared for two machine learning tasks:
•	Regression target: glyhb, used to predict continuous GlyHb concentration.
•	Classification target: A binary diabetes indicator based on the 6.5% GlyHb threshold.
•	Feature set: Independent variables excluding the identifier column and the relevant target variable.
The resulting feature and target variables were ready for subsequent model development and evaluation.


