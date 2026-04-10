# 📊 Data Preprocessing & Clustering Pipeline

## Overview
This project implements a full data pipeline for:
- Cleaning and preprocessing time-series country-level data (WDI dataset)
- Handling missing values through custom imputation strategies
- Normalizing and transforming data
- Performing clustering using a custom implementation of K-Means
- Visualizing clusters using t-SNE and PCA

The pipeline is modular and designed for experimentation with preprocessing thresholds, clustering strategies, and visualization techniques.

---

## 📁 Dataset
The pipeline expects a dataset in the format of the World Development Indicators (WDI) CSV:
- Rows: Country + Indicator combinations
- Columns: Years (1960–2024)

---

## ⚙️ Features

### 1. Data Transformation
- Converts raw wide-format data into country-year observations
- Uses pandas melt and pivoting to reshape data into an (N x D) matrix

### 2. Data Cleaning

#### Sparse Feature Removal
- Drops features with too many missing values

#### Row Filtering
- Removes rows with insufficient data

#### Missing Value Imputation
- Global mean for early rows
- Cumulative mean for later rows

#### Normalization
- MinMax scaling applied to all features

---

### 3. Dimensionality Reduction
- t-SNE
- PCA

---

### 4. K-Means Clustering
Custom implementation with:
- Random, K-Means++, and correlation-based initialization
- Iterative centroid updates
- Convergence tracking via centroid movement and loss

---

### 5. Visualization
- t-SNE (2D)
- PCA (2D)
- Optional 3D-style visualization

---

## 🚀 Usage

### Preprocessing
```python
raw_data = pd.read_csv("Data/WDICSV.csv")

X, kept_features, row_labels = transform_and_clean_cols(raw_data, threshold=0.6)

X_clean, row_labels = clean_data(
    X,
    underfull_threshold=0.5,
    cumilative_threshold=0.7,
    row_labels=row_labels
)
```

### Clustering
```python
clusters, loss_function, convergence_function, iter_final = k_means(
    X_clean,
    k=9,
    method="k-means++",
    centroid_thresh=0.05
)
```

### Visualization
```python
visualize_clusters_pca(clusters, 2)
visualize_clusters(clusters)
visualize_tsne_3d(clusters)
```

---

## 📈 Metrics
- WCSS (Within-Cluster Sum of Squares)
- Centroid movement
- Loss reduction

---

## 🔧 Dependencies
```
pip install numpy pandas matplotlib scikit-learn kneed
```

---

## ⚠️ Notes
- Dataset must include consistent year columns
- Imputation assumes temporal ordering
- t-SNE can be computationally expensive

---

## 💡 Improvements
- Add silhouette score
- Use MiniBatchKMeans
- Improve imputation methods
- Automate K selection

---

## 📌 Summary
A complete machine learning pipeline combining preprocessing, clustering, and visualization for high-dimensional datasets.
