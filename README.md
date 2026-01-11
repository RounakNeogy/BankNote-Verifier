# SVM Tutorial & Analysis — Banknote Authentication Dataset

## Overview
This notebook demonstrates the implementation and analysis of **Support Vector Machines (SVMs)** using the **Banknote Authentication dataset** from the UCI Repository.  
The focus is on understanding SVM kernels, model evaluation, and visualization of decision boundaries, margins, and support vectors.

All core tasks are covered:
- Data cleaning and preprocessing  
- Kernel implementation (Linear, Polynomial, RBF)  
- Hyperparameter tuning using GridSearchCV  
- Visualization of decision boundaries and margins  
- Manual metric computation and performance evaluation  

---

## How to Run
To execute this notebook:

1. Open **`25CS60R55_SVM.ipynb`** in Jupyter Notebook or JupyterLab.  
2. Run each cell **sequentially** from top to bottom (`Kernel → Restart & Run All`).  
3. All results, plots, and analysis will be automatically generated.  

---

## Final Results

| Kernel | Best Parameters | Mean F1 (CV) | Test Accuracy | Support Vectors |
|:--------|:----------------|:-------------|:---------------|:----------------|
| Linear | C = 10 | 1.000 | 1.000 | 19 |
| Polynomial | C = 1, degree = 3, γ = 1 | 1.000 | 1.000 | 27 |
| RBF | C = 10, γ = 0.1 | 1.000 | 1.000 | 21 |

---

## Key Insights
- The **Banknote dataset** is **linearly separable**, allowing perfect classification using a **Linear SVM**.  
- All three kernels (Linear, Polynomial, RBF) achieved 100% accuracy, confirming strong separability.  
- Fewer support vectors were observed for higher values of **C**, indicating tighter margins.  
- The **Linear kernel** provides the simplest and fastest solution with perfect accuracy.

---

## Author
**Rounak Neogy**  
**25CS60R55**

M.Tech (CSE), IIT Kharagpur  
