# Lab 11: Neural networks from scratch and in Keras

**Notebook:** [Lab11.ipynb](Lab11.ipynb) (code with all outputs)

Built a one-hidden-layer network by hand, tuned its width and compared it with Keras.

## Objective

Understand forward propagation, backpropagation and why hidden layers handle nonlinear data.

## Focus

Network architecture, backpropagation, hidden-layer size, Keras Sequential API.

## Method

1. Showed that logistic regression (0.50) and a perceptron (0.60) can't separate the flower dataset.
2. Implemented and trained a 2-4-1 network from scratch.
3. Swept the hidden layer from 1 to 30 nodes.
4. Rebuilt the same network in Keras.

## Key results

- From-scratch network: **0.9325** accuracy. Keras version: 0.9375.
- 1 to 2 hidden nodes: 0.65 to 0.69. 3 to 4 nodes: 0.9325. More nodes (up to 30) gave no gain and dipped slightly to 0.915.

## Figures

**The flower dataset**

![The flower dataset](figures/flower-dataset.png)

**Perceptron decision boundary (0.60)**

![Perceptron decision boundary (0.60)](figures/perceptron-boundary.png)

**Neural network decision boundary (0.9325)**

![Neural network decision boundary (0.9325)](figures/nn-boundary.png)

---
[Back to course overview](../../README.md)
