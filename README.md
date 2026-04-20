# 🧠 Parkinson’s Disease Detection using Machine Learning

## 📌 Project Overview

This project aims to detect Parkinson’s disease using machine learning techniques based on voice measurement data. Parkinson’s disease affects speech patterns, and by analyzing voice features such as frequency, pitch, and tremor-related measures, we can classify whether a person is healthy or affected.

---

## 🎯 Objective

To build a machine learning model that:

* Analyzes voice-related features
* Reduces data dimensionality using PCA
* Classifies patients using Nearest Centroid Classifier (NCC)

---

## 📊 Dataset

* **Name:** Parkinson’s Dataset (Voice Measurements)
* **Source:** UCI Machine Learning Repository / Kaggle
* **File Used:** `parkinsons.csv`

### 🔹 Dataset Features

The dataset contains biomedical voice measurements such as:

* **Frequency Features:** MDVP:Fo(Hz), MDVP:Fhi(Hz), MDVP:Flo(Hz)
* **Tremor Features:** Jitter, Shimmer
* **Other Measures:** NHR, HNR, RPDE, DFA, etc.

### 🎯 Target Variable

* `status`

  * `1` → Parkinson’s Disease Present
  * `0` → Healthy

---

## ⚙️ Technologies Used

* Python 🐍
* Google Colab / Jupyter Notebook
* Libraries:

  * pandas
  * numpy
  * matplotlib
  * scikit-learn

---

## 🧪 Methodology

### 1. Data Preprocessing

* Loaded dataset using pandas
* Checked for missing values
* Removed unnecessary columns (e.g., name)

### 2. Feature Selection

* Separated input features (X) and target variable (y)

### 3. Feature Scaling

* Applied StandardScaler for normalization

### 4. Dimensionality Reduction

* Used **Principal Component Analysis (PCA)** to reduce features to 2 components

### 5. Model Building

* Applied **Nearest Centroid Classifier (NCC)**

### 6. Model Training

* Split dataset into training (80%) and testing (20%)
* Trained model on training data

### 7. Evaluation

* Accuracy Score
* Classification Report

### 8. Visualization

* PCA 2D scatter plot for data visualization

---

## 📈 Results

* The model successfully classified Parkinson’s patients based on voice features
* PCA helped in simplifying high-dimensional data
* NCC provided a simple yet effective classification approach

---

## 💡 Key Learnings

* Understanding of voice-based disease detection
* Application of PCA for dimensionality reduction
* Implementation of classification algorithms
* Data preprocessing and visualization techniques

---

## 🚀 Future Improvements

* Use advanced models like SVM, Random Forest
* Improve accuracy with hyperparameter tuning
* Deploy as a web application
* Use real-time voice input for prediction

---

## 🙌 Conclusion

This project demonstrates how machine learning can be used in healthcare to detect diseases early using non-invasive methods like voice analysis.

---

## 📬 Contact

**Name:** Varshitha C
**Email:** [varshithavaru27@gmail.com](mailto:varshithavaru27@gmail.com)
**GitHub:** https://github.com/VarshithaC-wq
