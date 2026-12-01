# Project 1: Used-car price prediction

**Notebook:** [Project1.ipynb](Project1.ipynb) (code with all outputs)

Linear and polynomial regression on 7,279 used-car listings, with two feature-selection methods compared.

## Objective

Predict the sale price of a used car from its specs and listing details, and find which features drive price.

## Focus

Regression, one-hot encoding, overfitting vs. underfitting, feature selection (embedded vs. forward selection).

## Method

1. Loaded 7,279 listings with 13 features (brand, model year, power, mileage, engine specs, seller type and more).
2. One-hot encoded the categorical columns (46 features after encoding), scaled with Min-Max, and used a 70/30 train/test split.
3. Trained a multivariate linear regression model and ranked features by coefficient.
4. Built polynomial features up to order 5 and compared train and test RMSE to spot under- and overfitting.
5. Wrote a forward-selection routine that adds the feature giving the lowest RMSE at each step, and compared it with picking the top 5 coefficients by hand.

## Key results

| Model | Train RMSE | Test RMSE |
|---|---|---|
| Linear (order 1) | 3,469 | 3,918 |
| Polynomial order 2 | 3,139 | **3,603** |
| Polynomial order 3 | 3,104 | 3,738 |
| Polynomial order 4 | 3,044 | 4,049 |
| Polynomial order 5 | 3,012 | 24,176 |

- Order 2 gave the best test error. Order 1 underfits, and by order 5 the test error explodes while train error keeps falling, a clear case of overfitting.
- Top 5 features by coefficient (brand_LEXUS, total_mileage, power, brand_BMW, brand_LAND): RMSE 4,729.
- Forward selection picked power, brand_BMW, brand_LEXUS, model_year and brand_JAGUAR: RMSE **4,328**, so forward selection beat picking by coefficient size.

## Figures

**Linear regression coefficients for all 46 encoded features**

![Linear regression coefficients for all 46 encoded features](figures/coefficients.png)

**True vs. predicted price for the first 100 test cars**

![True vs. predicted price for the first 100 test cars](figures/true-vs-predicted.png)

---
[Back to course overview](../../README.md)
