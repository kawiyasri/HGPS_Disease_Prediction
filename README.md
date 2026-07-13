# Integrative Radiomic and Genomic Data Analysis for HGPS: A Hybrid CNN–LSTM Model for Disease Prediction

## Overview

This project presents a **Hybrid Deep Learning framework** for predicting **Hutchinson-Gilford Progeria Syndrome (HGPS)** by integrating **radiomic (medical imaging)** and **genomic (gene expression)** data. The proposed system combines the feature extraction capability of **Convolutional Neural Networks (CNN)** with the sequential learning capability of **Long Short-Term Memory (LSTM)** networks to improve disease prediction.

Since publicly available HGPS datasets are extremely limited, the project generates **synthetic radiomic images** and **synthetic genomic data** for model development and evaluation. After prediction, the system automatically generates a **PDF diagnosis report** containing the predicted disease, confidence score, diagnosis summary, and treatment recommendations.

---

## Project Objectives

* Develop a hybrid deep learning model for HGPS prediction.
* Integrate radiomic and genomic features into a unified framework.
* Generate synthetic datasets to simulate rare disease scenarios.
* Produce explainable disease prediction reports.
* Demonstrate multimodal learning for precision medicine.

---

## Features

* Synthetic radiomic image generation
* Synthetic genomic dataset generation
* Hybrid CNN-LSTM architecture
* Multimodal feature fusion
* Binary disease prediction
* Automatic PDF report generation
* Model training and evaluation
* Data preprocessing and normalization
* Visualization of training accuracy and loss

---

## Project Workflow

```
Synthetic Data Generation
            │
            ▼
Data Preprocessing
            │
            ▼
Radiomic Images ─────────► CNN Feature Extractor
                                    │
                                    ▼
Genomic Features ───────► LSTM Feature Extractor
                                    │
                                    ▼
                 Feature Fusion Layer
                                    │
                                    ▼
                    Dense Neural Network
                                    │
                                    ▼
                     Disease Prediction
                                    │
                                    ▼
                PDF Diagnosis Report Generation
```

---

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* OpenCV
* Scikit-Learn
* Matplotlib
* ReportLab

---

## Deep Learning Models Used

### CNN (Convolutional Neural Network)

* Extracts radiomic features from synthetic medical images.
* Learns spatial information such as edges, textures, and image patterns.

### LSTM (Long Short-Term Memory)

* Processes genomic sequences.
* Learns long-term dependencies among gene expression values.

### Feature Fusion

* Combines CNN and LSTM feature vectors.
* Produces a richer representation for disease prediction.

---

## Dataset

### Type

Synthetic Dataset

### Radiomic Dataset

* Generated using NumPy and OpenCV
* Image Resolution: **128 × 128 × 3**
* RGB Images
* Simulated medical imaging data

### Genomic Dataset

* Randomly generated gene expression values
* Approximately **500 genomic features** per sample

### Labels

Binary Classification

* 0 → Healthy
* 1 → HGPS

### Dataset Size

* Number of Samples: **100–1000** (configurable)
* Image Resolution: **128 × 128 × 3**
* Gene Features: **100–500** (configurable)

---

## Data Preprocessing

* Image normalization
* Gene feature normalization using StandardScaler
* Train-Test Split (80:20)
* Reshaping genomic features for LSTM input

---

## Model Architecture

```
Radiomic Images
        │
        ▼
      CNN Layers
        │
        ▼
 Image Feature Vector

                     Feature Fusion
                    ▲
                    │

 Genomic Features
        │
        ▼
     LSTM Layers
        │
        ▼
 Gene Feature Vector

        │
        ▼
 Dense Layers
        │
        ▼
 Sigmoid Output
        │
        ▼
Disease Prediction
```

---

## Training Configuration

| Parameter        | Value               |
| ---------------- | ------------------- |
| Optimizer        | Adam                |
| Loss Function    | Binary Crossentropy |
| Epochs           | 5–20                |
| Batch Size       | 16–32               |
| Validation Split | 10–20%              |

---

## Evaluation Metrics

The model is evaluated using:

* Accuracy
* Training Loss
* Validation Loss
* Validation Accuracy

Future improvements can include:

* Precision
* Recall
* F1-Score
* ROC-AUC
* Confusion Matrix

---

## Output

The model predicts:

* HGPS Positive
* HGPS Negative

It also generates a **PDF Report** containing:

* Disease Prediction
* Prediction Confidence
* Diagnosis Summary
* Treatment Recommendation

Example Output:

```
Disease Prediction Report

Predicted Disease:
HGPS

Prediction Confidence:
91.25%

Diagnosis:
Hutchinson-Gilford Progeria Syndrome

Treatment:
Supportive care
Cardiovascular monitoring
Potential gene therapy
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/HGPS-Hybrid-CNN-LSTM.git
```

Move into the project directory

```bash
cd HGPS-Hybrid-CNN-LSTM
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook HGPS_CODE.ipynb
```

or

```bash
python HGPS_CODE.py
```

---

## Future Scope

* Replace synthetic data with real clinical datasets.
* Implement a true **UNet++** architecture for radiomic feature extraction.
* Integrate Explainable AI techniques such as SHAP or Grad-CAM.
* Extend the framework for multi-disease prediction.
* Deploy as a web application using Streamlit or Flask.
* Integrate with Electronic Health Records (EHR).

---

## Limitations

* Uses synthetic data rather than real patient data.
* Performance depends on simulated patterns.
* Current implementation focuses on binary classification.
* Clinical validation has not been performed.

---

## Applications

* Rare disease prediction
* Precision medicine
* Medical AI research
* Clinical decision support
* Biomedical data analysis

---

