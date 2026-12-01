# Vancomycin Trough Analysis: Pharmacist vs. Physician Dosing

## Question
In a simulated example, how do vancomycin trough levels compare between pharmacist-adjusted and physician-managed dosing groups?

## Method
An R script generates 80 synthetic records (40 per group) using `set.seed(42)`, summarizes trough values by group, checks normality with Shapiro-Wilk tests and histograms, and runs Welch's independent-samples t-test.

## Result
In the seeded run, mean trough was 15.08 mg/L (SD 3.79) for the pharmacist group and 13.23 mg/L (SD 4.95) for the physician group. Welch's test: t(73.05) = 1.87, p = 0.065; 95% CI for the mean difference = -0.12 to 3.81 mg/L. This is not statistically significant at 0.05.

One group's Shapiro-Wilk test is below 0.05 (p ≈ 0.032), so interpret the t-test cautiously. The generated values include a negative trough, which is not clinically plausible, showing this is a teaching simulation rather than a clinical dataset.

## Chart
The R script generates group histograms, but no rendered plot image is stored in the repository.

## Data note
All records are generated synthetic data, not patient data. Results are illustrative only and do not support clinical or dosing decisions.
