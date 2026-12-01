# Lab 10: Perceptron from scratch

**Notebook:** [Lab10.ipynb](Lab10.ipynb) (code with all outputs)

Wrote a perceptron class and compared it with scikit-learn's Perceptron on toy data and the Sonar dataset.

## Objective

Understand the simplest neural unit and where linear classifiers fall short.

## Focus

Perceptron learning rule, stochastic gradient descent, linear separability.

## Method

1. Wrote a `myPerceptron` class with `fit`, `predict` and accuracy methods.
2. Tested on two linearly separable toy datasets.
3. Tested on the Sonar dataset (rocks vs. mines) with a 70/30 split.

## Key results

| Dataset | My perceptron (train / test) | scikit-learn (train / test) |
|---|---|---|
| Toy, 200 points | 1.00 / 1.00 | 1.00 / 1.00 |
| Sonar | 0.855 / 0.762 | 0.862 / 0.794 |

- Perfect on separable data, but the Sonar gap between train and test shows the limits of a single linear unit.

## Figures

**Decision boundary on the 200-point toy dataset**

![Decision boundary on the 200-point toy dataset](figures/decision-boundary.png)

---
[Back to course overview](../../README.md)
