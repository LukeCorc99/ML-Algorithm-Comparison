# Human Activity Recognition Classifier Evaluation
A machine learning project evaluating multiple classification algorithms for human activity recognition using smartphone sensor data. This project compares Support Vector Machine, K-Nearest Neighbours, and Logistic Regression across various hyperparameter and feature scaling configurations to identify the optimal model.

**Developed:** March 2025.

## Overview
This project implements and compares various machine learning classifiers for activity recognition:
- Dimensionality reduction using Principal Component Analysis (PCA)
- Feature scaling techniques (standardization, normalization, no scaling)
- Hyperparameter tuning via K-Fold cross-validation
- Comparison of SVM, KNN, and Logistic Regression classifiers

The final model achieved **98.39% test accuracy** with strong generalization and fast computational performance.

## Features
**Classifiers Evaluated:**
- Support Vector Machine (Linear and RBF kernels)
- K-Nearest Neighbours
- Logistic Regression

**Analysis Performed:**
- Class distribution and feature correlation analysis
- Dimensionality reduction from 561 to 157 features using PCA
- Model comparison across accuracy, generalization, and computational speed
- Hyperparameter optimization using GridSearchCV
- Performance evaluation via classification report and confusion matrix

## Installation
1. **Clone the repository:**
   ```bash
   git clone https://github.com/LukeCorc99/Human-Activity-Recognition-Classifier-Evaluation.git
   cd Human-Activity-Recognition-Classifier-Evaluation
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download the dataset:**
   - The Human Activity Recognition Using Smartphones dataset must be downloaded manually
   - Download from: https://www.kaggle.com/datasets/uciml/human-activity-recognition-with-smartphones

## Report
For comprehensive evaluation methodology, detailed results analysis, and classifier insights, see `AlgorithmComparison_Report.pdf`.

## Author
Created by Luke Corcoran [@LukeCorc99](https://github.com/LukeCorc99)