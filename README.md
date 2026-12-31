# 🩺 Breast Cancer Prediction Using Machine Learning

## 📌 Project Overview

This project uses Machine Learning to predict whether a breast tumor is **Benign (B)** or **Malignant (M)** based on various cell nucleus characteristics.

The project uses the Breast Cancer Wisconsin dataset and implements Logistic Regression to classify tumors into two categories.

The main objective is to understand the Machine Learning workflow, including data preprocessing, Exploratory Data Analysis (EDA), feature scaling, model training, prediction, and evaluation.

## 🎯 Project Objectives

- Understand and explore the breast cancer dataset.
- Perform data cleaning and preprocessing.
- Analyze relationships between different features.
- Visualize the distribution of diagnosis classes.
- Apply feature scaling using StandardScaler.
- Train a Logistic Regression classification model.
- Predict whether a tumor is benign or malignant.
- Evaluate model performance using classification metrics.

## 🛠️ Technologies & Libraries Used

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.
- **Scikit-learn** – Machine Learning and model evaluation.

## 📂 Dataset Description

The dataset contains 569 records and 30 numerical features describing characteristics of cell nuclei.

The features include:

- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Concave Points
- Symmetry
- Fractal Dimension

These measurements are available as mean, standard error, and worst values.

### Target Variable

The `diagnosis` column is the target variable.

| Value | Meaning |
|---|---|
| M | Malignant |
| B | Benign |

For Machine Learning, the target variable was converted into numerical values:

- Malignant = 1
- Benign = 0

## 🔍 Exploratory Data Analysis (EDA)

Several data exploration techniques were performed to understand the dataset.

### 1. Understanding the Dataset
- Used `head()` and `tail()` to inspect records.
- Used `sample()` to view random records.
- Used `info()` to understand data types and structure.
- Used `describe()` for statistical analysis.

### 2. Missing Value Analysis

Checked missing values using:

```python
df.isnull().sum()
```

Removed the unnecessary `Unnamed: 32` and `id` columns.

### 3. Duplicate Value Analysis

Checked duplicate records using:

```python
df.duplicated().sum()
```

### 4. Correlation Analysis

Used correlation analysis to understand relationships between numerical features.

### 5. Diagnosis Visualization

Visualized the distribution of benign and malignant cases using a bar plot.

## ⚙️ Data Preprocessing

### 1. Feature and Target Separation

Separated the independent variables (X) and dependent variable (y).

- X: 30 numerical input features.
- y: Diagnosis (target variable).

### 2. Feature Scaling

Applied `StandardScaler` to standardize numerical features.

Standardization helps bring features with different numerical ranges onto a comparable scale.

### 3. Train-Test Split

Divided the dataset into training and testing sets.

- Training Data: 70%
- Testing Data: 30%
- Random State: 23

## 🤖 Machine Learning Model

### Logistic Regression

Logistic Regression was used as the classification algorithm.

The model learns patterns from the training data and predicts whether a tumor belongs to the benign or malignant category.

### Model Training

The model was trained using:

```python
from sklearn.linear_model import LogisticRegression

lr = LogisticRegression()
lr.fit(x_train, y_train)
```

### Prediction

Predictions were generated using:

```python
y_pred = lr.predict(x_test)
```

## 📊 Model Evaluation

The model was evaluated using classification metrics.

### Accuracy

The model achieved an accuracy of approximately **98%** in the notebook.

### Classification Report

The classification report was used to examine:

- Precision
- Recall
- F1-score
- Support

These metrics help evaluate the model's classification performance beyond accuracy alone.

## 📚 Key Concepts Learned

Through this project, I practiced:

- Data Cleaning using Pandas.
- Exploratory Data Analysis (EDA).
- Correlation Analysis.
- Data Visualization.
- Feature Scaling using StandardScaler.
- Train-Test Split.
- Logistic Regression.
- Binary Classification.
- Model Prediction.
- Model Evaluation.
- Accuracy, Precision, Recall and F1-score.

## 🚀 Future Improvements

- Implement other classification algorithms such as KNN, Decision Tree, Random Forest and SVM.
- Compare the performance of different models.
- Apply Cross-Validation.
- Perform Hyperparameter Tuning using GridSearchCV.
- Analyze the Confusion Matrix.
- Evaluate the model using ROC-AUC.
- Improve the preprocessing pipeline.

## ⚠️ Disclaimer

This project is created for educational and Machine Learning practice purposes only.

It is not intended to be used as a medical diagnostic tool. Actual medical diagnosis requires qualified healthcare professionals.

## 👨‍💻 Author

**Aryan Gupta**

GitHub: [aryan1978gupta-a11y](https://github.com/aryan1978gupta-a11y)

---

⭐ This project is part of my journey toward becoming a Machine Learning and AI Engineer.
