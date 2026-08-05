# Standardized Molecular Fingerprints Enable Reliable Classification Across Chemically Diverse Polymer Families

This repository contains the Python implementation, processed molecular fingerprint dataset, and reproducible workflow used in the research paper:

> **Standardized Molecular Fingerprints Enable Reliable Classification Across Chemically Diverse Polymer Families**

## Abstract

Reliable molecular classification across chemically diverse polymer families remains a fundamental challenge in polymer informatics. This work evaluates whether a single standardized molecular representation—Extended Connectivity Fingerprints (ECFP4)—can accurately distinguish chemically different polymer families using supervised machine learning.

A curated dataset of **20,609 polymer molecules** representing **peptides**, **plastics**, and **oligosaccharides** was converted into **2048-bit ECFP4 molecular fingerprints** and evaluated using five machine learning algorithms:

- Random Forest (RF)
- Support Vector Machine (SVM)
- k-Nearest Neighbors (KNN)
- Extra Trees (ET)
- Extreme Gradient Boosting (XGBoost)

The framework was validated using:

- Independent Test Set
- Five-Fold Stratified Cross Validation
- Duplicate-Aware Validation
- Probability Calibration
- Principal Component Analysis (PCA)
- Permutation Feature Importance
- Computational Efficiency Analysis

---

## Key Results

| Model | Accuracy |
|--------|---------:|
| Random Forest | 1.0000 |
| Support Vector Machine | 1.0000 |
| Extra Trees | 1.0000 |
| XGBoost | 1.0000 |
| k-Nearest Neighbors | 0.9956 |

Among all classifiers, **XGBoost** produced the lowest Log Loss and the best probability calibration while maintaining perfect classification accuracy.

---

## Repository Structure

```
.
├── Polymer_Q1_FINAL_Corrected_Whole_Dataset.ipynb
├── Processed_Dataset.csv
├── Figures/
├── README.md
├── requirements.txt
└── LICENSE
```

---

## Dataset

The processed dataset consists of:

- **20,609 polymer molecules**
- Three polymer families:
  - Peptides
  - Plastics
  - Oligosaccharides

Each molecule is represented using:

- Canonical SMILES
- Morgan Fingerprints (ECFP4)
- Radius = 2
- Fingerprint Length = 2048 bits

---

## Machine Learning Models

The following algorithms were evaluated:

- Random Forest
- Support Vector Machine
- k-Nearest Neighbors
- Extra Trees
- XGBoost

Performance was assessed using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Log Loss
- Brier Score

---

## Requirements

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Example requirements:

```
numpy
pandas
matplotlib
scikit-learn
xgboost
rdkit
jupyter
```

---

## Running the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Polymer_Q1_FINAL_Corrected_Whole_Dataset.ipynb
```

Run all cells sequentially to reproduce the experiments.

---

## Reproducibility

The notebook reproduces:

- Data preprocessing
- ECFP4 fingerprint generation
- Model training
- Independent testing
- Cross-validation
- Duplicate-aware validation
- ROC analysis
- PCA visualization
- Feature importance analysis
- Computational efficiency evaluation

---


## License

This repository is released under the MIT License unless otherwise specified.

---

## Contact

**Dr. Alok Singh Chauhan**

Email: alok.chauhan@galgotiasuniversity.edu.in
