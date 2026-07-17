# Semi-Supervised Brain Tumor Segmentation

> Brain Tumor Segmentation using Semi-Supervised Learning with **UniMatch** and **iPixMatch** on the **BraTS2020** dataset.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![Medical Imaging](https://img.shields.io/badge/Medical-Imaging-green)
![Semantic Segmentation](https://img.shields.io/badge/Semantic-Segmentation-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## Overview

Accurate brain tumor segmentation is essential for diagnosis, treatment planning, and disease monitoring. However, obtaining pixel-level annotations for medical images is expensive and time-consuming, making semi-supervised learning an attractive alternative.

This project investigates **semi-supervised semantic segmentation** using **UniMatch** and **iPixMatch**, leveraging both labeled and unlabeled MRI scans from the **BraTS2020** dataset. The work was carried out during my **Summer Research Internship at Motilal Nehru National Institute of Technology (MNNIT), Prayagraj** under the project *Generative AI in Medical Image Analysis*.

---

## Objectives

- Perform semantic segmentation of brain tumors from MRI scans.
- Reduce dependence on large labeled datasets using semi-supervised learning.
- Compare UniMatch and iPixMatch under identical training settings.
- Evaluate segmentation performance using Dice Similarity Coefficient.
- Investigate the transferability of the framework to capsule endoscopy images.

---

## Methodology

The project follows a teacher-student semi-supervised learning framework.

### Pipeline

1. Data preprocessing (BraTS2020)
2. Labeled and unlabeled data split
3. UniMatch baseline implementation
4. iPixMatch implementation
5. Model training using consistency regularization
6. Validation using Dice Score
7. Cross-domain validation on capsule endoscopy data

---

## Dataset

**BraTS2020**

- Multi-modal Brain MRI Dataset
- Tumor sub-regions:
  - Whole Tumor (WT)
  - Tumor Core (TC)
  - Enhancing Tumor (ET)

---

## Models Implemented

### UniMatch

- Teacher-Student Framework
- EMA Teacher
- Strong & Weak Augmentations
- Consistency Regularization

---

### iPixMatch

Built upon UniMatch with enhanced pixel-level consistency learning for improved semi-supervised segmentation performance.

---

## Technologies Used

- Python
- PyTorch
- NumPy
- OpenCV
- Albumentations
- Matplotlib
- Google Colab
- Kaggle

---

## Results

### UniMatch

| Metric | Score |
|---------|------:|
| WT Dice | **0.8294** |
| TC Dice | **0.7614** |
| ET Dice | **0.8640** |
| **Mean Dice** | **0.8183** |

---

### iPixMatch

| Metric | Score |
|---------|------:|
| WT Dice | **0.8234** |
| TC Dice | **0.7670** |
| ET Dice | **0.8709** |
| **Mean Dice** | **0.8204** |

---

## Cross-Domain Validation

To evaluate the robustness of the semi-supervised framework, the trained pipeline was also tested on **capsule endoscopy images**.

Since segmentation masks were unavailable for the target dataset, structural consistency, prediction stability, and entropy-based analyses were used to verify that the framework could successfully transfer to a different medical imaging domain.

---

## Repository Structure

```text
Semi-Supervised-Brain-Tumor-Segmentation/
│
├── notebooks/
│   ├── UniMatch.ipynb
│   ├── iPixMatch.ipynb
│   └── Cross_Domain_Validation.ipynb
│
├── assets/
│
├── results/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## Installation

```bash
git clone https://github.com/d-atharw/Semi-Supervised-Brain-Tumor-Segmentation.git

cd Semi-Supervised-Brain-Tumor-Segmentation

pip install -r requirements.txt
```

---

## Future Work

- Weakly-supervised medical image segmentation
- Vision Foundation Models
- Domain adaptation across multiple imaging modalities
- Cross-organ medical image segmentation
- Clinical validation on larger datasets

---

## Acknowledgements

This work was completed during my **Summer Research Internship at Motilal Nehru National Institute of Technology (MNNIT), Prayagraj**, under the guidance of my research supervisor.

---

## License

This project is licensed under the MIT License.
