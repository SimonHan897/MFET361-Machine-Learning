# MFET 361: Machine Learning and Manufacturing Analytics

Purdue University, Fall 2026 · Simon Han

This repository summarizes my work in MFET 36100, a course on machine learning techniques with an emphasis on manufacturing applications. Across 4 projects and 12 labs I worked through the full ML workflow, from data preparation and evaluation to regression, classification and neural networks. Several models (logistic regression, Naive Bayes, perceptron and neural networks) I wrote from scratch in NumPy before comparing them with library versions.

**Tools:** Python, NumPy, pandas, scikit-learn, Keras/TensorFlow, Matplotlib, Google Colab

## Projects

| Project | What I did |
|---|---|
| [Used-car price prediction](Projects/Project-1-Used-Car-Price-Regression/) | Linear and polynomial regression on 7,279 used-car listings, with two feature-selection methods compared. |
| [Titanic survival classification](Projects/Project-2-Titanic-Logistic-Regression/) | Logistic regression with stochastic gradient descent on Titanic passenger data, tuning penalty, learning rate and optimizer. |
| [COVID-19 symptom classifier with Naive Bayes](Projects/Project-3-Naive-Bayes-From-Scratch/) | A Naive Bayes classifier written from scratch that mixes categorical and numerical features. |
| [Object-oriented neural network framework](Projects/Project-4-Neural-Network-Framework/) | A small Keras-style framework (layer and network classes) written from scratch with NumPy. |

## Labs

| Lab | What I did |
|---|---|
| [Lab 1: Python ecosystem for machine learning](Labs/Lab-01-Python-ML-Ecosystem/) | Set up Google Colab and checked the core Python ML libraries. |
| [Lab 2: Data loading and exploratory analysis](Labs/Lab-02-Data-Loading-and-Analysis/) | Loaded and explored the Pima Indians diabetes dataset with statistics and plots. |
| [Lab 3: Data preparation, feature selection and model evaluation](Labs/Lab-03-Data-Prep-and-Model-Evaluation/) | Compared scaling methods, feature-selection techniques and evaluation methods on real datasets. |
| [Lab 4: Simple linear regression four ways](Labs/Lab-04-Simple-Linear-Regression/) | Fit the same line with four Python methods and compared their speed as data size grows. |
| [Lab 5: Polynomial regression and the bias-variance tradeoff](Labs/Lab-05-Polynomial-Regression/) | Fit polynomials of order 1 to 8 to a nonlinear function and measured bias and variance. |
| [Lab 6: Multivariate linear regression](Labs/Lab-06-Multivariate-Linear-Regression/) | Predicted car fuel economy (MPG) from engine and vehicle specs, with two feature-selection methods. |
| [Lab 7: Logistic regression from scratch](Labs/Lab-07-Logistic-Regression-Gradient-Descent/) | Implemented logistic regression with gradient descent in NumPy and compared it with scikit-learn on a breast cancer dataset. |
| [Lab 8: Gradient descent, convergence and L2 regularization](Labs/Lab-08-Gradient-Descent-and-Regularization/) | Showed why unregularized logistic regression struggles on separable data and how an L2 penalty fixes it. |
| [Lab 9: Gaussian Naive Bayes](Labs/Lab-09-Naive-Bayes/) | Built Gaussian Naive Bayes from scratch with k-fold cross-validation and checked it against scikit-learn on Iris. |
| [Lab 10: Perceptron from scratch](Labs/Lab-10-Perceptron/) | Wrote a perceptron class and compared it with scikit-learn's Perceptron on toy data and the Sonar dataset. |
| [Lab 11: Neural networks from scratch and in Keras](Labs/Lab-11-Neural-Networks/) | Built a one-hidden-layer network by hand, tuned its width and compared it with Keras. |
| [Lab 12: Image data processing](Labs/Lab-12-Image-Data-Processing/) | Prepared image data for deep learning: loading, converting, scaling and augmenting. |

## About the code

Each folder has a short write-up (goal, method, key results, plots) and the full notebook with outputs. The labs and projects started from assignment templates written by the course instructor. The completed code, results and write-ups are my own, and they're shared here with the instructor's permission.

The datasets were provided through the course and aren't copied into this repo, so the notebooks expect them in the working folder.
