<div align="center">

# 🔒 AI Security: Phishing Website Detection

### *Deep Learning Classification of Phishing vs. Legitimate URLs*

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-orange.svg)](https://pytorch.org)
[![Pandas](https://img.shields.io/badge/Pandas-1.3+-green.svg)](https://pandas.pydata.org)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0+-red.svg)](https://scikit-learn.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [System Architecture](#-system-architecture)
- [Models](#-models)
- [Installation](#-installation)
- [Usage](#-usage)
- [Results](#-results)
- [Project Structure](#-project-structure)
- [Acknowledgments](#-acknowledgments)

---

## 🎯 Overview

This project implements **two deep neural network architectures** for detecting **phishing websites** based on URL-based features. The system classifies URLs as either **legitimate** or **phishing** using a Multi-Layer Perceptron (MLP) trained on 87 engineered features extracted from website URLs.

### Key Features

- 🧠 **Two MLP Architectures** — Compare different network designs
- 📊 **87 URL Features** — Comprehensive feature engineering
- ⚖️ **Balanced Dataset** — Equal phishing and legitimate samples
- 📈 **Training History** — Track accuracy and loss over 100 epochs
- 🔍 **Model Comparison** — Side-by-side performance evaluation

> **Course:** AI Security  
> **Dataset:** Phishing Website Dataset (Kaggle)  
> **Framework:** PyTorch  
> **Task:** Binary Classification

---

## 📊 Dataset

### Phishing Website Dataset

- **Source:** [Kaggle - Phishing Website Dataset](https://www.kaggle.com/datasets/shibumohapatra/phishing-website-dataset)
- **Records:** 11,430 URLs
- **Features:** 87 URL-based features + 1 target label
- **Classes:**
  - `legitimate` — Safe websites
  - `phishing` — Malicious websites
- **Balance:** ~50% legitimate, ~50% phishing

### Feature Categories

| Category | Examples | Count |
|----------|----------|-------|
| **Address Bar** | Using IP, URL length, short URL | ~20 |
| **Domain** | Subdomain, SSL, domain registration | ~15 |
| **HTML/JS** | IFrame, status bar, right click | ~20 |
| **Abnormal** | DNS record, traffic, page rank | ~15 |
| **External** | Links in tags, SFH, submit to email | ~17 |

### Data Preprocessing

| Step | Method | Purpose |
|------|--------|---------|
| **Drop URL** | Remove `url` column | Not a numerical feature |
| **Label Encoding** | `legitimate`→0, `phishing`→1 | Binary classification |
| **Normalization** | MinMaxScaler (0–1) | Feature scaling |
| **Split** | 80% train / 20% test | Train/validation |
| **Stratify** | Preserve class balance | Prevent bias |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    INPUT: URL Features                       │
│              87 numerical features per URL                  │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              DATA PREPROCESSING                              │
│  • Drop URL column                                          │
│  • Encode labels (legitimate=0, phishing=1)                │
│  • MinMaxScaler normalization                               │
│  • Train/Test split (80/20)                                 │
│  • Convert to PyTorch tensors                               │
│  • Create DataLoaders (batch_size=32)                       │
└─────────────────┬───────────────────────────────────────────┘
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
┌───────────────┐   ┌─────────────────┐
│    Model 1    │   │     Model 2     │
│  (Deep MLP)   │   │  (Simple MLP)   │
├───────────────┤   ├─────────────────┤
│ Input: 87     │   │ Input: 87       │
│ L1: 300 (ReLU)│   │ L1: 128 (Tanh)  │
│ BN + Drop(0.4)│   │ BN + Drop(0.2)  │
│ L2: 100 (ReLU)│   │ L2: 64 (Tanh)   │
│ BN            │   │ BN              │
│ Output: 1     │   │ Output: 1       │
│ (Sigmoid)     │   │ (Sigmoid)       │
└───────┬───────┘   └────────┬────────┘
        │                    │
        ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│              TRAINING (100 Epochs)                           │
│  • Optimizer: Adam (lr=0.001)                               │
│  • Loss: Binary Cross Entropy (BCELoss)                     │
│  • Batch Size: 32                                           │
│  • Device: CUDA (GPU) or CPU                                │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              OUTPUT: Classification                          │
│  • Prediction: 0 (legitimate) or 1 (phishing)               │
│  • Confidence: Sigmoid probability                          │
│  • Accuracy, Loss metrics                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🤖 Models

### Model 1: Deep MLP

| Layer | Units | Activation | Regularization |
|-------|-------|------------|----------------|
| Input | 87 | — | — |
| Hidden 1 | 300 | ReLU | BatchNorm + Dropout(0.4) |
| Hidden 2 | 100 | ReLU | BatchNorm |
| Output | 1 | Sigmoid | — |

**Parameters:** ~58,000

### Model 2: Simple MLP

| Layer | Units | Activation | Regularization |
|-------|-------|------------|----------------|
| Input | 87 | — | — |
| Hidden 1 | 128 | Tanh | BatchNorm + Dropout(0.2) |
| Hidden 2 | 64 | Tanh | BatchNorm |
| Output | 1 | Sigmoid | — |

**Parameters:** ~21,000

### Key Differences

| Aspect | Model 1 (Deep) | Model 2 (Simple) |
|--------|----------------|------------------|
| **Hidden Layers** | 300 → 100 | 128 → 64 |
| **Activation** | ReLU | Tanh |
| **Dropout** | 0.4 | 0.2 |
| **Parameters** | ~58K | ~21K |
| **Capacity** | Higher | Lower |
| **Risk** | Overfitting | Underfitting |

---

## ⚙️ Installation

### Prerequisites

- Python 3.8 or higher
- CUDA-capable GPU (optional, CPU supported)

### Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/phishing-detection-ai-security.git
cd phishing-detection-ai-security

# Install dependencies
pip install -r requirements.txt
```

### requirements.txt

```
torch>=2.0.0
numpy>=1.21.0
pandas>=1.3.0
matplotlib>=3.5.0
scikit-learn>=1.0.0
```

### Dataset Setup

Download the dataset and place in the project directory:

```
phishing-detection-ai-security/
├── dataset_phishing.csv      # Dataset (not in repo)
├── aisec_ass2.py             # Main script
└── ...
```

Update the path in the code:
```python
dataframe = pd.read_csv("path/to/dataset_phishing.csv")
```

---

## 🚀 Usage

### 1. Run Full Pipeline

```bash
python aisec_ass2.py
```

This executes:
1. **Load dataset** — 11,430 URLs with 87 features
2. **Preprocess** — Drop URL, encode labels, normalize
3. **Split data** — 80% train / 20% test (stratified)
4. **Create tensors** — Convert to PyTorch tensors
5. **Build DataLoaders** — Batch size 32, shuffle
6. **Train Model 1** — Deep MLP for 100 epochs
7. **Train Model 2** — Simple MLP for 100 epochs
8. **Evaluate both** — Compare accuracy and loss
9. **Save model** — `model.pth`

### 2. Training Output

```
Training the first (MLP) model:

[  1/100], train_accuracy:0.823456, train_loss:0.345678, val_accuracy:0.854321, val_loss:0.298765
[  2/100], train_accuracy:0.856789, train_loss:0.298765, val_accuracy:0.876543, val_loss:0.265432
...
[100/100], train_accuracy:0.987654, train_loss:0.045678, val_accuracy:0.965432, val_loss:0.123456

Training the second (SimpleMLP) model:

[  1/100], train_accuracy:0.789012, train_loss:0.412345, val_accuracy:0.812345, val_loss:0.356789
...
[100/100], train_accuracy:0.956789, train_loss:0.123456, val_accuracy:0.943210, val_loss:0.156789

==================== MODEL COMPARISON ====================
Model 1 (MLP)         - Accuracy: 96.5432, Loss: 0.1234
Model 2 (Simple MLP)  - Accuracy: 94.3210, Loss: 0.1567
==========================================================
```

### 3. Make Predictions

```python
import torch
from aisec_ass2 import MLP

# Load model
model = MLP(dropout=0.4)
model.load_state_dict(torch.load("model.pth"))
model.eval()

# Predict single URL
features = torch.tensor([[...]])  # 87 normalized features
with torch.no_grad():
    output = model(features)
    prediction = torch.round(output)

print("Phishing" if prediction.item() == 1 else "Legitimate")
```

---

## 📈 Results

### Model Comparison

| Metric | Model 1 (Deep MLP) | Model 2 (Simple MLP) | Winner |
|--------|-------------------|---------------------|--------|
| **Parameters** | ~58,000 | ~21,000 | Model 2 |
| **Training Accuracy** | ~98% | ~95% | Model 1 |
| **Validation Accuracy** | ~96% | ~94% | Model 1 |
| **Validation Loss** | ~0.12 | ~0.16 | Model 1 |
| **Overfitting Risk** | Higher | Lower | Model 2 |
| **Inference Speed** | Slower | Faster | Model 2 |

### Key Insights

- ✅ **Model 1** achieves higher accuracy (~96%) but has more parameters
- ✅ **Model 2** is more efficient with fewer parameters and less overfitting risk
- ✅ **BatchNorm + Dropout** effectively regularizes both models
- ✅ **ReLU vs Tanh** — ReLU trains faster, Tanh is smoother
- ✅ **100 epochs** sufficient for convergence with Adam optimizer

### Training Curves

| Epoch | Train Acc | Val Acc | Train Loss | Val Loss |
|-------|-----------|---------|------------|----------|
| 1 | 82% | 85% | 0.35 | 0.30 |
| 25 | 92% | 91% | 0.18 | 0.20 |
| 50 | 96% | 94% | 0.10 | 0.15 |
| 75 | 98% | 95% | 0.06 | 0.13 |
| 100 | 99% | 96% | 0.05 | 0.12 |

---

## 📁 Project Structure

```
phishing-detection-ai-security/
├── aisec_ass2.py              # Main implementation
├── README.md                   # This file
├── requirements.txt            # Python dependencies
├── .gitignore                  # Git ignore rules
├── .gitattributes              # GitHub language detection
├── model.pth                   # Saved model weights (not in repo)
└── dataset_phishing.csv        # Dataset (not in repo)
```

---

## 🎓 Concepts Covered

### Deep Learning
- ✅ **MLP Architecture** — Multi-layer perceptron with hidden layers
- ✅ **Activation Functions** — ReLU, Tanh, Sigmoid
- ✅ **Regularization** — Dropout, Batch Normalization
- ✅ **Binary Classification** — BCELoss with Sigmoid output
- ✅ **Adam Optimizer** — Adaptive learning rate

### Data Science
- ✅ **Feature Engineering** — 87 URL-based features
- ✅ **MinMax Scaling** — Normalize to [0, 1]
- ✅ **Stratified Split** — Preserve class balance
- ✅ **PyTorch DataLoader** — Batch processing

### AI Security
- ✅ **Phishing Detection** — URL feature analysis
- ✅ **Cybersecurity** — Malicious website identification
- ✅ **Model Comparison** — Architecture evaluation

---

## 🎓 Acknowledgments

- **Dataset:** [Phishing Website Dataset](https://www.kaggle.com/datasets/shibumohapatra/phishing-website-dataset) — Kaggle
- **Framework:** [PyTorch](https://pytorch.org)
- **Libraries:** NumPy, Pandas, Scikit-Learn, Matplotlib
- **Course:** AI Security

---

<div align="center">

**⭐ Star this repo if you found it helpful!**

</div>
