# Vertebral-Column-Pathology-Classification-Pipeline

## 1. Problem Statement & Goals
* **The Problem:** Spine and vertebral column disorders cause chronic, debilitating pain and reduced mobility. Manual diagnostic evaluation of radiographical images by clinicians requires extensive time and expert observation, which can create a bottleneck in high-volume healthcare environments. Automating the identification of structural spinal abnormalities helps clinicians accurately triage patients and prioritize critical interventions.
* **The Goal:** The goal of this project is to build an automated, data-driven Machine Learning pipeline that interprets spinal biomechanical parameters to classify patients into normal or abnormal clinical orthopedic categories.

---

## 2. Data Sources & Access Details
* **Dataset Chosen:** **Vertebral Column Data Set**
* **Access URL:** [Kaggle - Vertebral Column Data Set (jessanrod3)](https://www.kaggle.com/datasets/jessanrod3/vertebralcolumndataset)
* **Data Properties:**
  * **Size:** Contains patient records mapped across continuous biomechanical metrics.
  * **Biomechanical Features (6 continuous numeric variables):**
    1. Pelvic Incidence
    2. Pelvic Tilt
    3. Lumbar Lordosis Angle
    4. Sacral Slope
    5. Pelvic Radius
    6. Degree of Spondylolisthesis
  * **Target Classification:** `Class` (Binary classification: `Normal` vs. `Abnormal`).

---

## 3. Why This Fits Our Course Scope
This project perfectly satisfies the core operational requirements and phases of our applied artificial intelligence curriculum:

### A. Size & Volume
While the data handles an efficient matrix size that eliminates multi-gigabyte hardware overhead, it maintains a realistic clinical profile. The binary class distribution balances classic data-science trade-offs, providing an appropriate framework for learning cross-validation and evaluating variance without training delays.

### B. Core ML Components
This project explicitly implements a **Learned Model**, where an algorithm uses clinical examples to uncover geometric patterns and automatically establish decision boundaries, rather than relying on a manual, scientist-derived analytical formula. The workflow builds directly upon the core components of an ML pipeline:
1. **Data Cleansing & Transformation:** Implementing statistical normalization and scaling methods since features track different metrics (degrees vs. physical length).
2. **Feature Engineering & Analysis:** Examining interactions and potential multi-collinearity between parameters (such as the physiological equation where Pelvic Incidence = Pelvic Tilt + Sacral Slope).
3. **Model Selection & Evaluation:** Training and contrasting classification algorithms covered in class (such as *Logistic Regression*, *k-Nearest Neighbors (k-NN)*, and *Decision Trees*) to balance Precision, Recall, and F1-scores.

### C. Feasibility
Because the dataset is fully continuous, clean, and numerical, time spent parsing unstructured inputs or fixing corrupted text fields is minimized. This provides ample semester runway to focus on advanced pipeline optimization, hyperparameter tuning, and cross-validation techniques.
