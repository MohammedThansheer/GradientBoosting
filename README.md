# GradientBoosting
# 🏥 Patient Readmission Prediction – Machine Learning Project

## 📌 Project Overview
This project focuses on building an **end-to-end machine learning classification pipeline** to predict whether a patient will be readmitted to the hospital. The dataset contains demographic, clinical, and visit-related features. The goal is to preprocess the data, train multiple models, compare their performance, and select the best classifier.

---

## 🎯 Objectives
- Clean and preprocess raw healthcare data  
- Handle missing values and invalid entries  
- Encode categorical features and scale numerical features  
- Train and evaluate multiple classification models  
- Select the best-performing model using cross-validation  
- Generate predictions on unseen test data  

---

## 🗂 Dataset Description
- **Train data:** `df1` (contains target column `readmitted`)
- **Test data:** `dftest` (no target column)
- Target variable: **readmitted** (binary classification)

### Key Feature Types
- Demographic data (age, gender, etc.)
- Hospital utilization (inpatient, outpatient, emergency visits)
- Diagnosis codes (`diag_1` to `diag_5`)
- Medication and treatment indicators

---

## 🧹 Data Preprocessing
- Replaced missing values (`NaN`) with **mode**
- Converted diagnosis columns (`diag_1`–`diag_5`) to **numeric format**
- Mapped target labels (e.g., `Ch → Yes`)
- Dropped columns with excessive missing values (e.g., `x1`, `x2`)
- Applied **Label Encoding** for categorical features
- Applied **Standard Scaling** for numerical features
- Ensured consistency between train and test datasets

---

## 🤖 Models Trained
The following classifiers were trained and evaluated using **5-fold cross-validation**:

- Logistic Regression  
- Random Forest  
- Gradient Boosting  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  

### 📊 Model Performance (CV Accuracy)
| Model               | CV Mean Accuracy |
|--------------------|------------------|
| Gradient Boosting  | Best Performer  |
| SVM                | High            |
| Random Forest      | High            |
| Logistic Regression| Baseline        |
| KNN                | Lowest          |

✅ **Final Selected Model:** Gradient Boosting

---

## 📈 Final Output
- All models trained on the full training dataset  
- Final model used to generate predictions on `dftest`  
- Predictions added as a new column in the test dataframe  

---

## 🛠 Tech Stack
- **Programming Language:** Python  
- **Libraries:**  
  - Pandas  
  - NumPy  
  - Scikit-learn  
  - Matplotlib  
  - Seaborn  

---

## 📌 Key Learnings
- Data preprocessing is critical for healthcare datasets  
- Diagnosis code handling significantly impacts model performance  
- Ensemble models perform better for complex clinical patterns  
- Cross-validation helps avoid biased model selection  

---

## 🚀 Future Improvements
- Hyperparameter tuning  
- Feature importance analysis  
- Handling class imbalance  
- Model deployment (API / Web App)

---

## 👤 Author
**Mohammed Thansheer**  
Aspiring Data Scientist | Machine Learning Enthusiast  

---

⭐ If you find this project useful, feel free to star the repository!
