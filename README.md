# Cassava Yield Data Analysis and Predictive Modeling

## Table of Contents
1. [Project Overview](#project-overview)  
2. [Dataset](#dataset)  
3. [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)  
   - 3.1 [Variable Distributions](#variable-distributions)  
   - 3.2 [Missing Values and Outliers](#missing-values-and-outliers)  
4. [Relationship Analysis](#relationship-analysis)  
   - 4.1 [Continuous vs Continuous](#continuous-vs-continuous)  
   - 4.2 [Continuous vs Categorical](#continuous-vs-categorical)  
   - 4.3 [Categorical vs Categorical](#categorical-vs-categorical)  
5. [Effect of Experimental Factors](#effect-of-experimental-factors)  
   - 5.1 [Fertilizer Application](#fertilizer-application)  
   - 5.2 [Tillage Method](#tillage-method)  
6. [Association Mining](#association-mining)  
7. [Predictive Modeling](#predictive-modeling)  
8. [Conclusion](#conclusion)  

---

## Project Overview
This project analyzes cassava yield data to investigate factors influencing yield and to develop a predictive model for the number of plants harvested. It aims to provide insights for farmers and policymakers.  

---

## Dataset
- **Source:** `Cassava_Yield_Data.xlsx`  
- **Sheets:** `Cassava Data`, `Data Description`, `QUESTIONS`  
- **Observations:** 115 rows  
- **Variables:** 20 (6 categorical, 14 numeric)  
- **Missing Data:** None  

---

## Exploratory Data Analysis (EDA)

### Variable Distributions
- **Categorical:** Sesn, locn, block, rep, tillage, ferT  
- **Numeric (Right-Skewed):** No_bigtubers, Weigh_bigtubers, No_mediumtubers, Weight_mediumtubers, No_smalltubers, Weight_smalltubers, Totaltuberno, AV_tubers_Plant, Total_tubweight, TotalWeightperhectare, TotalTuberperHectare  
- **Near-Normal:** Plants_harvested  
- **Constant:** plotsize, HEC  

### Missing Values and Outliers
- All categorical variables are valid with no rare categories.  
- Numeric outliers were identified and capped using the IQR method.  

---

## Relationship Analysis

### Continuous vs Continuous
- Pearson correlation and scatter plots used.  
- Most numeric variables show expected relationships in yield data.  

### Continuous vs Categorical
- ANOVA tests and boxplots were used to study effects of categorical factors on numeric outcomes.  

### Categorical vs Categorical
- Chi-square tests and heatmaps analyzed interactions between categorical variables.  

---

## Effect of Experimental Factors

### Fertilizer Application
- ANOVA results indicate **no significant effect** on `TotalWeightperhectare` or `TotalTuberperHectare`.  

### Tillage Method
- ANOVA results indicate **no significant effect** on total weight or number of tubers.  

---

## Association Mining
- Apriori algorithm used to detect associations between fertilizer types across seasons.  
- Result: No significant associations found; fertilizer use is relatively uniform.  

---

## Predictive Modeling
- **Target Variable:** Plants_harvested  
- **Method:** Linear Regression  
- **Performance:**  
  - RMSE: 1.01  
  - R²: 0.977  
- **Key Predictors:** Plot size (positive), medium and small tuber weights (negative), tuber counts (positive).  
- Residual analysis confirms good model fit.  

---

## Conclusion
- Fertilizer type and tillage method do not significantly affect cassava yield.  
- Plot size and tuber characteristics are the primary drivers of `Plants_harvested`.  
- The predictive model is highly accurate and can inform farm planning and policy decisions.  
