# PCA and t-SNE Visualization on the Wine Dataset

A machine learning mini-project exploring dimensionality reduction techniques
using the built-in Wine dataset from `scikit-learn`.

This notebook demonstrates how PCA and t-SNE can be used to visualize data,
reduce dimensionality, and compare model performance before and after
transformation.

---

## Overview

In this project, we:

- Load the Wine dataset from `sklearn.datasets`
- Standardize the features before applying PCA
- Plot cumulative explained variance to determine the optimal number of
  principal components
- Train and compare Logistic Regression models on:
  - the original feature space
  - the PCA-reduced feature space
- Visualize the first two PCA components
- Run t-SNE with multiple perplexity values and compare the results with PCA

---

## Dataset

The project uses the **Wine dataset** from `scikit-learn`.

### Dataset Summary
- **Samples:** 178
- **Features:** 13 numerical features
- **Classes:** 3 wine categories

---

## Features

- PCA variance analysis
- Dimensionality reduction
- Model comparison using Logistic Regression
- 2D PCA visualization
- t-SNE visualization with different perplexity values
- Side-by-side comparison of PCA and t-SNE plots

---

## Project Structure

```text
.
├── PCA_and_TSNE_analysis.ipynb
├── README.md
└── requirements.txt