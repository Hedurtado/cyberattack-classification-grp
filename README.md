# Cyberattack Classification with Gaussian Random Projection

This project studies dimensionality reduction for cyberattack classification using the UNSW-NB15 dataset.

## Overview

The original feature space was preprocessed using one-hot encoding, standardization, and random undersampling. Gaussian Random Projection was applied to reduce the data from 191 dimensions to 1D, 2D, and 3D spaces.

Several machine learning models were evaluated, including:

- Random Forest
- XGBoost
- Support Vector Machine
- Logistic Regression
- k-Nearest Neighbors
- Linear Discriminant Analysis

## Evaluation Metrics

Models were compared using:

- Accuracy
- Precision
- Recall
- F1-score
- Inference time

## Status

Paper accepted at CIT 2026.
