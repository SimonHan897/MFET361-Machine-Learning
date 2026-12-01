# Project 2: Titanic survival classification

**Notebook:** [Project2.ipynb](Project2.ipynb) (code with all outputs)

Logistic regression with stochastic gradient descent on Titanic passenger data, tuning penalty, learning rate and optimizer.

## Objective

Find which passenger traits are linked to survival and build a classifier that predicts who survived.

## Focus

Binary classification, SGD, L1 vs. L2 regularization, learning-rate sensitivity, adaptive optimizers (Adam), F1 score.

## Method

1. Used 712 passengers with class, age, family aboard, fare, sex and port of embarkation, one-hot encoded and scaled, with a 70/30 split.
2. Trained logistic regression with SGD using an L2 penalty, then repeated with L1.
3. Swept the learning rate from 0.0001 to 10 and tracked both F1 score and training steps.
4. Switched to the Adam optimizer and compared F1 and iterations to plain SGD.

## Key results

| Setup | F1 score (test set) |
|---|---|
| SGD + L2 penalty | 0.750 |
| SGD + L1 penalty | 0.739 |
| Adam optimizer | **0.783** (converged in 9 iterations) |

- Sex and passenger class were the strongest predictors. First-class passengers survived at the highest rate.
- F1 stayed flat for learning rates up to 0.1, then fell off at 1 and 10. Larger rates cut the steps needed to train.
- Adam gave the best F1 and converged fastest without hand-tuning the learning rate.

## Figures

**Survival rate by passenger class**

![Survival rate by passenger class](figures/survival-by-class.png)

**Feature weights of the L2 model**

![Feature weights of the L2 model](figures/feature-importance.png)

**F1 score and training steps vs. learning rate**

![F1 score and training steps vs. learning rate](figures/learning-rate-sweep.png)

---
[Back to course overview](../../README.md)
