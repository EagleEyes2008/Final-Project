# Heart Disease Prediction Using Machine Learning

## 📌 Project Overview

This project develops a Machine Learning-based Heart Disease Prediction System capable of predicting whether a patient is likely to have heart disease based on various clinical and medical attributes. The project follows a complete Machine Learning workflow including data preprocessing, exploratory data analysis, model development, hyperparameter tuning, evaluation, and deployment using Google Colab.

The objective is to demonstrate how Artificial Intelligence and Machine Learning techniques can be applied to solve real-world healthcare problems and support early disease detection.

---

## 🎯 Project Objectives

- Analyze a real-world healthcare dataset.
- Perform data cleaning and preprocessing.
- Explore relationships between medical features through visualization.
- Build and compare machine learning classification models.
- Optimize model performance using hyperparameter tuning.
- Evaluate model effectiveness using multiple performance metrics.
- Deploy the final model in Google Colab for interactive predictions.

---

## 📂 Dataset Information

**Dataset:** Heart Disease Dataset

**Source:** Kaggle / UCI Machine Learning Repository

**File Used:**
```text {preview="false"}
heart.csv
```

### Target Variable

| Value | Meaning |
|---------|---------|
| 0 | No Heart Disease |
| 1 | Heart Disease Present |

### Features Included

- Age
- Sex
- Chest Pain Type (cp)
- Resting Blood Pressure (trestbps)
- Cholesterol (chol)
- Fasting Blood Sugar (fbs)
- Resting ECG (restecg)
- Maximum Heart Rate (thalach)
- Exercise Induced Angina (exang)
- Oldpeak
- Slope
- Number of Major Vessels (ca)
- Thalassemia (thal)

---

## 🛠 Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle

---

## 📊 Project Workflow

### 1. Data Loading

The dataset is uploaded and loaded into a Pandas DataFrame within Google Colab.

### 2. Data Exploration

The dataset is explored using:

- Shape analysis
- Data type inspection
- Statistical summaries
- Missing value analysis

### 3. Data Preprocessing

Preprocessing steps include:

- Removing duplicate records
- Separating features and target variables
- Splitting data into training and testing sets
- Feature scaling using StandardScaler

### 4. Data Visualization

Various charts are used to understand the dataset:

- Heart Disease Distribution
- Correlation Heatmap
- Age Distribution Histogram

### 5. Model Development

Two machine learning models are trained:

- Logistic Regression
- Random Forest Classifier

### 6. Hyperparameter Tuning

GridSearchCV is used to identify the best combination of Random Forest parameters.

### 7. Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve
- AUC Score

### 8. Model Deployment

The trained model is saved using Pickle and deployed within Google Colab for prediction tasks.

---

## 📈 Results

### Dataset Summary

- Original Dataset Size: 1,025 records
- Features: 13
- Target Variable: 1
- Total Columns: 14

### After Preprocessing

- Duplicate records removed
- Training Samples: 241
- Testing Samples: 61

### Model Performance

- Random Forest Classifier selected as final model
- Cross-Validation Score: **82.18%**

The model demonstrated reliable performance and effective classification capability for heart disease prediction.

---

## 🔮 Sample Prediction

The deployed model accepts patient medical information and generates a prediction.

Example Output:

```text {preview="false"}
No Heart Disease Detected
```

This demonstrates the model's ability to provide real-time predictions within Google Colab.

---

## 🚀 How to Run the Project

### Step 1

Open Google Colab.

### Step 2

Upload the file:

```text {preview="false"}
heart.csv
```

### Step 3

Run all notebook cells sequentially.

### Step 4

Train and optimize the machine learning model.

### Step 5

Evaluate performance using the generated metrics and visualizations.

### Step 6

Save the trained model and run the prediction section.

---

## 📋 Project Structure

```text {preview="false"}
Heart-Disease-Prediction/
│
├── heart.csv
├── Heart_Disease_Prediction.ipynb
├── heart_model.pkl
├── Final_Report.pdf
└── README.md
```

---

## ✅ Conclusion

This project successfully developed a Machine Learning-based Heart Disease Prediction System using real-world healthcare data. The workflow included data preprocessing, visualization, model training, hyperparameter tuning, evaluation, and deployment.

The Random Forest Classifier achieved a cross-validation score of approximately 82.18%, demonstrating good predictive performance. The project highlights the practical use of Machine Learning in healthcare and its potential to assist medical professionals with early heart disease detection and informed decision-making.

---

### Author

**Muhammad Ateeq Baig**

Machine Learning Project | Google Colab | Heart Disease Prediction