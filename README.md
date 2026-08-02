# EEGNet-LeakageSafe-MotorImagery
Leakage-safe EEGNet implementation for subject-independent left vs. right hand motor imagery classification using the PhysioNet EEG dataset.
# LeakageSafe-EEGNet

A reproducible implementation of **EEGNet** for **subject-independent left vs. right hand motor imagery classification** using the PhysioNet EEG Motor Movement/Imagery Database.

Unlike many existing implementations, this repository emphasizes **leakage-safe evaluation** through group-aware subject splitting, per-subject normalization, and training-only data augmentation, ensuring that reported performance reflects genuine cross-subject generalization.

---

## Highlights

- Subject-wise (group-aware) train/validation/test splitting
- Explicit leakage verification (no subject overlap)
- Band-pass filtering (8–30 Hz)
- Per-subject z-score normalization
- Training-only data augmentation
- Compact EEGNet implementation (TensorFlow/Keras)
- Cross-subject motor imagery classification
- Confusion matrix and classification report generation
- Training and validation visualization

---

## Dataset

- **PhysioNet EEG Motor Movement/Imagery Database**
- Left vs. Right Hand Motor Imagery
- 64 EEG channels
- 70 subjects (after excluding subjects with documented data irregularities)

---

## Pipeline

```
Raw EEG
    │
Band-pass Filter (8–30 Hz)
    │
Subject-wise Train / Validation / Test Split
    │
Per-subject Normalization
    │
Training-only Data Augmentation
    │
EEGNet
    │
Prediction
    │
Evaluation
```

---

## Model

The implementation follows the compact EEGNet architecture consisting of:

- Temporal Convolution
- Depthwise Spatial Convolution
- Separable Convolution
- Batch Normalization
- ELU Activation
- Average Pooling
- Dropout
- Dense Softmax Classifier

---

## Repository Structure

```
LeakageSafe-EEGNet/
│
├── data/
├── preprocessing/
├── models/
├── training/
├── evaluation/
├── figures/
├── notebooks/
├── utils/
├── requirements.txt
└── README.md
```

---

## Results

- Subject-independent evaluation
- Held-out subject testing
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Training & Validation Curves

---

## Requirements

- Python 3.10+
- TensorFlow
- NumPy
- SciPy
- MNE
- scikit-learn
- Matplotlib
- Pandas

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Citation

If you use this repository in your research, please cite:

> Asghar, K., & Zahra, F. *Group-Aware EEGNet: A Leakage-Safe Protocol for Cross-Subject Left-Right Hand Motor Imagery Classification.*

---

## License

This repository is intended for academic and research use.
