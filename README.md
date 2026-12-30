# Knowledge Distillation Under Distribution Shift

## Overview

This research project investigates the effectiveness of Knowledge Distillation (KD) under distribution shifts, focusing on model robustness, generalization, and learned feature representations.

The study compares teacher and student models trained using different supervision strategies to examine how knowledge transfer influences performance under changing data distributions.

## Research Objectives

- Investigate teacher-student knowledge transfer.
- Compare soft-target and ground-truth supervision.
- Evaluate model robustness under distribution shifts.
- Analyze out-of-distribution (OOD) generalization.
- Study representation similarity using Centered Kernel Alignment (CKA).
- Examine the influence of distillation temperature on model performance.

## Technologies and Frameworks

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Jupyter Notebook
- Centered Kernel Alignment (CKA)

## Datasets

The research considers the following benchmark datasets:

| Dataset | Description |
|---|---|
| CIFAR-10 | Image classification across 10 classes |
| CIFAR-100 | Image classification across 100 classes |
| SVHN | Street View House Numbers dataset |

## Methodology

The experimental framework consists of:

1. Teacher model training and evaluation.
2. Student model training using knowledge distillation.
3. Student model training using ground-truth supervision.
4. Data augmentation and distribution shift analysis.
5. Comparative model performance evaluation.
6. Feature representation analysis using CKA.

## Evaluation Metrics

- Classification accuracy
- Training and evaluation loss
- Prediction distributions
- Out-of-distribution generalization
- Centered Kernel Alignment (CKA)

## Repository Structure

```text
knowledge-distillation-under-distribution-shift/
├── atdl-t-20 (1).ipynb
├── atdl-t-40 (1).ipynb
├── Outputs_T-20 (1).zip
├── Outputs_T-40 (1).zip
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/KshitiAnilKumar/knowledge-distillation-under-distribution-shift.git
cd knowledge-distillation-under-distribution-shift
```

Open the Jupyter notebooks to explore the experimental implementations. Extract the corresponding output archives to examine the saved experimental results.

## Research Relevance

This project explores fundamental challenges in modern machine learning, including:

- Model compression and knowledge transfer
- Reliable machine learning
- Model robustness
- Distribution shift
- Representation learning
- Experimental model evaluation

## Author

**Kshiti Anil Kumar**

B.Tech. (Hons.) Computer Science and Engineering  
Major: Data Science | Minor: Finance  
Vidyashilp University, Bengaluru, India

[GitHub](https://github.com/KshitiAnilKumar) | [LinkedIn](https://linkedin.com/in/kshitianilkumar)
