# Lab 4: Simple linear regression four ways

**Notebook:** [Lab04.ipynb](Lab04.ipynb) (code with all outputs)

Fit the same line with four Python methods and compared their speed as data size grows.

## Objective

See that different libraries solve the same least-squares problem and how they scale.

## Focus

Least squares, NumPy polyfit, SciPy curve_fit, scikit-learn LinearRegression, SciPy linregress, timing benchmarks.

## Method

1. Generated a noisy dataset from a known line.
2. Fit it with all four methods and checked the recovered parameters.
3. Timed each method on datasets of increasing size.

## Key results

- All four methods recovered the same model (a = -1.008, b = 2.000, RMSE 19.998).
- `scipy.stats.linregress` and scikit-learn were the fastest. `curve_fit` was the slowest, since it is a general nonlinear solver.

## Figures

**Training time vs. dataset size**

![Training time vs. dataset size](figures/timing.png)

---
[Back to course overview](../../README.md)
