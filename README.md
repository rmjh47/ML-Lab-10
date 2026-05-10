# ML-Lab-10
# Iris Flower Classification using Support Vector Machines (SVM)

This project explores the famous **Iris Flower Dataset** to classify different species (Setosa, Virginica, and Versicolor) based on their sepal and petal measurements. It uses **Support Vector Machines (SVM)** and hyperparameter tuning with **GridSearchCV** to optimize model performance.

## Project Overview
1. **Data Visualization**: Performed Exploratory Data Analysis (EDA) using `Seaborn` pairplots and KDE plots to understand feature distributions.
2. **Preprocessing**: Split the data into training and testing sets.
3. **Modeling**: Built a classification model using Scikit-Learn's `SVC`.
4. **Optimization**: Used `GridSearchCV` to find the optimal values for $C$ (Regularization parameter) and $\gamma$ (Kernel coefficient).
5. **Evaluation**: Assessed model accuracy using Confusion Matrices and Classification Reports.

## Dataset
The Iris dataset contains 150 samples with 4 features:
* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

## Results
The optimized SVM model achieved near-perfect classification on the test set, effectively identifying the differences between the three species, especially the highly distinct *Iris Setosa*.
