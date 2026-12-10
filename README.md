# Advertising Sales Prediction using Linear Regression

## Project Overview
This project analyzes the relationship between advertising expenditure and product sales using TV, Radio, and Newspaper advertising channels.

The main objective is to identify the best advertising channel and predict sales using Simple Linear Regression.

## Problem Statement
A company spends money on three advertising channels:
- TV
- Radio
- Newspaper

The marketing team wants to understand how advertising expenditure influences sales and predict sales when 50 units are spent on the best advertising channel.

## Dataset Information
The dataset contains 200 records and 5 columns.

| Column | Description |
|---|---|
| No | Record number |
| TV | TV advertising expenditure |
| Radio | Radio advertising expenditure |
| Newspaper | Newspaper advertising expenditure |
| Sales | Product sales |

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow
1. Imported the dataset.
2. Performed Exploratory Data Analysis (EDA).
3. Checked dataset shape and statistical information.
4. Analyzed correlation between advertising channels and sales.
5. Identified TV as the best advertising channel based on correlation.
6. Split the data into 80% training and 20% testing sets.
7. Built a Simple Linear Regression model.
8. Evaluated model performance.
9. Predicted sales for 50 units of TV advertising expenditure.

## Regression Equation
Sales = 0.04699 × TV + 7.06882

## Model Evaluation

| Metric | Result |
|---|---:|
| R² Score | 0.6061 |
| MSE | 13.8862 |
| MAE | 3.1000 |

## Prediction
For TV advertising expenditure of 50 units, the predicted sales are approximately **9.42 units**.

## Conclusion
TV advertising showed the strongest relationship with sales among the three advertising channels in this analysis.

A Simple Linear Regression model was developed to predict sales using TV advertising expenditure.
