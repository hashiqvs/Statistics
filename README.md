#  House Price Analysis and Outlier Detection

##  Project Overview

This project performs **Exploratory Data Analysis (EDA)** and **Outlier Detection** on the Bangalore House Price dataset. The primary objective is to analyze the **Price Per Square Feet** feature, identify and remove outliers using different statistical techniques, evaluate their effectiveness, and study the distribution and relationships among numerical variables.

This project demonstrates practical skills in **Python**, **Data Analysis**, **Data Visualization**, and **Statistical Outlier Detection**, making it a valuable addition to a Data Analytics or Machine Learning portfolio.

---

##  Objectives

* Perform basic Exploratory Data Analysis (EDA).
* Detect and remove outliers using multiple statistical methods.
* Compare different outlier detection techniques.
* Analyze the distribution of Price Per Square Feet.
* Apply transformations to improve normality.
* Measure skewness and kurtosis before and after transformation.
* Analyze correlations between numerical features.
* Visualize relationships using scatter plots and heatmaps.

---

##  Dataset

**Dataset:** Bangalore House Price Dataset

The dataset contains information about residential properties in Bangalore, including:

* Area (Square Feet)
* Number of Bedrooms (BHK)
* Bathrooms
* Price
* Price Per Square Feet
* Other property-related attributes

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Jupyter Notebook

---

##  Exploratory Data Analysis (EDA)

The following analyses were performed:

* Dataset overview
* Shape and dimensions
* Data types
* Missing value analysis
* Duplicate value detection
* Statistical summary
* Distribution of Price Per Square Feet

---

##  Outlier Detection Methods

Four different statistical techniques were implemented:

### 1. Mean and Standard Deviation

* Uses the 3σ (Three Sigma) rule.
* Removes observations lying beyond three standard deviations from the mean.

---

### 2. Percentile Method

* Removes extremely low and high values.
* Uses the 1st and 99th percentiles as thresholds.

---

### 3. Interquartile Range (IQR)

* Calculates:

  * Q1 (25th Percentile)
  * Q3 (75th Percentile)
* Computes IQR = Q3 − Q1
* Removes values outside:

```
Q1 − 1.5 × IQR
Q3 + 1.5 × IQR
```

---

### 4. Z-Score Method

* Standardizes data using Z-score.
* Removes observations with:

```
|Z| > 3
```

---

##  Data Visualization

The project includes several visualizations:

* Histogram
* KDE Plot
* Box Plot
* Heatmap
* Scatter Plot
* Pair Plot

These visualizations help understand data distribution, identify outliers, and analyze relationships between variables.

---

##  Normality Analysis

To evaluate whether the data follows a normal distribution:

* Histogram plotted before transformation
* Skewness calculated
* Kurtosis calculated
* Log Transformation applied
* Histogram plotted after transformation
* Skewness and Kurtosis recalculated

The transformation significantly improves the distribution by reducing positive skewness.

---

##  Correlation Analysis

Correlation between all numerical features was calculated using Pearson Correlation.

A heatmap was generated to visualize:

* Strong positive correlations
* Weak correlations
* Negative correlations

Scatter plots were also used to study relationships between variables such as:

* Total Square Feet vs Price Per Sqft
* Price vs Price Per Sqft

---

##  Project Structure

```
House-Price-Outlier-Detection/
│
├── house_price.csv
├── House_Price_Analysis.ipynb
├── README.md
└── images/
```

---

##  Output Visualizations

The notebook generates:

* Distribution Plot
* Box Plot Comparison
* Heatmap
* Scatter Plot
* Pair Plot
* Histogram Before Transformation
* Histogram After Transformation

---

##  Key Findings

* The dataset contains several extreme values in the Price Per Square Feet column.
* Multiple statistical methods successfully identified outliers.
* The **Interquartile Range (IQR)** method produced the most balanced and reliable results.
* Price Per Square Feet exhibited positive skewness.
* Log transformation improved the data distribution by reducing skewness and kurtosis.
* Correlation analysis revealed meaningful relationships among numerical variables.

---

##  Conclusion

This project demonstrates a complete workflow for statistical data preprocessing and exploratory data analysis. By comparing multiple outlier detection techniques, it highlights the strengths of the **IQR method** for skewed real-world datasets like house prices.

The notebook also illustrates how transformations improve data normality and how visualization techniques support better understanding of data patterns.

---

##  Author

**Hashiq V S**

Aspiring Data Analyst | Machine Learning Enthusiast

### Skills

* Python
* SQL
* Power BI
* Excel
* Machine Learning
* Data Analysis
* Data Visualization

---

