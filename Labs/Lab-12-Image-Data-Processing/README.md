# Lab 12: Image data processing

**Notebook:** [Lab12.ipynb](Lab12.ipynb) (code with all outputs)

Prepared image data for deep learning: loading, converting, scaling and augmenting.

## Objective

Learn the preprocessing steps used before training image models such as CNNs.

## Focus

Pillow and Keras image utilities, pixel normalization, centering, standardization, data augmentation.

## Method

1. Loaded, resized, converted to grayscale and saved images with Pillow and Keras.
2. Scaled pixels to 0-1, centered them (mean 172.8 to 0) and standardized them (std 95.1 to 1).
3. Applied Keras `ImageDataGenerator` augmentations: shifts, flips, rotation, brightness and zoom.

## Key results

- A reusable preprocessing pipeline for image datasets. Figures aren't shown because the sample image was a trademarked logo.

---
[Back to course overview](../../README.md)
