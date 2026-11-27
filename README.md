# Handwritten Digit Recognition Using Support Vector Machine (SVM)

## Overview

This project implements Support Vector Machines (SVMs) for linear and nonlinear classification. It explores soft-margin SVMs, handwritten digit recognition, and kernel-based classification using the Radial Basis Function (RBF) kernel.

The project is divided into three parts:

## Project Objectives

- Implement linear soft-margin SVM classifiers.
- Analyze the effect of the regularization parameter \(C\) on classification performance.
- Recognize handwritten digits (0 and 1) using a linear SVM.
- Implement an RBF kernel SVM for nonlinear classification.
- Evaluate models using training error, test error, and cross-validation.

## Tasks Implemented

### Part 1: Soft-Margin SVM

- Applied linear SVM to two 2D classification datasets.
- Visualized decision boundaries and support vectors.
- Evaluated test misclassification rates.
- Studied the effect of different values of \(C\).

### Part 2: Handwritten Digit Recognition

- Classified handwritten digits 0 and 1 using a linear SVM.
- Processed image data represented as 784-dimensional feature vectors.
- Evaluated hard-margin SVM performance using a large \(C\) value as an approximation.
- Experimented with different regularization parameters.
- Used five-fold cross-validation for model selection.
- Analyzed misclassified handwritten digit samples.

### Part 3: RBF Kernel SVM

- Applied the RBF kernel to a nonlinear 2D classification dataset.
- Visualized decision boundaries for different values of \(\gamma\).
- Compared model performance using training error and five-fold cross-validation.
- Analyzed underfitting and overfitting.

The RBF kernel is defined as:

\[
K(x_i,x_j)=\exp(-\gamma\|x_i-x_j\|^2)
\]

## Key Results

| Experiment | Key Result |
|---|---|
| 2D Dataset 1 | 0% test error at \(C=1\) |
| 2D Dataset 2 | 0% test error at \(C=1\) |
| Digit Recognition | 0.047% test error at \(C=0.01\) |
| Hard-Margin Approximation | 0 training error and 0.095% test error |
| RBF SVM | Best cross-validation error of 8.04% at \(\gamma=10\) |

## Technologies Used

- Python
- Google Colab
- NumPy
- Matplotlib
- SciPy
- Scikit-learn

## Evaluation Metrics

- Training misclassification error
- Test misclassification error
- Number of support vectors
- Five-fold cross-validation error

## Repository Contents

The repository contains the Jupyter Notebook implementation and related project resources, including visualizations and experimental results.

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/VARADAkn/asi_dust_project.git
   ```

   Replace the URL above with this project's repository URL if it is different.

2. Open the project notebook in Google Colab or Jupyter Notebook.
3. Upload or configure the required dataset files.
4. Run the notebook cells sequentially to reproduce the experiments and results.

## Conclusion

The experiments demonstrate the effectiveness of SVMs for both linear and nonlinear classification. Linear SVMs achieve excellent performance on handwritten digit recognition, while the RBF kernel handles nonlinear decision boundaries. The results also highlight the importance of selecting appropriate model parameters to achieve good generalization.

---

**Project:** Handwritten Digit Recognition Using Support Vector Machine (SVM)  
**Implementation:** Python  
**Environment:** Google Colab
