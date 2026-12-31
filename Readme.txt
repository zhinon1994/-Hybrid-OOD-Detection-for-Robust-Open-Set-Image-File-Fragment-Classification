# 🔬Hybrid OOD Detection for Robust Open-Set Image File Fragment Classification

**An Open-Set Recognition Framework for Robust Image File Fragment Classification**

---

## 🚧 Project Status

**Research Implementation – Under Development**

This repository provides the implementation of a hybrid open-set recognition framework for image file fragment classification. The framework combines deep learning-based classification with multiple Out-of-Distribution (OOD) detection strategies to improve the identification of unknown and previously unseen file fragments.

The repository is being organized to support reproducibility, systematic evaluation, and further research.

---

## 🧠 Overview

Reliable classification of image file fragments is a challenging task in digital forensics, particularly when dealing with incomplete, unstructured, or previously unseen data.

This project presents a hybrid OOD detection framework designed to distinguish between known image fragment classes and unknown samples that do not belong to the training distribution.

The proposed approach integrates **deep learning and machine learning classifiers** with complementary OOD detection techniques to improve open-set recognition performance.

The framework investigates the combination of:

- **Maximum Softmax Probability (MSP):** A confidence-based approach for identifying potentially unknown samples.
- **Mahalanobis Distance:** A feature-space-based method for measuring the deviation of samples from known class distributions.
- **POD-based Detection:** An additional OOD detection strategy incorporated into the proposed framework.

The classification pipeline considers both **Convolutional Recurrent Neural Networks (CRNN)** and **Random Forest (RF)** models.

---

## 🏗️ Framework Architecture

The proposed framework consists of three main components:



### 1️⃣ Feature Extraction and Classification

Extracts discriminative representations from image file fragments and performs initial classification using the selected classification models.

Supported classifiers include:

- Convolutional Recurrent Neural Network (CRNN)
- Random Forest (RF)

### 2️⃣ Out-of-Distribution Detection

Evaluates whether an input sample belongs to the known data distribution using complementary detection strategies.

The implemented detection methods include:

- Maximum Softmax Probability (MSP)
- Mahalanobis Distance
- POD-based OOD Detection

### 3️⃣ Decision and Evaluation

Combines the classification and OOD detection outputs to distinguish between known and unknown samples.

The framework is evaluated using quantitative performance metrics and comparative experiments to investigate the effectiveness of the proposed detection strategies.

---

## 📊 Experimental Evaluation

The experimental evaluation focuses on assessing the ability of the framework to distinguish known samples from out-of-distribution instances.

The evaluation considers:

- Performance comparison across different OOD detection methods.
- Comparison of CRNN and Random Forest classifiers.
- Analysis of different OOD detection configurations.
- Evaluation of detection performance under different operating thresholds.
- Investigation of the trade-off between known-sample recognition and unknown-sample detection.

The experimental results are reported using quantitative metrics and visual analyses.

---

## 📂 Repository Structure

```text
OOD-Detection-in-Image-File-Fragments/
│
├── src/
│   ├── models/
│   │   ├── crnn/
│   │   └── random_forest/
│   │
│   ├── detectors/
│   │   ├── msp/
│   │   ├── mahalanobis/
│   │   └── pod/
│   │
│   ├── preprocessing/
│   │
│   └── utils/
│
├── experiments/
│   ├── configurations/
│   └── evaluation/
│
├── outputs/
│   ├── figures/
│   ├── results/
│   └── saved_models/
│
├── data/
│   └── README.md
│
├── assets/
│   └── framework.png
│
├── requirements.txt
├── LICENSE
└── README.md
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/USERNAME/OOD-Detection-in-Image-File-Fragments.git

cd OOD-Detection-in-Image-File-Fragments
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## 🚀 Usage

The implementation and experimental scripts are organized into separate modules.

Once the corresponding components are available, the experiments can be executed through the provided scripts and configurations.

Detailed instructions for preprocessing, model training, OOD detection, and evaluation will be provided as the implementation is finalized.

---

## 🔁 Reproducibility

Reproducibility is an important aspect of this research.

The repository is intended to provide the necessary implementation details and evaluation scripts to facilitate the reproduction of the experimental results presented in the associated research paper.

Additional information regarding experimental configurations, model settings, and evaluation procedures will be documented alongside the corresponding implementations.

---

## 📚 Citation

If you use this work in your research, please cite the associated paper:

```bibtex
@article{OODImageFragmentDetection,
  title   = {OOD Detection in Image File Fragments},
  author  = {[Authors]},
  journal = {[Journal Name]},
  year    = {[Year]},
  doi     = {[DOI]}
}
```

---

## 📖 References

The proposed framework builds upon established approaches in classification and out-of-distribution detection.

Relevant methodological foundations include:

- **Maximum Softmax Probability (MSP):** Hendrycks, D., & Gimpel, K. (2017). A Baseline for Detecting Misclassified and Out-of-Distribution Examples in Neural Networks.
- **Mahalanobis-based OOD Detection:** Lee, K., Lee, H., Lee, K., & Shin, J. (2018). A Simple Unified Framework for Detecting Out-of-Distribution Samples and Adversarial Attacks.

---

## 👥 Authors

**[Author Names]**

[Affiliation / Research Group]

For questions regarding the implementation or research, please contact the corresponding author.

---

## 📄 License

This repository is intended for academic and research purposes.

See the `LICENSE` file for details regarding usage, distribution, and modification.

---

**Keywords:** Out-of-Distribution Detection · Open-Set Recognition · Digital Forensics · Image File Fragments · CRNN · Random Forest · MSP · Mahalanobis Distance
