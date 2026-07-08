# Diabetic Retinopathy Grading using Vision Transformers

## University of Surrey | MSc Artificial Intelligence

---

# Overview

This project investigates automated diabetic retinopathy (DR) grading using state-of-the-art deep learning and Vision Transformer architectures. The objective is to accurately classify retinal fundus images into different diabetic retinopathy severity levels while comparing convolutional neural networks (CNNs) and transformer-based models.

The project evaluates multiple modern architectures and investigates preprocessing techniques, class imbalance handling, explainable AI, and comprehensive model evaluation.

---

# Objectives

- Develop an automated diabetic retinopathy grading system.
- Compare CNN and Vision Transformer architectures.
- Improve classification performance using advanced preprocessing.
- Address class imbalance using weighted sampling and focal loss.
- Interpret model predictions using Explainable AI techniques.

---

# Models Evaluated

## CNN Models
- EfficientNet-B4
- MobileNetV3

## Vision Transformer Models
- Vision Transformer (ViT)
- DeiT III
- Swin Transformer V2
- DINOv2

---

# Data Preprocessing

The preprocessing pipeline includes:

- Image resizing
- Image normalization
- Border removal
- Contrast enhancement (CLAHE)
- Data augmentation
- Train / Validation / Test split

---

# Techniques Used

- Deep Learning
- Computer Vision
- Vision Transformers
- Transfer Learning
- Weighted Random Sampling
- Focal Loss
- Hyperparameter Tuning
- Explainable AI (Grad-CAM)

---

# Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

# Repository Structure

```
├── data_preprocessing.ipynb
├── efficientnet_b4_nb1_2phase_wrs_focal.ipynb
├── Deit III Final Exp 1 to 11.ipynb
├── README.md
```

---

# Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- Macro F1-score
- Quadratic Weighted Kappa (QWK)
- ROC Curve
- Confusion Matrix

---

# Explainable AI

Model predictions were analysed using:

- Grad-CAM visualisations
- Feature activation analysis
- Error analysis

---

# Key Contributions

This project demonstrates:

- Comparison of multiple state-of-the-art Vision Transformer architectures.
- End-to-end diabetic retinopathy classification pipeline.
- Class imbalance handling using focal loss and weighted sampling.
- Comprehensive evaluation using multiple performance metrics.
- Explainability through Grad-CAM visualisations.

---

# Project Type

University of Surrey MSc Artificial Intelligence Coursework

---

# Author

**Anil Emanuel**

MSc Artificial Intelligence

University of Surrey

GitHub: https://github.com/aneelemanuel-lang
