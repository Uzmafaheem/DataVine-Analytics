# DataVine-Analytics
📘 Project Overview

This lab demonstrates the complete machine learning workflow—from data preparation and dimensionality reduction to model implementation, hyperparameter tuning, and evaluation—across three applied business scenarios.
develop prototype solutions using real-world–like datasets that test your ability to apply:

- Classification (k-NN on Wine dataset)

- Recommendation systems (cosine similarity on Chickwts dataset)

- Clustering (K-Means & GMM on USArrests dataset)

  🧩 Datasets and Tasks
## 1. 🍷 Wine Classification System

Goal: Predict wine types based on chemical composition using k-Nearest Neighbors.
Workflow:
Standardize features.
- Apply PCA to retain 95% variance.
- Use GridSearchCV to tune k and distance metrics.
- Train and evaluate the best model with accuracy and classification report.
Key Output:
- Optimal parameters (k, metric)
- PCA components retained
- Model accuracy and confusion matrix

## 2. 🐥 Agricultural Feed Recommendation Engine

Goal: Recommend similar feed types based on chick weight patterns.
Workflow:
Standardize the weight feature.
- Reduce data to one principal component with PCA.
- Compute cosine similarity between feed types.
- Recommend top 3 most similar feeds for each type.
Key Output:
- Feed similarity matrix
- Top-3 feed recommendations

  
## 3. 🗺️ Regional Crime Pattern Analysis

Goal: Identify regional crime clusters across U.S. states.
Workflow:
 - Standardize all numerical features.
 - Select top 3 features based on variance.
 -  Apply PCA (2 components) for visualization.
 -  Determine optimal clusters:
           - K-Means: Elbow method (inertia)
           - GMM: Bayesian Information Criterion (BIC)
- Compare cluster assignments.
Key Output:
- Elbow and BIC plots
- Optimal number of clusters
Cluster visualization in PCA space

## ⚙️ Tools and Libraries
- Python 3.x
- Jupyter Notebook
- Libraries:
    - pandas, numpy, scikit-learn, matplotlib, seaborn
### 🧠 Concepts Covered
- Data cleaning and standardization
- Dimensionality reduction (PCA)
- Supervised learning (k-NN classification)
- Unsupervised learning (K-Means, GMM clustering)
- Recommendation systems (cosine similarity)
- Hyperparameter tuning (GridSearchCV)
- Model evaluation and visualization
