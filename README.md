# INFO-H-501: Image Analysis & Machine Learning
### Laboratory Sessions — Université Libre de Bruxelles
**Teaching Assistant:** Toshna M. Panjwani | 2022–2025

---

## Course Overview

INFO-H-501 is a Master's-level course bridging classical image analysis with modern machine learning. It is structured into two complementary modules: **Image Analysis** — covering expert systems, feature spaces, clustering, and video analysis — and **Machine Learning** — covering the core supervised learning algorithms used in medical and scientific imaging.

Labs are implemented in Python using Jupyter Notebooks and emphasize both mathematical intuition and practical application to real-world image data, including histopathology slides, OCR datasets, mitosis detection, and the CIFAR-10 benchmark.

---

## Module 1: Image Analysis

| Lab | Topic | Key Concepts |
|-----|-------|--------------|
| PR1 | Expert Systems | Rule-based classification, decision logic |
| PR2 | Feature Spaces | Feature extraction, dimensionality, PCA |
| PR3 | Points, Neighbourhoods & Clustering | KNN, DBSCAN, k-means, mitosis detection |
| PR4 | Video & Matching | Optical flow, feature matching, tracking |

### PR1 — Expert Systems
Students implement a rule-based image classification system, exploring how domain knowledge can be encoded explicitly as logical conditions. This provides a contrast to learned models and introduces the concept of interpretable decision systems in medical contexts.

### PR2 — Feature Spaces
Students extract hand-crafted features from image data (including an OCR dataset and face images) and visualize high-dimensional feature spaces using PCA and other reduction techniques. The lab develops intuition for what makes a feature useful and how representation affects downstream classification.

### PR3 — Points, Neighbourhoods & Clustering
An applied lab using real histopathology images of mitotic cells. Students implement and compare point-based methods: k-nearest neighbours, spatial neighbourhood analysis, and clustering algorithms (k-means, DBSCAN). Introduces unsupervised discovery in biomedical imaging.

### PR4 — Video & Matching
Students work with video data to implement motion analysis: optical flow estimation, keypoint detection, feature descriptor matching (e.g., SIFT/ORB), and basic object tracking. Relevant to temporal medical imaging modalities such as ultrasound cine loops and fluoroscopy.

---

## Module 2: Machine Learning

| Lab | Topic | Algorithms |
|-----|-------|------------|
| ML0 | Introduction to ML | Pipelines, evaluation, CIFAR-10 |
| ML1 | Nearest Neighbours & Decision Trees | KNN, CART |
| ML2 | Neural Networks | MLP, backpropagation, activations |
| ML3 | Support Vector Machines | SVM, kernels, margin optimization |

### ML0 — Introduction to Machine Learning
An orientation to the ML workflow: loading data (CIFAR-10), train/test splitting, model fitting, and evaluation metrics. Students develop an end-to-end ML pipeline before studying individual algorithms in depth.

### ML1 — Nearest Neighbours & Decision Trees
Students implement and compare KNN classifiers and decision tree models. Lab covers hyperparameter sensitivity (k, tree depth), feature importance, and visual decision boundary exploration.

### ML2 — Neural Networks
Students build and train multi-layer perceptrons (MLPs) for image classification. Covers forward pass, backpropagation, activation functions, learning rate tuning, and overfitting detection. Conceptual bridge to deep learning architectures.

### ML3 — Support Vector Machines
Hands-on exploration of SVMs with linear, RBF, and polynomial kernels. Students tune margin regularization (C) and kernel width (γ), and interpret the geometry of decision boundaries. Connects to the instructor's own published work on SVM-based medical diagnosis.

---

## Learning Outcomes

By the end of this course, students are able to:
- Design and implement rule-based and learned classification systems for image data
- Extract and evaluate hand-crafted features for visual recognition tasks
- Apply clustering and neighbourhood-based methods to biomedical image data
- Analyze temporal image sequences using motion and feature matching
- Train and compare core supervised ML models: KNN, decision trees, MLPs, SVMs
- Critically evaluate model performance using appropriate metrics and validation strategies

---

## Repository Contents

```
INFO-H-501/
├── ImageAnalysis/
│   ├── 1-ExpertSystem/
│   │   └── PR1_Expert_System.ipynb
│   ├── 2-FeatureSpace/
│   │   └── PR2_Feature_Space.ipynb
│   ├── 3-Points_Neighbours_Clustering/
│   │   └── PR3_Points_Neighbourhoods_and_Clustering.ipynb
│   └── 4-Video_and_Matching/
│       └── PR4_Video_and_Matching.ipynb
├── MachineLearning/
│   ├── ML0_Introduction/
│   │   └── ML0_Introduction.ipynb         # CIFAR-10 dataset required (not included)
│   ├── ML1_Nearest_Neighbours_and_Decision_Trees/
│   │   └── ML1_Nearest_Neighbours_and_Decision_Trees.ipynb
│   ├── ML2_Neural_Networks/
│   │   └── ML2_Neural_Networks.ipynb
│   └── ML3_SVM/
│       └── ML3_SVM.ipynb
└── Notes/
    ├── INFOH501_1_Intro.pdf
    ├── INFOH501_2_DT.pdf                   # Decision Trees
    ├── INFOH501_3_NN.pdf                   # Neural Networks
    ├── INFOH501_4_Eval.pdf                 # Evaluation methods
    └── INFOH501_5_Bias.pdf                 # Bias, variance, generalization
```

---

## Tech Stack

- **Language:** Python 3
- **Notebooks:** Jupyter
- **Core Libraries:** NumPy, SciPy, Matplotlib
- **Image Analysis:** scikit-image, OpenCV
- **Machine Learning:** scikit-learn
- **Sample Data:** CIFAR-10, OCR dataset, face images, histopathology mitosis images, video sequences

---

## About the Teaching Role

These labs were designed, developed, and taught as part of a Research and Teaching Assistant position at ULB (2022–2025). Responsibilities included authoring Jupyter lab notebooks for both modules, advising students on algorithm selection and implementation, and guiding applied projects connecting image analysis methods to clinical and scientific use cases.

The instructor's own research in unsupervised radiomic phenotyping (fuzzy clustering, feature space analysis) directly informed the design of the Image Analysis module — particularly the clustering and feature space sessions.
