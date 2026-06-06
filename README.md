# Diamond Price Prediction Model

## Project Overview
This project focuses on predicting the continuous price of diamonds based on physical attributes and quality metrics. Utilizing a dataset of over 53,000 unique records, this regression task highlights advanced data cleaning techniques, the identification of confounding variables, and the implementation of One-Hot Encoding for categorical data.

## Technology Stack
* Language: Python
* Data Manipulation: Pandas
* Data Visualization: Matplotlib, Seaborn
* Machine Learning: Scikit-Learn (RandomForestRegressor)

## Methodology & Key Findings
* Advanced Data Cleaning: Engineered filters to identify and permanently drop corrupted records containing physically impossible 0mm dimensions.
* Statistical Correlation: Proved mathematically that carat weight acts as the primary driver of price (Pearson correlation coefficient of ~0.92).
* Variable Analysis: Visualized a confounding variable trap, demonstrating that lower-quality "Fair" cuts average a higher price solely because they possess a significantly higher average carat weight than "Ideal" cuts.
* Predictive Modeling: Trained a Random Forest Regressor, achieving an R-squared accuracy score of 98.17% with a Mean Absolute Error of $275.

## Execution Instructions
Ensure the required dependencies are installed in your local Python environment before executing the notebook:
`pip install pandas matplotlib seaborn scikit-learn`