# MultiMinR

**MultiMinR: A Distance-Based Multivariate Time Series Reduction and Classification Framework**

MultiMinR is a lightweight and interpretable framework for **multivariate time series classification (MTSC)**.  
It combines:

- **segment-level reduction**
- **representative-guided channel weighting**
- **distance-based classification rule**
- **parallel formulation** suitable for CPU/GPU execution

The framework is designed to provide a strong balance between **accuracy**, **efficiency**, and **interpretability**.

---

## Overview

Multivariate time series often contain many channels, and not all of them are equally useful for classification.  
MultiMinR addresses this by reducing each channel into simple segment-level statistics, constructing class representatives, estimating channel relevance through Fisher-based weights, and then performing weighted k-NN classification in a reduced feature space.

The framework preserves the transparency of distance-based classification while reducing computational cost through compact representations and tensorized computation.

---

## Framework

<p align="center">
  <img src="./multiminr_framework.png" alt="MultiMinR framework" width="950"/>
</p>

<p align="center">
  <em>Overview of the MultiMinR framework. Training samples are normalized, reduced into segment-level features, mapped to fixed-length vectors, and used to build the reduced feature bank, class representatives, and channel weights. During inference, the test sample follows the same normalization, reduction, and feature-mapping steps before weighted k-NN assigns the predicted class.</em>
</p>

---

## Main componnents

### 1) Parallel Segment-Level Reduction
Each multivariate time series is divided into non-overlapping segments.  
For each segment, MultiMinR computes simple statistics such as:

- segment mean
- segment dispersion

This gives a compact representation of each channel.

### 2) Class Representatives
For each class and each channel, MultiMinR builds a representative time series using a **PCA-medoid blend**.  
This representative provides a stable reference for measuring channel relevance.

### 3) Representative-Guided Channel Weighting
MultiMinR uses a Fisher-score-based weighting strategy to assign larger importance to more discriminative channels and lower importance to noisy or weak channels.

### 4) Weighted MultiMinR Distance
The final distance between a test sample and a training sample is computed as a **weighted sum of channel-level MinR distances**.

### 5) Weighted k-NN Classification
Classification is performed using **weighted k-nearest neighbors**, where nearer neighbors contribute more strongly to the final prediction.

### 6) Parallel Feature-Space Formulation
The reduced representation is reformulated as a fixed-length feature vector so that distances can be computed efficiently using matrix operations on CPU/GPU.

---

## Repository Contents

```text
.
├── MultiMin.ipynb
├── Multiminr_results.csv
└── multiminr_framework.png
```