# 🌳 Tree Sterility Prediction and Machine Learning Analysis

**CSE422 — Machine Learning Lab | Group 15**

## 📖 Project Overview

This project explores a tree sterility dataset using exploratory data analysis, data preprocessing, supervised machine learning, and unsupervised clustering. The Jupyter notebook investigates relationships among tree species, environmental conditions, soil and mycorrhizal characteristics, and sterility status.

The notebook uses **`Sterile`** as its intended classification target and compares several machine learning approaches.

## 📊 Dataset

The supplied `Tree_Sterility_Dataset.csv` contains **2,783 rows and 24 columns**.

Selected fields include:

- **Tree and plot information:** `Plot`, `Subplot`, `Species`, `Core`, `Soil`
- **Environmental and biological factors:** `Light_ISF`, `Light_Cat`, `Conspecific`, `Myco`, `SoilMyco`
- **Chemical measurements:** `AMF`, `EMF`, `Phenolics`, `Lignin`, `NSC`
- **Observations and outcomes:** `Sterile`, `Census`, `Time`, `Event`, `Harvest`, `Alive`

The notebook reads the dataset from `Tree_Sterility_Dataset.csv`. If your downloaded CSV has a different filename, rename it or update the `pd.read_csv(...)` path.

## 🎯 Objectives

- Examine the dataset's structure, statistics, and missing values.
- Explore distributions, correlations, and class balance.
- Prepare categorical and numerical features for modeling.
- Compare multiple classification algorithms.
- Explore clustering patterns using K-Means and visualize them with PCA.
- Evaluate models using classification metrics and ROC curves.

## 🛠️ Tools and Libraries

- Python and Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## 🔍 Project Workflow

### 1. Exploratory Data Analysis

The notebook inspects data types and summary statistics, plots a correlation heatmap, examines the `Sterile` class distribution, and creates histograms and categorical count plots.

### 2. Data Preprocessing

- Missing numerical values are imputed using the median.
- Missing categorical values are filled using the mode.
- Binary categorical columns are label-encoded; other categorical columns are one-hot encoded.
- `RobustScaler` is used for numerical feature scaling.
- Train/test splits use an 80/20 ratio, including a stratified split.

### 3. Unsupervised Learning

- **K-Means:** explores cluster structure and plots the elbow method.
- **PCA:** projects features into two dimensions to visualize three K-Means clusters.

### 4. Supervised Learning

The notebook defines and compares these models:

| Model | Scikit-learn implementation |
|---|---|
| K-Nearest Neighbors | `KNeighborsClassifier` |
| Decision Tree | `DecisionTreeClassifier` |
| Logistic Regression | `LogisticRegression` |
| Gaussian Naive Bayes | `GaussianNB` |
| Neural Network | `MLPClassifier` |

It also includes a separate linear regression comparison using MSE and R².

### 5. Evaluation

The notebook includes code for comparing **accuracy, precision, recall, and ROC-AUC**, plotting ROC curves, and visualizing model metrics.

**Note:** No final verified performance scores are reported here. Run and validate the notebook before publishing numerical results.

## 📁 Repository Structure

```text
Tree-Sterility-ML-Project/
├── 422_Lab_Project_Group_15.ipynb
├── Tree_Sterility_Dataset.csv
└── README.md
```

The structure above uses suggested clean filenames; adjust it if you keep the original uploaded filenames.

## 🚀 How to Run

1. Install Python and Jupyter Notebook, or use Google Colab.
2. Download or clone this repository.
3. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn notebook
   ```

4. Place `Tree_Sterility_Dataset.csv` in the notebook's working directory.
5. Open `422_Lab_Project_Group_15.ipynb` in Jupyter or Colab.
6. Run the notebook cells in order, reviewing any errors and outputs.

## ⚠️ Notebook Validation Notes

The supplied notebook is an exploratory lab project and may need adjustments for a clean end-to-end run:

- Some encoding and splitting steps are repeated.
- The `Sterile` target is encoded during preprocessing, but a later cell compares it to the text value `"Sterile"`; ensure the target representation stays consistent.
- K-Means cluster labels are added to the dataframe before a later supervised-learning feature selection; exclude derived cluster labels if they are not intended predictors.
- Ensure preprocessing and feature scaling are fitted only on training data when evaluating predictive performance.
- Check that evaluation variables and train/test feature sets are consistent across cells.

These notes are not claims about the final model accuracy.

## 📚 Course Information

**Course:** CSE422 — Machine Learning Lab  
**Project:** Tree Sterility Dataset Analysis  
**Group:** 15

## 📝 Conclusion

This project applies a combination of data exploration, preprocessing, classification, clustering, and visualization to a tree sterility dataset. It provides practical experience with common machine learning workflows and model evaluation techniques.
