# Gold Recovery

## Project Overview

This project simulates the gold recovery process from ore and evaluates model predictions for gold recovery metrics.

The notebook analyzes training, test, and full datasets to:
- verify data quality and feature availability,
- calculate recovery metrics using a physics-based formula,
- inspect missing values and data consistency,
- compare training and test distributions,
- engineer features for total concentration at different processing stages,
- train and evaluate regression models using a custom sMAPE metric.

## Data

Expected datasets:
- `/datasets/gold_recovery_train.csv`
- `/datasets/gold_recovery_test.csv`
- `/datasets/gold_recovery_full.csv`

The training set contains all features and target columns. The test set simulates production conditions and is missing later-stage features as well as target values. The full dataset provides missing columns for the test index to support further analysis.

## Recovery Calculation

The notebook implements the gold recovery formula:

recovery = C * (F - T) / F / (C - T) * 100

where:
- `C` is gold share in concentrate,
- `F` is gold share in feed,
- `T` is gold share in tails.

This is validated by comparing the calculated recovery against the provided target columns, yielding a near-zero MAE.

## Data Processing

Key steps:
- compare training and test columns,
- fill missing values with forward fill (`ffill`) appropriate for time-series process data,
- drop rows missing target recovery values,
- create total concentration features combining Au, Ag, and Pb at each process stage,
- remove rows with invalid total concentrations outside the 0-100% range.

## Exploratory Analysis

The notebook visualizes:
- gold, silver, and lead concentration distributions across feed, rougher concentrate, primary cleaner, and final concentrate stages,
- feed particle size distributions for training and test sets,
- total concentration histograms and pattern checks for expected enrichment across stages.

## Modeling and Evaluation

Models evaluated in the notebook include:
- `LinearRegression`
- `DecisionTreeRegressor`
- `RandomForestRegressor`

A custom scoring function (`final_smape`) combines rougher and final recovery errors into a weighted sMAPE metric.

Model findings:
- Linear Regression achieved the best cross-validation performance,
- Final evaluation on the test set produced a sMAPE of about `9.78`, indicating reasonable prediction accuracy given the dataset.

## Conclusion

The notebook concludes that a simpler `LinearRegression` model is the best choice for this dataset, offering interpretable predictions and stable performance for gold recovery forecasting.