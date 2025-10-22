 # PCA on MNIST Dataset

This repository demonstrates the application of Principal Component Analysis (PCA) on the MNIST dataset, a collection of handwritten digits commonly used for machine learning and computer vision tasks.

## 📚 Overview

Principal Component Analysis (PCA) is a statistical technique used to emphasize variation and bring out strong patterns in a dataset. It is commonly used for dimensionality reduction while preserving as much variance as possible. In this project, PCA is applied to the MNIST dataset to:

Reduce the dimensionality of the data from 784 features (28x28 pixel images) to a lower-dimensional space.

Visualize the data in 2D or 3D to understand the structure and distribution of the digits.

Explore the effectiveness of PCA in capturing the variance of the dataset.

## 🧪 Dataset

The MNIST dataset consists of:

60,000 training images and 10,000 testing images.

Each image is a 28x28 pixel grayscale image, flattened into a 784-dimensional vector.

The dataset contains 10 classes, representing the digits 0 through 9.

## 🔧 Requirements

To run the notebooks in this repository, you need the following Python libraries:

numpy

matplotlib

sklearn

pandas
## 📈 Results

By applying PCA, the dataset's dimensionality is reduced, and the variance captured by the principal components is analyzed. Visualizations are provided to illustrate how PCA captures the structure of the data.
