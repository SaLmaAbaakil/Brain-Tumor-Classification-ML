# Brain Tumor Classification Using Machine Learning Techniques

## Overview

This project focuses on brain tumor classification using MRI (Magnetic Resonance Imaging) images and traditional Machine Learning techniques.

It aims to reproduce and extend the methodology presented in the research paper:

**Brain Tumor Classification Using Feature Extraction and Ensemble Learning (2024).**

The proposed approach combines image preprocessing, feature extraction, feature selection, and Machine Learning classification algorithms.

## Objectives

- Reproduce the methodology proposed in the reference paper.
- Extract image features using HOG and DWT.
- Combine and select relevant features.
- Train and evaluate different Machine Learning algorithms.
- Introduce two additional classification algorithms.
- Compare the obtained results with those reported in the original paper.

## Methodology

The project follows these main steps:

1. **Data Exploration:** Explore the MRI dataset and its class distribution.
2. **Preprocessing:** Apply normalization, resizing, cropping, and data augmentation.
3. **Feature Extraction:** Extract features using Histogram of Oriented Gradients (HOG) and Discrete Wavelet Transform (DWT).
4. **Feature Fusion:** Combine HOG and DWT feature vectors.
5. **Feature Selection:** Select relevant features using Random Forest Regressor.
6. **Classification:** Train and compare Machine Learning algorithms.
7. **Evaluation:** Evaluate models using Accuracy, Precision, Recall, and F1-score.

## Classification Algorithms

### Algorithms from the reference paper
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes
- Gradient Boosting
- XGBoost
- Stacking

### Additional Algorithms
To be selected and implemented as an extension of the original research.

## Installation

Clone the repository:

```bash
git clone https://github.com/SaLmaAbaakil/Brain-Tumor-Classification-ML.git
cd brain_tumor
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Dataset

The dataset consists of brain MRI images categorized into two classes:

- **Yes:** MRI images containing a brain tumor.
- **No:** MRI images without a brain tumor.

Dataset source: [Kaggle – Brain MRI Images for Brain Tumor Detection](https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection)

The dataset is not included in this repository. Download it separately and place the images in the `dataset/raw/` directory.

## Evaluation Metrics

The classification models will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score

## Reference

Zine-dine, I., Fahfouh, A., Riffi, J., El Fazazy, K., El Batteoui, I., Mahraz, M. A., & Tairi, H. (2024). *Brain Tumor Classification Using Feature Extraction and Ensemble Learning*. Machine Graphics & Vision, 33(3/4), 3–28.

https://doi.org/10.22630/MGV.2024.33.3.1

## Project Status

Research paper analysis and project setup completed. Implementation and experimental evaluation are in progress.

---

**Academic Project – Machine Learning**