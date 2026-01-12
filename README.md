# K-Means Clustering Parameter Optimization Study

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0+-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![Clustering](https://img.shields.io/badge/Unsupervised%20Learning-KMeans-purple)

A comprehensive parameter optimization study for K-Means clustering on Watermelon Dataset 4.0, evaluating cluster counts and initialization strategies using multiple quality metrics.

## 📊 Overview

This project conducts a systematic analysis of K-Means clustering parameters, focusing on optimal cluster count (K) selection and initialization method evaluation. The study uses Watermelon Dataset 4.0 to demonstrate practical clustering applications in agricultural data analysis.

### 🎯 Key Findings
- **Optimal K**: 4 clusters provide best silhouette score (0.453)
- **Optimal Initialization**: n_init=1 shows good balance of quality and consistency
- **Metrics Analysis**: Silhouette score more informative than inertia for cluster quality
- **Stability**: Multiple initializations (n_init=3,10) provide consistent but not always optimal results

### 📈 Experimental Results Summary
| K | n_init | Inertia | Silhouette | Avg Distance |
|---|--------|---------|------------|--------------|
| 2 | 1 | 0.69 | 0.385 | 0.283 |
| 2 | 3 | 0.69 | 0.385 | 0.000 |
| 2 | 10 | 0.69 | 0.367 | 0.000 |
| 3 | 1 | 0.41 | 0.404 | 0.286 |
| 3 | 3 | 0.41 | 0.404 | 0.000 |
| 3 | 10 | 0.41 | 0.404 | 0.000 |
| 4 | 1 | **0.25** | **0.453** | 0.295 |
| 4 | 3 | 0.25 | 0.466 | 0.000 |
| 4 | 10 | 0.25 | 0.453 | 0.000 |
