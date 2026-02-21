# Diabetes Prediction System using Logistic Regression

## 📌 Problem Statement
Predict whether a patient has diabetes based on medical features such as Glucose, BMI, Insulin, Age, etc.

## 📊 Dataset
- Pima Indians Diabetes Dataset
- 768 samples
- 8 features
- Target: Outcome (0 = Non-diabetic, 1 = Diabetic)

## 🧹 Data Preprocessing
- Replaced invalid 0 values with NaN
- Filled missing values using Median
- Applied StandardScaler
- Performed Train-Test Split (80-20)

## 🤖 Model
- Logistic Regression
- Also tested with class_weight='balanced'

## 📈 Results (Balanced Model)

Accuracy: 70%  
Precision: 0.56  
Recall: 0.71  
F1 Score: 0.63  

## 🧠 Conclusion
The balanced logistic regression improved recall for diabetic cases, reducing false negatives. This is important in medical diagnosis where missing a diabetic patient is more critical than false alarms.

## 🔧 Future Improvements
- Try Random Forest
- Try SVM
- Tune hyperparameters
- Use ROC-AUC