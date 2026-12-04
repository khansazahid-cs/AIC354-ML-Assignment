# AIC354-ML-Assignment

**Course:** Machine Learning Fundamentals (AIC354)
**Institution:** COMSATS University Islamabad, Sahiwal Campus
**Programme:** SP24 BCS
**Author:** Khansa Zahid (SP24-BCS-045)
**Assignment:** No. 3, Implementation and Evaluation of Machine Learning Algorithms

[LinkedIn](https://www.linkedin.com/in/khansa-zahid-a09445309/) | [GitHub](https://github.com/khansazahidcs-crypto)

## Repository Structure

```
AIC354-ML-Assignment/
├── README.md
├── Assignment-03.pdf
└── Images/
    ├── Clustering.png
    └── ANN-Backpropagation.png
```

## Introduction

### Clustering
Clustering is an unsupervised learning technique that groups similar data points without using labels. This assignment covers three algorithms:
- **K-Means:** assigns points to K centroids and refines them iteratively.
- **Hierarchical clustering:** builds a dendrogram of nested clusters.
- **DBSCAN:** groups points by density and marks outliers as noise.

![Clustering](Images/Clustering.png)

### Artificial Neural Networks and Backpropagation
An ANN is made of layers of neurons connected by weights, with biases and activation functions adding flexibility and non-linearity. Training works in a loop:
1. **Forward propagation** produces a prediction.
2. **Loss function** measures the error.
3. **Backpropagation** computes gradients using the chain rule.
4. **Gradient descent** updates the weights and biases.

![ANN and Backpropagation](Images/ANN-Backpropagation.png)

## Summary of Concepts Learned

- Choosing K with the Elbow Method and Silhouette Score
- Why DBSCAN suits irregular shapes and outlier detection (epsilon, MinPts, core, border and noise points)
- Reading a dendrogram and the effect of single vs complete linkage
- The roles of weights, bias and activation functions
- How loss and gradients drive learning, and how the learning rate affects training

## Assignment

The completed answers are in [Assignment-03.pdf](Assignment-03.pdf).
