# Project 4: Object-oriented neural network framework

**Notebook:** [Project4.ipynb](Project4.ipynb) (code with all outputs)

A small Keras-style framework (layer and network classes) written from scratch with NumPy.

## Objective

Turn the hard-coded network from Lab 11 into reusable classes so layers can be added or resized without rewriting the training code.

## Focus

Forward and backward propagation, modular object-oriented design, activation functions (tanh, ReLU, sigmoid), network depth vs. width.

## Method

1. Wrote a layer class that holds its own weights, activation and gradients, similar to Keras `Dense`.
2. Wrote a network class that chains layers and handles forward pass, backpropagation and parameter updates, similar to Keras `Sequential`.
3. Tested three architectures on the 400-point, two-class "flower" dataset that linear models can't separate.

## Key results

| Architecture (input-hidden-output) | Accuracy |
|---|---|
| 2-4-1 (tanh, sigmoid) | 0.9325 |
| 2-30-1 (tanh, sigmoid) | 0.9225 |
| 2-4-6-1 (tanh, ReLU, sigmoid) | **0.9425** |

- The framework matched the Lab 11 result (0.9325) for the same network, which confirmed it was correct.
- Adding a second hidden layer helped more than making one layer wider.

## Figures

**The two-class flower dataset**

![The two-class flower dataset](figures/flower-dataset.png)

---
[Back to course overview](../../README.md)
