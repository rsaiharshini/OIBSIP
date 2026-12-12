# Iris Flower Classification

### Oasis Infobyte | Data Science Internship | Task 01

## Project Overview

A supervised machine learning project designed to classify iris flowers into three species — Setosa, Versicolor and Virginica — using their physical measurements.

## Project Objectives

- Perform exploratory data analysis.
- Understand relationships between flower measurements.
- Train and compare multiple machine learning algorithms.
- Evaluate model performance.
- Predict iris species using user-provided measurements.

## Dataset

- Source: Scikit-learn Iris Dataset
- Total samples: 150
- Input features: 4
- Target classes: 3
- Training samples: 120
- Testing samples: 30

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow

1. Dataset loading
2. Data inspection and preprocessing
3. Exploratory data analysis
4. Feature analysis
5. Train-test splitting
6. Model training
7. Performance evaluation
8. Best model selection
9. Interactive species prediction
10. Model export

## Model Performance

| Algorithm | CV Accuracy | Test Accuracy |
|---|---:|---:|
| K-Nearest Neighbors | 96.67% | 93.33% |
| Logistic Regression | 95.83% | 93.33% |
| Random Forest | 95.00% | 90.00% |
| Decision Tree | 94.17% | 93.33% |

## Best Performing Model

**K-Nearest Neighbors (KNN)**

- Cross-validation accuracy: 96.67%
- Test accuracy: 93.33%
- Correct predictions: 28 out of 30

KNN was selected because it achieved the highest cross-validation accuracy among the evaluated models.

## Key Features

- Comprehensive exploratory data analysis
- Pairplots, boxplots and correlation heatmaps
- Comparison of four machine learning algorithms
- Confusion matrices and classification reports
- Interactive species prediction
- Reusable trained model

## How to Run

1. Open Iris_Flower_Classification.ipynb in Google Colab.
2. Execute the notebook cells sequentially.
3. Enter flower measurements in the prediction section.
4. View the predicted iris species.

## Conclusion

The project demonstrates the effectiveness of supervised machine learning in biological classification. Petal length and petal width provide useful information for distinguishing iris species.

## Acknowledgement

This project was developed as part of the Oasis Infobyte Data Science Internship Program.

#OasisInfobyte #DataScience #MachineLearning #Python #OIBSIP