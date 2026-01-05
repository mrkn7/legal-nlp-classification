# Turkish Legal Clustering-Aware Text Classification

This repository provides a comprehensive benchmarking framework for large-scale
classification of Turkish legal documents, integrating exploratory data analysis,
unsupervised structure discovery, and supervised learning.

The framework is designed to address the unique challenges of Turkish legal text,
including morphological richness, institutional heterogeneity, and extreme class
imbalance.


## 📌 Key Contributions

- Large-scale analysis of judicial and legislative Turkish legal corpora
- Extensive benchmarking of 8 classification algorithms
- Proposal of a novel **Cluster-Feature SVM** architecture
- Empirical demonstration of the limitations of accuracy under class imbalance
- Detailed appendix-level analyses for transparency and reproducibility

## 📊 Datasets

The repository supports two main corpora:

### Judicial Corpus
- Targets: **Chamber**, **Court**
- Characteristics: High lexical diversity, long documents, severe class imbalance

### Legislative Corpus
- Target: **Document Type**
- Characteristics: More standardized language, lower lexical variability

> ⚠️ Due to legal and privacy constraints, raw datasets are not publicly released.
> Processed feature representations and experimental scripts are provided for
> reproducibility.


## 🧠 Methodology Overview

1. **Exploratory Data Analysis (EDA)**
   - Token-level, sentence-level, and document-level statistics
   - Vocabulary richness and institutional style analysis

2. **Clustering Analysis**
   - Classical methods (K-Means, Agglomerative)
   - Deep clustering (Autoencoder + K-Means)
   - Optimal cluster selection (Judicial: K=4, Legislative: K=2)

3. **Classification Models**
   - Naive Bayes
   - Logistic Regression
   - Random Forest (SVD)
   - Gradient Boosting (SVD)
   - LDA / QDA (SVD)
   - Hard and Soft Mixture-of-Experts
   - **Cluster-Feature SVM (Proposed)**

4. **Evaluation**
   - Accuracy and Macro-F1
   - Confusion matrices
   - Chamber- and court-level detailed analysis


## 🏆 Main Results

The proposed **Cluster-Feature SVM** consistently outperforms baseline and
state-of-the-art models across all tasks, achieving superior Macro-F1 scores
and significantly improved minority-class recall.

These results demonstrate the importance of preserving high-dimensional
representations and explicitly modeling latent corpus structure.

