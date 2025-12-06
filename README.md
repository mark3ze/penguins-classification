# 🐧 Palmer Penguins Classification

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Sklearn](https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

A Machine Learning project that classifies penguin species with **100% accuracy** using Logistic Regression. This project demonstrates the effectiveness of linear models on linearly separable data.

## 📊 Project Overview
The goal of this project is to predict the species of a penguin (**Adelie, Chinstrap, or Gentoo**) based on physical measurements such as:
- Bill Length & Depth
- Flipper Length
- Body Mass
- Island & Sex

## 🛠️ Technologies Used
- **Pandas**: Data manipulation and cleaning.
- **Seaborn & Matplotlib**: Data visualization.
- **Scikit-Learn**: 
  - `LogisticRegression` for classification.
  - `StandardScaler` for feature scaling.
  - `Pipeline` for streamlining the workflow.

## 🧠 Model Performance
The model achieved an accuracy score of **1.00 (100%)** on the test set.

| Metric    | Score |
|-----------|-------|
| Accuracy  | 1.00  |
| Precision | 1.00  |
| Recall    | 1.00  |
| F1-Score  | 1.00  |

### Why 100%?
As visualized in the notebook, the data clusters are distinctly separated when plotting **Bill Length** vs. **Bill Depth**. This linear separability allows the Logistic Regression model to draw perfect decision boundaries.

## 🚀 How to Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com/mark3ze/penguins-classification.git