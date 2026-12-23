# Bacterial Growth Curve Modelling

## Project Overview

This project investigates bacterial growth patterns using a fictional dataset containing OD600 measurements collected every 30 minutes over a 24-hour period.

The dataset includes three experimental conditions with three replicates per condition. A modified logistic growth model is used to estimate bacterial growth parameters and examine differences between conditions.

## Objectives

- Inspect and prepare bacterial growth data.
- Calculate mean OD600 values across replicates.
- Generate linear and logarithmic growth curves.
- Fit a modified logistic growth model.
- Estimate growth rate, carrying capacity and lag time.
- Calculate parameter uncertainty using standard errors or bootstrap resampling.
- Evaluate model performance using R², RMSE and residual analysis.
- Validate predictions using a held-out replicate.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn

## Dataset Description

The fictional dataset contains:

- Three experimental conditions.
- Three replicates per condition.
- OD600 measurements at 30-minute intervals.
- A total observation period of 24 hours.

## Project Workflow

1. Load and inspect the growth dataset.
2. Check missing values and invalid measurements.
3. Organise observations by condition, replicate and time.
4. Calculate mean OD600 and standard deviation.
5. Generate linear growth curves.
6. Generate logarithmic growth curves.
7. Fit the modified logistic growth model.
8. Estimate growth rate, carrying capacity and lag time.
9. Calculate uncertainty using standard errors or bootstrap resampling.
10. Evaluate the fitted curves using R², RMSE and residuals.
11. Compare predictions against a held-out replicate.

## Model

The logistic growth model is represented by:

\[
OD(t)=\frac{K}{1+\exp[-r(t-t_0)]}
\]

Where:

- \(K\) is the carrying capacity.
- \(r\) is the growth-rate parameter.
- \(t_0\) is the midpoint of the fitted growth curve.
- \(OD(t)\) is the predicted optical density.

Lag time is estimated separately using a consistent interpretation of the fitted curve.

## Expected Outcome

Mean growth curves, fitted logistic models, estimated growth parameters, uncertainty estimates, residual plots and held-out replicate validation results.

## Author
M. Ayshwarya
