
# DSG Final Project Submission: Machine Learning based approach for Osteoarthritis Classification Using Single-cell RNA Sequencing

This project involves the preliminary analysis and modeling of single-cell RNA seq dataset for Osteoarthritis-Specific prediction or classification. The pipeline is structured into two Jupyter notebooks:

1. `DSG_Preliminary.ipynb`: Handles data loading, preprocessing, exploratory data analysis, and feature preparation.
2. `DSG_Model.ipynb`: Focuses on model training, hyperparameter tuning, evaluation, and visualization.

---

## 📁 Notebooks Overview

### 1. `DSG_Preliminary.ipynb`

#### ✅ Key Steps:

- **Data loading**:  
  - Read 10X Genomics single-cell RNA-seq dataset using `scanpy.read_10x_mtx`.  
  - Converted raw counts into an `AnnData` object and extracted metadata.

- **Quality control**:  
  - Filtered out low-quality cells based on gene count, total counts, and mitochondrial gene expression.  
  - Added QC metrics such as `n_genes_by_counts`, `total_counts`, and `% mitochondrial genes`.

- **Normalisation+ log transformation**:  
  - Normalized total counts per cell to 10,000 and log-transformed the data.  
  - Stored normalized values in `.X` using `sc.pp.normalize_total` and `sc.pp.log1p`.

- **Highly variable genes**:  
  - Identified top 2,000 highly variable genes using `seurat_v3` flavor.  
  - Annotated them for downstream dimensionality reduction and clustering.

- **Umap visualization**:  
  - Reduced data dimensionality using PCA and visualized clusters in 2D using UMAP.  
  - Used `scanpy.pl.umap` to color cells by QC metrics and cell types.

- **Leiden clustering**:  
  - Performed neighbor graph construction and applied Leiden clustering.  
  - Tuned resolution to identify fine-grained subpopulations of cells.

- **Cell type annotation**:
  - Annotation and identification of cell types in the cluster.
  - Done using CellTypist.

- **Differential Gene Expression**:
  - Gene Expression Level Comparison between Diseased Vs Healthy individuals.

---

### 2. `DSG_Model.ipynb`

#### ✅ Key Steps:

- **Data loading**:  
  - Loaded preprocessed AnnData object containing filtered and normalized single-cell data.  
  - Ensured presence of UMAP coordinates and annotated cell types for model training.

- **Train-test split**:  
  - Split the dataset using `train_test_split` into training and testing subsets (80%, 20) based on cell labels.  
  - Ensured class distribution is preserved using stratified sampling.

- **Random Forest Classifier**:
- Train a `RandomForestClassifier` on the training set.
- Predict on the validation set.
- Evaluate using:
  - Accuracy, precision, recall, F1-score
  - Confusion matrix
  - ROC AUC score and curve

- **XGBoost Classifier**:
- Train an `XGBClassifier`.
- Predict and evaluate on the validation set using the same metrics and ROC curve.

- **Stacked Ensemble Model**:
- Create a stacking ensemble using:
  - Base learners: Random Forest, XGBoost, LightGBM
  - Meta learner: Logistic Regression
- Train and evaluate the stacked model on validation data.

- **LightGBM Classifier**:
- Train a `LGBMClassifier` on training data.
- Predict and evaluate on the validation set with all performance metrics.

- **ROC Curve Comparison**:
- Generate ROC curves for all models:
  - Random Forest
  - XGBoost
  - LightGBM
  - Stacked Ensemble
- Display curves together with their respective AUC scores for comparison.

- **SHAP Explainability**:
- **LightGBM Model**
  - Use `shap.TreeExplainer` to compute SHAP values.
  - Generate a beeswarm plot showing the top 20 contributing features.
- **XGBoost Model**
  - Repeat SHAP value calculation and visualization.

- **Model evaluation**:  
  - Evaluated the trained model on the test set and calculated prediction metrices (accuracy, ROC-AUC, recall etc.).  
  - Generated a classification report and confusion matrix for performance analysis.

- **Visualization**:  
  - Plotted training and validation accuracy/loss curves to monitor convergence.  
  - Visualized predictions on UMAP embedding to compare predicted vs true labels.

- **Model interpretability (SHAP analysis)**:  
  - Applied SHAP to interpret feature importance contributing to neural network predictions.  
  - Generated summary plots and feature importance visualizations using SHAP values.

---

## 🔧 Dependencies

Make sure to install the following libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost autogluon lightbgm
```

---

## 🚀 How to Run

1. Open `DSG_Preliminary.ipynb` and run all cells to preprocess and prepare the dataset.
2. Open `DSG_Model.ipynb` to train and evaluate the models on the processed data.

---

## ✍️ Author

Developed by Group_2 {Nilabja Bhattacharjee:PhD24213, Raidhani Shome:PhD24211, Sanjana Agarwal:MT24225, Shweta Yadav:MT24311}.

