# Lab 6: Multivariate linear regression

**Notebook:** [Lab06.ipynb](Lab06.ipynb) (code with all outputs)

Predicted car fuel economy (MPG) from engine and vehicle specs, with two feature-selection methods.

## Objective

Model a target that depends on several correlated inputs and decide which inputs to keep.

## Focus

Correlation analysis, multicollinearity, feature coefficients, filter feature selection, backward elimination.

## Method

1. Cleaned the Auto MPG dataset (392 cars) and one-hot encoded origin.
2. Computed Pearson correlations and trained a linear model on all features.
3. Removed 3 features with a correlation filter and, separately, with backward elimination, then compared errors.

## Key results

| Feature set | RMSE (MPG) |
|---|---|
| All 8 features | 3.27 |
| Filter method (dropped Acceleration, Japan, USA) | 3.41 |
| Backward elimination (dropped Japan, Acceleration, Cylinders) | **3.28** |

- Weight had by far the largest effect on MPG. Cylinders, displacement, horsepower and weight are strongly correlated with each other.
- Backward elimination kept almost all the accuracy with 3 fewer features.

## Figures

**Pearson correlation matrix**

![Pearson correlation matrix](figures/correlation.png)

**Linear model coefficients**

![Linear model coefficients](figures/coefficients.png)

---
[Back to course overview](../../README.md)
