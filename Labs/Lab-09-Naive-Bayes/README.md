# Lab 9: Gaussian Naive Bayes

**Notebook:** [Lab09.ipynb](Lab09.ipynb) (code with all outputs)

Built Gaussian Naive Bayes from scratch with k-fold cross-validation and checked it against scikit-learn on Iris.

## Objective

Implement a probabilistic classifier end to end.

## Focus

Bayes' theorem, Gaussian likelihoods, per-class statistics, k-fold cross-validation.

## Method

1. Wrote functions to split data by class, compute per-class mean and standard deviation, and score each class with the Gaussian PDF.
2. Wrote my own 5-fold cross-validation.
3. Ran it on the Iris dataset and compared with scikit-learn's GaussianNB.

## Key results

- Mean 5-fold accuracy on Iris: **0.953** for my implementation, matching scikit-learn's 0.953.

---
[Back to course overview](../../README.md)
