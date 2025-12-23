# Deep-Neural-Networks-Programming
Project Overview

This project implements a baseline logistic regression model from scratch to solve a real-world binary classification problem.
The objective is to understand supervised learning fundamentals by manually implementing gradient descent without using high-level machine learning libraries.

## Objectives

Select a real-world dataset with sufficient samples and features
Implement logistic regression using gradient descent
Apply proper data preprocessing and feature scaling
Evaluate model performance using accuracy
Establish a strong baseline for comparison with neural networks

## Dataset Description

Source: Kaggle Archive (Local CSV file)
Samples: ≥ 500
Features: 30 numerical features
Target: Binary classification (e.g., diagnosis)

## Methodology

Load and preprocess the dataset
Remove non-predictive columns
Encode categorical target labels
Perform train-test split (80–20)
Apply feature scaling
Train logistic regression using gradient descent
Evaluate performance on test data

## Model Implementation

Logistic Regression implemented from scratch
Sigmoid activation function
Binary cross-entropy loss
Gradient descent optimization
No use of sklearn.linear_model or neural network libraries

## Results

Test Accuracy: ~98%
The high accuracy indicates that the dataset is linearly separable and suitable for baseline modeling.
This model serves as a reference point for comparison with a Multi-Layer Perceptron (MLP).

## Libraries Used

NumPy
Pandas
Matplotlib
Scikit-learn (only for preprocessing utilities)

## Conclusion

This part of the assignment demonstrates how a simple linear model can achieve strong performance when implemented correctly.
It provides a solid foundation for understanding optimization and prepares the ground for deeper neural network models.
