 📘 Supervised Learning Assignments — CSC 309

This repository contains implementations of **six supervised learning algorithms** for the CSC 309 course. Each folder includes the dataset, notebook, and trained model for the corresponding algorithm.


📁 Folder Structure

SUPERVISED/
├── decision tree/
│   ├── .ipynb_checkpoints/
│   ├── decision_tree_iris_model.pkl
│   └── dessi.ipynb
│
├── KNN/
│   ├── .ipynb_checkpoints/
│   ├── knn_model.pkl
│   └── knn.ipynb
│
├── LINEAR REGRESSION/
│   ├── .ipynb_checkpoints/
│   ├── linear_regression_model.pkl
│   └── linear_regression.ipynb
│
├── logistic regression/
│   ├── .ipynb_checkpoints/
│   ├── logistic_regression_model.pkl
│   └── logistic_regression.ipynb
│
├── random forest/
│   ├── .ipynb_checkpoints/
│   ├── random_forest_model.pkl
│   └── random_forest.ipynb
│
├── SVM/
│   ├── .ipynb_checkpoints/
│   ├── svm_model.pkl
│   └── svm.ipynb
│


---

## 🧠 Algorithms Included

### **1. Linear Regression**

Predicts continuous values using linear relationships.
Files: `linear_regression.ipynb`, `linear_regression_model.pkl`

### **2. Logistic Regression**

Binary classification using a logistic function.
Files: `logistic_regression.ipynb`, `logistic_regression_model.pkl`

### **3. Decision Tree**

Hierarchical model that splits data based on feature rules.
Files: `dessi.ipynb`, `decision_tree_iris_model.pkl`

### **4. Random Forest**

Ensemble of multiple decision trees to improve prediction accuracy.
Files: `random_forest.ipynb`, `random_forest_model.pkl`

### **5. K-Nearest Neighbors (KNN)**

Classifies data points based on their nearest neighbors.
Files: `knn.ipynb`, `knn_model.pkl`

### **6. Support Vector Machine (SVM)**

Classifies data by finding the optimal separating hyperplane.
Files: `svm.ipynb`, `svm_model.pkl`

---

## 📂 Datasets

All datasets used for the algorithms are stored in the NOTEBOOK of the specfic modkes .
Make sure the CSV files are accessible by the notebooks for proper execution.

 🏁 How to Run

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the desired notebook (e.g., `dessi.ipynb`) in Jupyter or VSCode.
4. Run the notebook step by step to see model training, evaluation, and predictions.



 ⚡ Notes

* Each folder contains the trained `.pkl` model for quick inference.
* `.ipynb_checkpoints` are automatically created by Jupyter; safe to ignore.
* CSV datasets correspond to each algorithm and are named accordingly (`dataset1.csv` … `dataset6.csv`).

