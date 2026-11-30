# Assumptions & Diagnostics in Biostatistics

When performing statistical tests (such as **t-tests, ANOVA, or linear regression**), we need to check certain assumptions to ensure that our results are reliable.

There are three important things to check:

1. Normality of residuals
2. Homogeneity of variance
3. Outliers and influential observations

---

## 1. Normality of Residuals

### Meaning

The residuals (errors) should be approximately normally distributed.

A **residual** is the difference between the observed value and the predicted value.

**Formula:**

Residual = Observed - Predicted

### Example

Imagine we predict a patient's blood pressure to be 120 mmHg, but the actual measurement is 130 mmHg.

Residual = 130 - 120 = 10

The residual is **+10**.

### How do we check normality?

- **Histogram:** Should look approximately bell-shaped.
- **Q-Q plot:** Points should lie approximately along a straight diagonal line.
- **Shapiro-Wilk test:**
  - p-value > 0.05 → No significant evidence against normality.
  - p-value ≤ 0.05 → Evidence that normality is violated.

### Why is it important?

Normality helps ensure that statistical tests such as the **t-test and ANOVA** produce reliable p-values, especially with small samples.

---

## 2. Homogeneity of Variance (Homoscedasticity)

### Meaning

Different groups should have approximately equal variances.

In simple words: **The spread of the data should be similar across groups.**

### How do we check it?

Using residual plots:

- **Random scatter around zero:** Homogeneity of variance is likely satisfied.
- **Funnel-shaped pattern:** Variance increases or decreases (heteroscedasticity).
- **Curved pattern:** Possible non-linearity or model misspecification.

### Additional statistical tests

- **Breusch-Pagan test:** Commonly used in regression.
- **Levene's test:** Commonly used to compare group variances.
- **White test:** Used to detect heteroscedasticity in regression.

### Interpretation

- p-value > 0.05 → No significant evidence of unequal variance.
- p-value ≤ 0.05 → Evidence of unequal variance.

---

## 3. Outliers and Influential Observations

### What does it mean?

**Outliers** are observations that differ substantially from the general pattern of the data.

**Influential observations** are those that can substantially change the estimated model.

### How do we detect them?

Common diagnostic methods include:

- **Boxplots:** Help identify unusually high or low observations.
- **Standardized residuals:** Identify observations with unusually large residuals.
- **Cook's distance:** Identifies observations that have a substantial influence on regression estimates.
- **Leverage values:** Identify observations with unusual combinations of predictor values.

### Why is it important?

Outliers and influential observations can:

- Distort the estimated regression coefficients.
- Increase or decrease standard errors.
- Affect p-values and confidence intervals.
- Lead to misleading statistical conclusions.

**Important:** Outliers should not automatically be removed. First, investigate whether they result from data-entry errors, measurement errors, or genuine biological variation.

---

## Quick Summary

| Assumption | What to check | Common methods |
|---|---|---|
| Normality | Residuals are approximately normally distributed | Histogram, Q-Q plot, Shapiro-Wilk test |
| Homogeneity of variance | Variances are approximately equal | Residual plot, Levene's test, Breusch-Pagan test, White test |
| Outliers and influence | Unusual or influential observations | Boxplot, standardized residuals, Cook's distance, leverage |

### Key Takeaway

Before interpreting the results of a statistical test, always check the relevant assumptions.

This helps ensure that your **p-values, confidence intervals, and statistical conclusions are reliable**.
