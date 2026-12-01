# Lab 8: Gradient descent, convergence and L2 regularization

**Notebook:** [Lab08.ipynb](Lab08.ipynb) (code with all outputs)

Showed why unregularized logistic regression struggles on separable data and how an L2 penalty fixes it.

## Objective

Diagnose slow convergence and overfitting, and fix them with regularization.

## Focus

Convergence criteria, linearly separable data, L2 penalty, bias-variance.

## Method

1. Trained from-scratch logistic regression until the parameter change fell below a threshold.
2. Trained on three random sample sets and compared the fitted curves.
3. Added an L2 penalty to the loss and gradient and retrained.

## Key results

| Sample set | Iterations without penalty | Iterations with L2 |
|---|---|---|
| 1 | 31,142 | 329 |
| 2 | 23,066 | 301 |
| 3 | 57,716 | 301 |

- Without a penalty the weights kept growing and the three models disagreed sharply (high variance).
- With L2 the models converged about 100x faster and agreed with each other, at the cost of slightly higher bias.

## Figures

**Three models without a penalty**

![Three models without a penalty](figures/no-penalty.png)

**Three models with an L2 penalty**

![Three models with an L2 penalty](figures/l2-penalty.png)

---
[Back to course overview](../../README.md)
