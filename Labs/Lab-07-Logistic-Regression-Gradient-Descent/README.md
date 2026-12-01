# Lab 7: Logistic regression from scratch

**Notebook:** [Lab07.ipynb](Lab07.ipynb) (code with all outputs)

Implemented logistic regression with gradient descent in NumPy and compared it with scikit-learn on a breast cancer dataset.

## Objective

Understand the sigmoid, the cross-entropy loss and gradient descent by building them by hand.

## Focus

Sigmoid function, log loss, gradient derivation, gradient descent, decision boundaries, feature importance.

## Method

1. Loaded the Breast Cancer Wisconsin dataset (569 samples, 30 features) and scaled it.
2. Wrote the logit, sigmoid, loss and gradient functions and trained with gradient descent for 100,000 steps.
3. Compared with scikit-learn's LogisticRegression and plotted the decision boundary using the top two features.

## Key results

- Test accuracy: **0.979** for my from-scratch model vs. 0.986 for scikit-learn.
- Training loss fell from 0.725 to 0.111.

## Figures

**Learned feature weights**

![Learned feature weights](figures/feature-importance.png)

**Decision boundary with the top two features**

![Decision boundary with the top two features](figures/decision-boundary.png)

---
[Back to course overview](../../README.md)
