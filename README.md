# PCA on Iris Data

An educational project demonstrating **Principal Component Analysis (PCA)** for dimensionality reduction using Python, NumPy, Pandas, Scikit-Learn, and Seaborn.

---

## 📋 Overview

This project walks through the step-by-step process of applying PCA to the classic **Iris dataset**. The main goal is to reduce the dataset from **4 dimensions to 2 dimensions** while retaining maximum variance and information.

---

## 📊 Dataset Description

The Iris dataset contains:

* **150 flower samples** (observations)
* **4 numerical features**:
* Sepal Length (cm)
* Sepal Width (cm)
* Petal Length (cm)
* Petal Width (cm)


* **3 flower species**: *Setosa*, *Versicolor*, and *Virginica*

---

## ⚙️ Key Steps & Methodology

1. **Data Loading**: Import the Iris dataset and inspect the initial structure and features.
2. **Data Standardization**: Scale features to have a mean of 0 and a standard deviation of 1, preventing features with larger scales from dominating the PCA results.
3. **Applying PCA**: Compute all principal components as linear combinations of the original features.
4. **Eigenvalues & Eigenvectors**:
* **Eigenvalues**: Measure the variance captured by each principal component.
* **Eigenvectors**: Determine the direction and feature weights (loadings) of each component.


5. **Explained Variance Ratio**: Evaluate the percentage of total dataset variance explained by each principal component.
6. **Total Variance Retained**: Analyze cumulative variance to determine optimal dimensionality reduction.
7. **Scree & Cumulative Variance Plots**: Visualize variance distribution and check thresholds (e.g., retaining $\ge 95\%$ of variance).
8. **Dimensionality Reduction**: Reduce the dataset from $4$ features down to $2$ principal components ($PC1$ and $PC2$).
9. **Visualization**: Generate 2D scatter plots and feature contribution heatmaps to interpret clusters and feature influences.

---

## 📈 Summary of Results

* **PC1**: Captures **72.96%** of the variance (driven strongly by Petal Length, Petal Width, and Sepal Length).
* **PC2**: Captures **22.85%** of the variance (driven strongly by Sepal Width).
* **Total Variance Retained**: The first two principal components retain **95.81%** of the total information, successfully reducing the dataset shape from **150 × 4** to **150 × 2** with minimal information loss.

---

## 🛠️ Requirements & Dependencies

To run the Jupyter Notebook or Python script, ensure you have the following libraries installed:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn

```
