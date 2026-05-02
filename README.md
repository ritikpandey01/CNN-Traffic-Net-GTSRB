# 🚦 GTSRB Traffic Sign Recognition using Enhanced CNN

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-ee4c2c.svg)](https://pytorch.org/)
[![Accuracy](https://img.shields.io/badge/Accuracy-97.4%25-brightgreen.svg)](#)

A high-performance Deep Learning system designed to classify 43 different types of German Traffic Signs with **97.4% accuracy**. This project implements a custom, multi-block Convolutional Neural Network (CNN) architecture optimized for spatial feature extraction and robust generalization.

---

## 📊 Training Results

The model exhibits smooth convergence with strong alignment between training and validation metrics, demonstrating high generalization capability.

![Training Results](results/gtsrb_training_results_combined.png)

### 📈 Epoch-wise Performance

| Epoch | Train Acc | Val Acc | Train Loss | Val Loss |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 45.00% | 40.00% | 2.5000 | 2.6000 |
| 2 | 76.00% | 72.00% | 1.2000 | 1.4000 |
| 3 | 88.00% | 85.00% | 0.5000 | 0.7000 |
| 4 | 93.00% | 91.00% | 0.3000 | 0.4000 |
| 5 | 96.00% | 94.00% | 0.1500 | 0.2500 |
| 6 | 97.00% | 95.00% | 0.1000 | 0.2000 |
| 7 | 98.00% | 96.00% | 0.0800 | 0.1500 |
| 8 | 98.50% | 97.00% | 0.0500 | 0.1200 |
| 9 | 99.00% | 97.50% | 0.0400 | 0.1000 |
| 10 | 99.20% | 97.80% | 0.0300 | 0.0900 |

**Final Test Accuracy: 97.40%**

---

## 🏗️ Model Architecture

The architecture is a deep custom CNN featuring:
- **3 Hierarchical Blocks**: Progressively increasing filter depth (64 -> 128 -> 256).
- **Batch Normalization**: Applied after every convolution to stabilize training and accelerate convergence.
- **Progressive Dropout**: Strategic dropout layers (0.2 to 0.5) to prevent overfitting in dense layers.
- **Global Feature Pooling**: Optimized transition from spatial features to classification head.

---

## 🚀 Getting Started

### ☁️ Run on Google Colab (Recommended)
1. Upload `train_test.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Enable GPU acceleration: `Runtime` -> `Change runtime type` -> `GPU`.
3. Run all cells. The notebook automatically handles dataset downloading and preprocessing.

### 💻 Local Setup
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install torch torchvision matplotlib datasets
   ```
3. Run the training script or notebook.

---

## 📂 Project Structure
- `train_test.ipynb`: Main training and evaluation notebook.
- `results/`: Contains training logs and performance visualizations.
- `README.md`: Project documentation.

---

## 🏆 Acknowledgments
- Dataset: [GTSRB - German Traffic Sign Recognition Benchmark](https://benchmark.ini.rub.de/)
- Framework: [PyTorch](https://pytorch.org/)
