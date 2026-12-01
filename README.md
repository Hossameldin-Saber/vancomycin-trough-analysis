# Vancomycin Trough Analysis: Pharmacist vs. Physician Dosing

## Question
In a simulated example, how do vancomycin trough levels compare between pharmacist-adjusted and physician-managed dosing groups?

## Method
The R script generates synthetic records with `set.seed(42)`, summarizes trough values by group, checks normality with Shapiro-Wilk tests and histograms, and runs Welch's independent-samples t-test.

## Result
The script includes an analysis, but its numeric output has not been independently validated and should be rerun in R before reporting. Results are illustrative only.

## Chart
The R script generates group histograms, but no rendered plot image is stored in the repository.

## Data note
All records are generated synthetic data, not patient data. Results do not support clinical or dosing decisions.
