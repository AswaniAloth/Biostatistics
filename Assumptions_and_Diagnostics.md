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

## 4. Independence of Observations

### Meaning

Independence of observations means that each observation or measurement should be independent of the others.

In simple words: **One participant's measurement should not influence another participant's measurement.**

### Example

Imagine a study investigating the effect of a new medication on blood pressure in 100 patients.

- Each patient should contribute an independent observation.
- One patient's blood pressure should not affect another patient's blood pressure.
- If all 100 patients are different individuals, independence may be reasonable.

**Example of violation:**

If we measure the blood pressure of the same 20 patients before and after treatment, the measurements are related because they come from the same individuals.

Therefore, the observations are not independent.

### How do we check independence?

- **Study design:** Check whether participants or experimental units are independent.
- **Data collection:** Identify repeated measurements or clustered observations.
- **Residual plots:** Look for patterns over time or across the order of observations.
- **Durbin-Watson test:** Commonly used to detect autocorrelation in regression residuals.

### Interpretation of the Durbin-Watson Test

The Durbin-Watson statistic ranges approximately from 0 to 4.

- Value around 2 → No evidence of first-order autocorrelation.
- Value below 2 → Possible positive autocorrelation.
- Value above 2 → Possible negative autocorrelation.

### Why is it important?

Violation of independence can:

- Lead to incorrect standard errors.
- Produce misleading p-values.
- Increase the risk of false-positive results.
- Lead to incorrect confidence intervals.
- Make statistical conclusions unreliable.

### What do we do if independence is violated?

Depending on the study design, we can use:

- **Paired t-test:** For two related measurements, such as before-and-after measurements.
- **Repeated-measures ANOVA:** For multiple measurements from the same participants.
- **Mixed-effects models:** For repeated or clustered observations.
- **Generalized Estimating Equations (GEE):** For correlated observations.

### Key Takeaway

Independence means that observations should not be statistically dependent on one another.

Always consider the study design before choosing a statistical test.

**Important:** Repeated measurements from the same participant are not independent and require an appropriate statistical method.


## 5. Linearity (Linear Relationship)

### Meaning

Linearity means that the relationship between the independent variable (predictor) and the dependent variable (outcome) should be approximately linear in a linear regression model.

In simple words: **As the independent variable changes, the dependent variable should change in an approximately straight-line pattern.**

### Example

Imagine we want to investigate the relationship between age and blood pressure.

- As age increases, blood pressure tends to increase.
- If the relationship follows an approximately straight-line pattern, the linearity assumption may be satisfied.

**Example of violation:**

If blood pressure increases with age initially but then levels off, the relationship may be curved rather than linear.

### How do we check linearity?

- **Scatter plot:** The relationship between the predictor and outcome should show an approximately straight-line pattern.
- **Residuals vs. fitted values plot:** Residuals should be randomly scattered around zero without a clear curved pattern.
- **Partial residual plots:** Help assess the relationship between individual predictors and the outcome in multiple regression.

### Interpretation of Residual Plots

- **Random scatter around zero:** Linearity is likely satisfied.
- **Curved pattern:** Possible violation of linearity.
- **Systematic pattern:** May indicate model misspecification.

### Why is it important?

Violation of linearity can:

- Produce inaccurate regression coefficients.
- Lead to incorrect predictions.
- Affect p-values and confidence intervals.
- Result in misleading conclusions about relationships between variables.

### What do we do if linearity is violated?

Depending on the data and research question, we can use:

- **Data transformation:** Apply logarithmic or other appropriate transformations.
- **Polynomial regression:** Include squared or higher-order terms.
- **Spline regression:** Model more flexible, potentially nonlinear relationships.
- **Nonlinear regression:** Use a model that directly represents the nonlinear relationship.

### Key Takeaway

Linearity means that the relationship between predictors and the outcome should be approximately linear on the model's specified scale.

**Important:** Linearity is an important assumption of linear regression. It does not mean that the data themselves must follow a straight line perfectly.

## 6. Multicollinearity

### Meaning

Multicollinearity occurs when two or more independent variables (predictors) in a multiple linear regression model are highly correlated with each other.

In simple words: **Two or more predictors provide similar or overlapping information about the outcome.**

### Example

Imagine we want to predict blood pressure using:

- Age
- Weight
- Height
- Body Mass Index (BMI)

If we include both weight and BMI in the same regression model, they may be highly correlated.

This can create multicollinearity.

### How do we check multicollinearity?

- **Correlation matrix:** Identifies highly correlated independent variables.
- **Variance Inflation Factor (VIF):** Measures how much the variance of a regression coefficient is increased because of multicollinearity.
- **Tolerance:** The inverse of VIF.

### Interpretation of VIF

| VIF value | Interpretation |
|---|---|
| VIF = 1 | No multicollinearity |
| VIF between 1 and 5 | Usually acceptable |
| VIF > 5 | Possible problematic multicollinearity |
| VIF > 10 | Often considered serious multicollinearity |

**Tolerance = 1 / VIF**

- Tolerance below 0.2 → Possible multicollinearity.
- Tolerance below 0.1 → Often indicates serious multicollinearity.

### Why is it important?

Multicollinearity can:

- Increase standard errors of regression coefficients.
- Make regression coefficients unstable.
- Produce wide confidence intervals.
- Make individual predictors appear statistically insignificant.
- Make it difficult to determine the independent contribution of each predictor.

**Important:** Multicollinearity does not necessarily reduce the overall predictive ability of the model, but it makes interpreting individual regression coefficients more difficult.

### What do we do if multicollinearity is present?

Depending on the research question, we can:

- **Remove one predictor:** If two variables provide similar information, consider removing one.
- **Combine variables:** Create a composite variable when scientifically appropriate.
- **Use Principal Component Analysis (PCA):** Transform correlated predictors into uncorrelated components.
- **Use Ridge Regression:** Apply regularization to reduce the impact of multicollinearity.

### Key Takeaway

Multicollinearity occurs when independent variables are highly correlated with each other in multiple linear regression.

**Remember:** Multicollinearity concerns the relationship between independent variables, not the relationship between independent and dependent variables.


## 7. What to Do When Statistical Assumptions Are Violated

### Meaning

When performing statistical tests, assumptions must be checked to ensure that the results are reliable.

If one or more assumptions are violated, we may need to modify the analysis or choose a more appropriate statistical method.

In simple words: **If the data do not meet the assumptions of a statistical test, we should consider an alternative method rather than blindly using the original test.**

---

### 1. Violation of Normality

**Problem:** Residuals are not approximately normally distributed.

**What can we do?**

- **Data transformation:** Apply logarithmic, square-root, or other appropriate transformations.
- **Non-parametric tests:** Use alternatives that do not require normally distributed data.
- **Bootstrap methods:** Estimate confidence intervals using resampling.

**Examples of alternative tests:**

| Parametric test | Non-parametric alternative |
|---|---|
| Independent t-test | Mann-Whitney U test |
| Paired t-test | Wilcoxon signed-rank test |
| One-way ANOVA | Kruskal-Wallis test |
| Repeated-measures ANOVA | Friedman test |

**Important:** These tests do not test exactly the same hypotheses. Choose the alternative according to the research question and study design.

---

### 2. Violation of Homogeneity of Variance

**Problem:** Different groups have unequal variances (heteroscedasticity).

**What can we do?**

- **Welch's t-test:** Alternative to the independent samples t-test when variances are unequal.
- **Welch's ANOVA:** Alternative to ordinary one-way ANOVA when group variances are unequal.
- **Robust standard errors:** Use heteroscedasticity-consistent standard errors in regression.
- **Data transformation:** Consider logarithmic or other appropriate transformations.

**Examples:**

| Original test | Alternative |
|---|---|
| Independent t-test | Welch's t-test |
| One-way ANOVA | Welch's ANOVA |
| Linear regression | Heteroscedasticity-robust standard errors |

---

### 3. Violation of Independence

**Problem:** Observations are correlated or dependent on each other.

**What can we do?**

- **Paired t-test:** For two related measurements.
- **Repeated-measures ANOVA:** For multiple measurements from the same participants.
- **Mixed-effects models:** For repeated or clustered observations.
- **Generalized Estimating Equations (GEE):** For correlated observations.

**Example:**

Measuring blood pressure in the same patients before and after treatment requires a method that accounts for the relationship between the two measurements.

---

### 4. Violation of Linearity

**Problem:** The relationship between the independent variable and dependent variable is not approximately linear.

**What can we do?**

- **Data transformation:** Apply logarithmic or other appropriate transformations.
- **Polynomial regression:** Include squared or higher-order terms.
- **Spline regression:** Model flexible nonlinear relationships.
- **Nonlinear regression:** Use an appropriate nonlinear model.

**Example:**

If blood pressure increases with age but eventually levels off, a simple straight-line regression may not adequately describe the relationship.

---

### 5. Presence of Multicollinearity

**Problem:** Two or more independent variables are highly correlated.

**What can we do?**

- **Remove one predictor:** If two variables provide similar information, consider removing one.
- **Combine variables:** Create a composite variable when scientifically appropriate.
- **Principal Component Analysis (PCA):** Transform correlated predictors into uncorrelated components.
- **Ridge Regression:** Use regularization to reduce the impact of multicollinearity.

**Example:**

If weight and BMI are highly correlated, including both in the same regression model may make their individual coefficients difficult to interpret.

---

### 6. Presence of Outliers and Influential Observations

**Problem:** Some observations have unusually large residuals or substantially influence the estimated model.

**What can we do?**

- **Check data accuracy:** Identify possible data-entry or measurement errors.
- **Investigate outliers:** Determine whether unusual observations are genuine.
- **Cook's distance:** Identify influential observations.
- **Robust regression:** Reduce the influence of extreme observations.
- **Sensitivity analysis:** Compare results with and without influential observations.

**Important:** Never remove an observation simply because it is an outlier. There must be a valid statistical or scientific reason.

---

## Quick Summary Table

| Violated assumption | Possible solution |
|---|---|
| Normality | Transformation, non-parametric tests, bootstrap |
| Homogeneity of variance | Welch's test, robust standard errors |
| Independence | Paired tests, repeated-measures ANOVA, mixed-effects models, GEE |
| Linearity | Transformation, polynomial regression, splines |
| Multicollinearity | Remove or combine predictors, PCA, Ridge regression |
| Outliers / influential observations | Investigate data, robust regression, sensitivity analysis |

---

### Key Takeaway

Before performing statistical tests, always check the relevant assumptions.

If assumptions are violated:

1. Identify which assumption is violated.
2. Investigate the reason for the violation.
3. Choose an appropriate alternative statistical method.
4. Perform the analysis again.
5. Interpret and report the results carefully.

**Remember:** The goal is not to force the data to satisfy every assumption, but to choose a statistical method appropriate for the data and research question.

## Conclusion

Statistical assumptions and diagnostics are essential in biostatistics because they help ensure that statistical analyses produce valid, reliable, and meaningful results. Before interpreting statistical tests such as t-tests, ANOVA, or linear regression, we should check the relevant assumptions, including normality of residuals, homogeneity of variance, independence of observations, linearity, and the absence of problematic multicollinearity and influential outliers. Diagnostic tools such as histograms, Q-Q plots, residual plots, Shapiro-Wilk tests, Levene's tests, and VIF help identify potential violations. If assumptions are violated, appropriate alternative methods, such as non-parametric tests, Welch's tests, robust regression, or mixed-effects models, can be considered. **Ultimately, checking assumptions and performing proper diagnostics helps us avoid misleading conclusions and increases the accuracy and credibility of research findings.**



