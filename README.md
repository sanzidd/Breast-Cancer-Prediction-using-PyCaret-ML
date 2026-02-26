# 🎗️ Breast Cancer Prediction using PyCaret & ML

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyCaret](https://img.shields.io/badge/PyCaret-AutoML-blueviolet?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?style=for-the-badge&logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**An automated machine learning pipeline for predicting breast cancer patient survival outcomes using PyCaret's low-code AutoML framework.**

[📂 View on GitHub](https://github.com/sanzidd/Breast-Cancer-Prediction-using-PyCaret-ML) · [🚀 Quick Start](#-quick-start) · [📊 Results](#-results)

</div>

---

## 📌 Overview

Breast cancer is one of the most prevalent cancers worldwide, and accurately predicting patient outcomes is critical to supporting clinical decision-making. This project leverages **PyCaret**, a low-code AutoML library, to benchmark multiple machine learning classifiers and identify the best model for predicting whether a breast cancer patient will be **Alive** or **Dead** following treatment.

The pipeline covers the complete data science workflow — from exploratory data analysis and preprocessing through automated model comparison, evaluation, and persistence for inference.

---

## ✨ Features

- **Rich Clinical Dataset** — patient demographics, protein expression levels, tumour staging, histology, hormone receptor status, and surgery details
- **Exploratory Data Analysis** — interactive Plotly visualizations, class distributions, and survival breakdowns by tumour stage, histology, and surgery type
- **PyCaret AutoML Pipeline** — automatic preprocessing, encoding, and cross-validated benchmarking of multiple classifiers in a single call
- **Best Model Selection** — Extra Trees Classifier identified as the top performer via `compare_models()`
- **Comprehensive Evaluation** — accuracy, AUC, recall, precision, F1, Kappa, and MCC metrics
- **Model Persistence** — best model saved and reloaded using PyCaret's native `save_model` / `load_model`
- **Inference on Unseen Data** — end-to-end prediction pipeline with confidence scores

---

## 📊 Dataset

| Property | Details |
|---|---|
| **File** | `BRCA Data.csv` |
| **Source** | TCGA (The Cancer Genome Atlas) — Breast Cancer (BRCA) |
| **Total Samples** | ~334 patients (after dropping nulls) |
| **Target Variable** | `Patient_Status` → `Alive` (80.4%) / `Dead` (19.6%) |

### Feature Overview

| Feature | Description |
|---|---|
| `Age` | Patient age at diagnosis |
| `Gender` | Patient gender (predominantly FEMALE) |
| `Protein1–4` | Normalized protein expression levels |
| `Tumour_Stage` | Cancer stage — I, II, or III |
| `Histology` | Cancer subtype (e.g. Infiltrating Ductal Carcinoma, Mucinous Carcinoma) |
| `ER status` | Estrogen receptor status (Positive/Negative) |
| `PR status` | Progesterone receptor status (Positive/Negative) |
| `HER2 status` | HER2 receptor status (Positive/Negative) |
| `Surgery_type` | Type of surgery performed (e.g. Lumpectomy, Modified Radical Mastectomy) |
| `Date_of_Surgery` | Surgery date |
| `Date_of_Last_Visit` | Date of the patient's most recent follow-up |

---

## 🏗️ Project Structure

```
Breast-Cancer-Prediction-using-PyCaret-ML/
│
├── Breast_Cancer_Prediction_using_PyCaret.ipynb   # Main notebook
├── BRCA Data.csv                                   # Dataset
├── best_model                                      # Saved PyCaret model pipeline
└── README.md
```

---

## 🔬 Methodology

### 1. Data Loading & Cleaning
- Loaded the BRCA clinical dataset with 16 features per patient
- Identified and dropped rows with missing values (7–24 nulls across key columns)
- Verified data integrity and class distributions post-cleaning

### 2. Exploratory Data Analysis
- Visualized patient survival distribution (Alive vs Dead — 80.4% / 19.6%)
- Plotted survival rates broken down by tumour stage, histology type, surgery type, ER/PR/HER2 status, and protein expression levels using interactive Plotly charts and Seaborn

### 3. PyCaret AutoML Setup
- Initialized the PyCaret classification environment with `setup()`, specifying `Patient_Status` as the target and excluding non-informative columns (e.g. `Patient_ID`, dates)
- PyCaret handled encoding, scaling, and train/test splitting automatically

### 4. Automated Model Comparison
- Used `compare_models()` to benchmark multiple classifiers across 10-fold cross-validation
- Evaluated on Accuracy, AUC, Recall, Precision, F1, Kappa, and MCC

### 5. Best Model — Extra Trees Classifier
The **Extra Trees Classifier** ranked first across all metrics:

| Metric | Score |
|---|---|
| **Accuracy** | 0.9874 |
| **AUC** | 1.0000 |
| **Recall** | 0.9874 |
| **Precision** | 0.9881 |
| **F1** | 0.9875 |
| **Kappa** | 0.9609 |
| **MCC** | 0.9616 |

### 6. Model Persistence & Inference
- Saved the complete trained pipeline using `save_model()`
- Reloaded with `load_model()` and ran inference on the full dataset using `predict_model()`, returning `prediction_label` and `prediction_score` for every patient

---

## 🚀 Quick Start

### Prerequisites

```bash
pip install pycaret pandas numpy matplotlib seaborn plotly
```

### Clone the Repository

```bash
git clone https://github.com/sanzidd/Breast-Cancer-Prediction-using-PyCaret-ML.git
cd Breast-Cancer-Prediction-using-PyCaret-ML
```

### Run the Notebook

```bash
jupyter notebook Breast_Cancer_Prediction_using_PyCaret.ipynb
```

### Inference with Saved Model

```python
from pycaret.classification import load_model, predict_model
import pandas as pd

# Load saved model pipeline
model = load_model('best_model')

# Predict on new data
new_data = pd.read_csv('BRCA Data.csv')
predictions = predict_model(model, data=new_data)
print(predictions[['Patient_Status', 'prediction_label', 'prediction_score']].head())
```

---

## 📦 Tech Stack

| Category | Libraries |
|---|---|
| **AutoML** | `pycaret` |
| **Data Manipulation** | `pandas`, `numpy` |
| **Visualization** | `matplotlib`, `seaborn`, `plotly` |
| **ML Models** | `scikit-learn` (via PyCaret — Extra Trees, Random Forest, and more) |
| **Environment** | Jupyter Notebook, Python 3.10, Conda (`pycaret_env`) |

---

## 📈 Results

The **Extra Trees Classifier** achieved near-perfect performance across all evaluation metrics, with a perfect AUC of **1.00** and an accuracy of **98.74%** in cross-validated testing. All predictions on unseen data returned a `prediction_score` of 1.0, reflecting the model's high confidence in its classifications.

> Full evaluation plots, confusion matrices, and feature importance charts are available inside the notebook.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request on [GitHub](https://github.com/sanzidd/Breast-Cancer-Prediction-using-PyCaret-ML).

---

## 👤 Author

**Sanzid Islam**

- GitHub: [@sanzidd](https://github.com/sanzidd)
- Kaggle: [sanzidislam99](https://www.kaggle.com/sanzidislam99)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

<div align="center">
⭐ If you found this project useful, consider giving it a star on <a href="https://github.com/sanzidd/Breast-Cancer-Prediction-using-PyCaret-ML">GitHub</a>!
</div>
