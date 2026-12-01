# Project 3: COVID-19 symptom classifier with Naive Bayes

**Notebook:** [Project3.ipynb](Project3.ipynb) (code with all outputs)

A Naive Bayes classifier written from scratch that mixes categorical and numerical features.

## Objective

Predict whether a person has COVID-19 from seven reported symptoms and body temperature.

## Focus

Bayes' theorem, class priors, likelihoods for categorical and Gaussian features, implementing a classifier without a library.

## Method

1. Generated a 100-sample synthetic dataset with seven yes/no symptoms (cough, runny nose, sore throat, headache, wheezing, fatigue, smell loss) and body temperature.
2. Computed class priors: P(Yes) = 0.65, P(No) = 0.35.
3. Computed P(symptom | class) for each categorical feature and a Gaussian likelihood for temperature.
4. Combined them with Bayes' theorem to get class probabilities and predicted the more likely class.

## Key results

- Prediction accuracy on the dataset: **0.92**.
- Every symptom was more common in the COVID-positive class. For example, cough appeared in 54% of positive cases vs. 26% of negative cases.

---
[Back to course overview](../../README.md)
