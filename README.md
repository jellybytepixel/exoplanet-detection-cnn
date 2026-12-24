# Exoplanet Detection Using 1D Convolutional Neural Networks

**Deep Learning | Astrophysics | Time-Series Classification | Explainable AI**

## Overview

Can artificial intelligence distinguish a real exoplanet from an astronomical false positive?

This project explores the use of **1D Convolutional Neural Networks (CNNs)** to classify planetary transit signals using photometric observations from NASA's Kepler space telescope.

When a planet passes in front of its host star, it blocks a small fraction of the star's light, producing a characteristic dip in brightness known as a transit.

However, similar patterns can also be produced by eclipsing binary stars and other astrophysical phenomena.

The objective is to develop a deep learning model capable of distinguishing planetary transit signals from false positives.

## Research Objectives

- Explore and preprocess NASA Kepler light-curve data.
- Develop a 1D CNN for exoplanet transit classification.
- Distinguish planetary candidates from astrophysical false positives.
- Compare CNN performance with traditional machine learning models.
- Investigate model robustness under different noise conditions.
- Apply Explainable AI techniques to understand model predictions.

## Proposed Methodology

1. **Data Collection:** Obtain labelled Kepler observations and corresponding transit classifications.
2. **Preprocessing:** Handle missing values, normalize flux measurements, detrend and phase-fold light curves.
3. **Feature Learning:** Train a 1D CNN to learn characteristic transit patterns.
4. **Classification:** Predict whether a transit-like signal belongs to the planetary or false-positive class.
5. **Evaluation:** Measure performance using precision, recall, F1-score, ROC-AUC and confusion matrices.
6. **Explainability:** Investigate the regions of light curves influencing model predictions.

## Technology Stack

| Category | Tools |
|---|---|
| Programming | Python |
| Data Processing | NumPy, Pandas |
| Astronomy | Astropy, Lightkurve |
| Deep Learning | TensorFlow / Keras |
| Machine Learning | Scikit-learn |
| Visualization | Matplotlib |
| Explainable AI | Integrated Gradients |
| Development | VS Code, Google Colab |
| Version Control | Git, GitHub |

## Project Structure

```text
exoplanet-detection-cnn/
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
├── notebooks/
├── src/
├── tests/
├── results/
├── paper/
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Research References

1. Shallue, C. J., & Vanderburg, A. (2018). Identifying Exoplanets with Deep Learning: A Five-planet Resonant Chain around Kepler-80 and an Eighth Planet around Kepler-90. *The Astronomical Journal*.

2. Valizadegan, H. et al. (2022). ExoMiner: A Highly Accurate and Explainable Deep Learning Classifier that Validates 301 New Exoplanets. *The Astrophysical Journal*.

## Project Status

Currently in the initial development phase.

The dataset exploration, preprocessing pipeline, baseline models and CNN architecture are planned development milestones.

## Future Work

- Reproduce the AstroNet classification approach.
- Experiment with alternative CNN architectures.
- Investigate noise robustness.
- Explore explainability techniques.
- Evaluate model generalization on unseen stellar systems.

---

**Built with Python and Deep Learning, inspired by NASA's Kepler mission.**