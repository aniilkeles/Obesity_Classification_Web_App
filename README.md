# 🧠 ObesityIQ — AI-Powered Obesity Prediction System

## 🚀 Overview

**ObesityIQ** is an end-to-end AI system that predicts obesity levels using lifestyle, physical, and behavioral data.

This project goes beyond a typical ML notebook — it includes:

* Data analysis (EDA)
* Feature engineering
* Deep learning model (PyTorch)
* Backend API (FastAPI)
* Interactive web interface

👉 The result is a **production-ready AI application** with high accuracy and real-world usability.

---

## 🎯 Objective

To classify individuals into obesity categories based on input features and provide accurate predictions using a deep learning model.

---

## 📊 Dataset

The dataset contains information about individuals such as:

### 🔹 Features:

* **Demographics:** Age, Gender
* **Physical:** Height, Weight
* **Habits:** Smoking, Alcohol, Water intake
* **Lifestyle:** Physical activity, screen time
* **Eating habits:** Meal frequency, vegetable consumption
* **Transportation:** Walking, Public transport, etc.

---

### 🎯 Target Variable:

`NObeyesdad` (Multiclass Classification)

Classes:

* Insufficient_Weight
* Normal_Weight
* Overweight_Level_I
* Overweight_Level_II
* Obesity_Type_I
* Obesity_Type_II
* Obesity_Type_III

---

## 🔍 Exploratory Data Analysis (EDA)

Key findings:

* Weight and physical activity strongly impact obesity levels
* Some classes are inherently similar → harder to separate
* Dataset is clean (no missing values)

📸 **[Add EDA screenshots here]**

---

## ⚙️ Data Preprocessing

The preprocessing pipeline was carefully designed to ensure consistency between training and deployment.

---

### 1️⃣ Binary Encoding

```text
yes → 1
no → 0
Male → 1
Female → 0
```

Applied to:

* Gender
* FAVC
* SMOKE
* SCC
* family_history_with_overweight

---

### 2️⃣ Ordinal Encoding

```text
no < Sometimes < Frequently < Always
```

Applied to:

* CAEC
* CALC

---

### 3️⃣ One-Hot Encoding

Applied to:

* MTRANS

---

### 4️⃣ Feature Engineering (🔥 Key Improvement)

```python
BMI = Weight / (Height ** 2)
```

👉 This significantly boosted model performance.

---

### 5️⃣ Feature Scaling

* StandardScaler used
* Applied after train-test split
* Prevented data leakage

---

### 6️⃣ Target Encoding

* LabelEncoder used for multiclass classification

---

## 🧠 Model Architecture

```python
Input: 20 features

20 → 128 → 64 → 32 → 7
```

```python
nn.Linear(20,128)
nn.ReLU()

nn.Linear(128,64)
nn.ReLU()

nn.Linear(64,32)
nn.ReLU()

nn.Linear(32,7)
```

---

## ⚙️ Training Setup

* Loss Function: `CrossEntropyLoss`
* Optimizer: `Adam`
* Learning Rate: `0.001`
* Epochs: `300`

---

## 📈 Results

| Metric         | Value       |
| -------------- | ----------- |
| Train Accuracy | ~100%       |
| Test Accuracy  | **95%+ 🚀** |

---

## 🔍 Model Evaluation

### Confusion Matrix Insights:

* Most classes predicted correctly
* Minor confusion between:

  * Obesity_Type_II ↔ Obesity_Type_III
  * Overweight vs mild obesity

📸 **<img width="489" height="491" alt="image" src="https://github.com/user-attachments/assets/c159c8fb-9f35-4cc0-ab13-3f25b552962f" />
**

---

## 🔥 Key Improvements

| Technique               | Impact             |
| ----------------------- | ------------------ |
| Deeper neural network   | +2–3% accuracy     |
| BMI feature engineering | +3–5% accuracy 🔥  |
| Proper encoding         | Stable predictions |
| Learning rate tuning    | Better convergence |

---

## ⚠️ Lessons Learned

* Feature engineering is more important than model complexity
* Preprocessing must be identical in training & deployment
* Data leakage must be avoided
* Some errors are due to data similarity, not model weakness

---

## 🌐 Deployment

The system is deployed using **FastAPI** and connected to a web interface.

### 🔁 Prediction Pipeline:

1. User input from UI
2. Preprocessing (encoding + scaling + BMI)
3. Model inference
4. Label decoding
5. Result displayed

---

## 💾 Saved Artifacts

* `model.pth` → trained model
* `scaler.pkl` → StandardScaler
* `label_encoder.pkl` → LabelEncoder
* `columns.pkl` → feature alignment

---

## 🖥️ Web Application

The system includes a modern UI with:

* Multi-step input form
* Clean user experience
* Real-time prediction

📸 **<img width="1590" height="985" alt="screenshot" src="https://github.com/user-attachments/assets/f78dccda-565f-40f3-8546-58bbe349b1d8" />
**

---

## 🎉 Final Result

> 🚀 Built a full AI system achieving **95%+ accuracy** and deployed it as a real web application.

---

## 👨‍💻 Author

Developed as part of a deep learning & AI engineering practice project.

---

## ⭐ Conclusion

This project demonstrates:

* End-to-end ML pipeline development
* Deep learning on tabular data
* Real-world deployment readiness
* Product-level AI system design

---
