# Lab 5: Polynomial regression and the bias-variance tradeoff

**Notebook:** [Lab05.ipynb](Lab05.ipynb) (code with all outputs)

Fit polynomials of order 1 to 8 to a nonlinear function and measured bias and variance.

## Objective

See how model complexity trades bias against variance.

## Focus

Polynomial features, repeated resampling, bias and variance estimates, overfitting and underfitting.

## Method

1. Generated noisy samples from y = x² sin(x) e^(-0.1x).
2. Built polynomial features and trained models of order 1 to 8 on 9 random resamples each.
3. Computed bias and variance of each order across the resamples.

## Key results

- Bias dropped from 272 (order 1) to 94 (order 5), while variance grew from 2.0 to 15.5.
- Order 5 gave the best balance.

## Figures

**Bias and variance vs. polynomial order**

![Bias and variance vs. polynomial order](figures/bias-variance.png)

**Order-5 fit vs. the true function**

![Order-5 fit vs. the true function](figures/order5-fit.png)

---
[Back to course overview](../../README.md)
