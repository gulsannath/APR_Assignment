# Assignment 1: Multi-Class Image Classification using KNN on CIFAR-10

This project implements a **K-Nearest Neighbors (KNN)** classifier from scratch to classify images in the **CIFAR-10 dataset**.  
The model is tested with multiple distance metrics and dimensionality reduction using PCA to handle high-dimensional image data efficiently.

---

## 📌 Features
- KNN classifier built **from scratch** (no `sklearn.KNeighborsClassifier` used).
- Supports multiple distance metrics:
  - Euclidean
  - Manhattan
  - Minkowski (`p=3`)
  - Cosine Similarity
  - Hamming Distance
- **Principal Component Analysis (PCA)** for dimensionality reduction.
- Evaluation with:
  - Accuracy vs K plots
  - Confusion Matrix
  - Class-wise Precision, Recall, and F1-score

---
