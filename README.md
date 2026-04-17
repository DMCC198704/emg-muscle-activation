# EMG Muscle Activation Classification

## Overview

This project analyzes electromyography (EMG) signals from multiple subjects performing different physical movements in order to classify **normal vs abnormal muscle activation patterns** using machine learning.

The dataset consists of 22 subjects (11 normal, 11 abnormal) performing three exercises:

* March (walking)
* Extension (standing posture)
* Flexion (sit-to-stand)

Multiple muscle channels are recorded for each subject, capturing physiological activation signals across movement conditions.

---

## Objective

To determine whether EMG signal patterns can reliably distinguish between normal and abnormal neuromuscular function using supervised learning methods.

---

## Methods

### Data Processing

* Merged raw `.log` / `.txt` EMG files
* Organized data by subject and movement type
* Extracted muscle activation channels

### Feature Analysis

* Time-series visualization of muscle activation
* Group comparisons (normal vs abnormal)
* Statistical summaries (mean trends, variability, IQR)

### Machine Learning Models

* Logistic Regression
* Support Vector Machines (SVM)
* K-Nearest Neighbors (KNN)
* Random Forest
* Ensemble methods (voting / stacking)

---

## Key Insight

Distinct differences in EMG activation patterns can be detected between normal and abnormal subjects, suggesting that machine learning can support early identification of neuromuscular abnormalities.

---

## Applications

* Rehabilitation monitoring
* Clinical movement assessment
* Sports performance analysis
* Biomedical signal classification

---

## Author

Darren McCauley
2025
