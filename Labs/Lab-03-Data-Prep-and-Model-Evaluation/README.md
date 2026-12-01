# Lab 3: Data preparation, feature selection and model evaluation

**Notebook:** [Lab03.ipynb](Lab03.ipynb) (code with all outputs)

Compared scaling methods, feature-selection techniques and evaluation methods on real datasets.

## Objective

Learn the standard steps between raw data and a trustworthy performance number.

## Focus

Min-Max scaling, standardization, normalization, binarization, SelectKBest, recursive feature elimination, PCA, train/test split, k-fold cross-validation, classification and regression metrics.

## Method

1. Applied four preprocessing transforms to the diabetes data.
2. Selected features with an ANOVA F-test (SelectKBest) and with RFE on logistic regression, and reduced dimensions with PCA (first component explains 89% of variance).
3. Evaluated logistic regression with a train/test split and 5-fold cross-validation, plus a confusion matrix.
4. Evaluated linear regression on the housing dataset with MAE, MSE and RMSE.

## Key results

- Logistic regression: 0.74 accuracy on a single split, 0.76 ± 0.03 with 5-fold cross-validation.
- Linear regression on housing data: MAE 3.37, RMSE 4.78 ± 0.70 (5-fold).

---
[Back to course overview](../../README.md)
