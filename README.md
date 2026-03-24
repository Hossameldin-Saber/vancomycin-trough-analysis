# vancomycin-trough-analysis
Compares vancomycin trough levels between pharmacist-adjusted and physician-managed dosing in ICU patients. Covers the full analysis pipeline: data inspection, factor conversion, grouped descriptive statistics, normality testing (Shapiro-Wilk + histograms), and Welch's independent t-test. Emphasizes clinical interpretation beyond the p-value.
# Vancomycin Trough Analysis: Pharmacist vs Physician Dosing
# Author: Hossameldin Saber
# Description: A complete beginner-friendly R analysis walkthrough
#              demonstrating the full biostatistics workflow:
#              data inspection → descriptive stats → normality →
#              test selection → interpretation

# STEP 1: Generate the Dataset 

set.seed(42)

vancomycin_data <- data.frame(
  patient_id = 1:80,
  group = rep(c("Pharmacist", "Physician"), each = 40),
  trough = c(
    rnorm(40, mean = 15.2, sd = 3.1),   # Pharmacist group
    rnorm(40, mean = 12.8, sd = 5.4)    # Physician group
  ),
  age = c(
    round(rnorm(40, mean = 58, sd = 12)),
    round(rnorm(40, mean = 61, sd = 13))
  ),
  renal_impairment = c(
    sample(c("Yes", "No"), 40, replace = TRUE, prob = c(0.3, 0.7)),
    sample(c("Yes", "No"), 40, replace = TRUE, prob = c(0.4, 0.6))
  )
)


#  STEP 2: Inspect the Data 
# Always do this first — understand what you have before touching it

str(vancomycin_data)   # Variable types and structure
head(vancomycin_data)  # First 6 rows
dim(vancomycin_data)   # Rows x Columns


#  STEP 3: Fix Variable Types 
# Character variables used as categories must be converted to factors
# This ensures R treats them correctly in analysis functions

vancomycin_data$group <- as.factor(vancomycin_data$group)
vancomycin_data$renal_impairment <- as.factor(vancomycin_data$renal_impairment)

# Confirm the change
str(vancomycin_data)


#  STEP 4: Descriptive Statistics by Group 
# Never summarize the whole dataset — always summarize by group
# Report: n, mean, SD, median, min, max

library(dplyr)

vancomycin_data %>%
  group_by(group) %>%
  summarise(
    n      = n(),
    mean   = round(mean(trough), 2),
    sd     = round(sd(trough), 2),
    median = round(median(trough), 2),
    min    = round(min(trough), 2),
    max    = round(max(trough), 2)
  )

#  CLINICAL NOTE 
# Look beyond the means. The SD tells you about consistency:
# Pharmacist SD = 2.64 → tightly controlled levels
# Physician SD  = 5.92 → erratic, unpredictable levels
# This difference is clinically critical for a narrow
# therapeutic index drug like vancomycin (target: 10-20 mg/L)


#  STEP 5: Check Normality 
# Before choosing a test, verify distributional assumptions
# Rule: p > 0.05 = no evidence against normality → use parametric test
#       p < 0.05 = normality violated → use non-parametric alternative

# Shapiro-Wilk Test (best for n < 50 per group)
shapiro.test(vancomycin_data$trough[vancomycin_data$group == "Pharmacist"])
shapiro.test(vancomycin_data$trough[vancomycin_data$group == "Physician"])

# Visual Check — Histograms
par(mfrow = c(1, 2))  # Display plots side by side

hist(vancomycin_data$trough[vancomycin_data$group == "Pharmacist"],
     main = "Pharmacist Group",
     xlab = "Trough Level (mg/L)",
     col  = "steelblue",
     border = "white")

hist(vancomycin_data$trough[vancomycin_data$group == "Physician"],
     main = "Physician Group",
     xlab = "Trough Level (mg/L)",
     col  = "tomato",
     border = "white")

par(mfrow = c(1, 1))  # Reset plot layout

# ── DECISION ───────────────────────────────────────────────
# Pharmacist: W = 0.96, p = 0.17 → Normal ✅
# Physician:  W = 0.96, p = 0.20 → Normal ✅
# Both groups approximately normal → proceed with independent t-test


# ── STEP 6: Run the Statistical Test ────────────────────────
# Two independent groups + continuous outcome + normal distribution
# → Welch's Independent t-test (var.equal = FALSE is the safer default
#    as it does not assume equal variance between groups)

result <- t.test(trough ~ group,
                 data      = vancomycin_data,
                 var.equal = FALSE)

print(result)


#  STEP 7: Interpret the Output 
# Report format for a thesis or paper:
#
# "A Welch's independent t-test showed no statistically significant
#  difference in vancomycin trough levels between the pharmacist-adjusted
#  group (mean = 15.4 mg/L, SD = 2.64) and the physician-managed group
#  (mean = 14.9 mg/L, SD = 5.92), t(53.9) = 0.47, p = 0.64.
#  The 95% CI for the difference ranged from -1.58 to 2.53 mg/L,
#  indicating that the true difference is unlikely to exceed 2.5 mg/L
#  in either direction."


#  STEP 8: Go Beyond the P-value 
# p = 0.64 → means are not significantly different. But:
#
# Physician group range: 1.93 – 25.2 mg/L
#   → 1.93 mg/L = subtherapeutic → treatment failure risk
#   → 25.2 mg/L = toxic → nephrotoxicity risk
#
# Pharmacist group range: 9.84 – 19.5 mg/L
#   → All values within or near therapeutic range
#
# CONCLUSION: Despite similar means, pharmacist-adjusted dosing
# produces significantly more consistent and safer vancomycin
# levels. The clinical recommendation is clear even when the
# p-value is not significant.
#
# KEY LESSON: Statistical significance ≠ Clinical significance.
#             Always read the SD, CI, and range — not just p.


# End of Script
