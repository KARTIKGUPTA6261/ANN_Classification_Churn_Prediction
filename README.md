# 🔥 Customer Churn Prediction using ANN (TensorFlow & Keras)

## 📌 Project Overview

This project predicts whether a customer will **churn (leave the bank/service)** or not using an **Artificial Neural Network (ANN)** built with **TensorFlow & Keras**.

The model is trained on customer data and deployed using **Streamlit** for real-time predictions.

---

## 🎯 Objective

To build a machine learning model that:

* Predicts customer churn probability
* Helps businesses retain customers
* Supports decision-making using data

---

## 🧠 Technologies Used

* Python 🐍
* TensorFlow / Keras 🤖
* Scikit-learn
* Pandas & NumPy
* Streamlit (for deployment)
* Pickle (for saving models)

---

## 📊 Dataset Features

The model uses the following input features:

* Credit Score
* Geography
* Gender
* Age
* Tenure
* Balance
* Number of Products
* Has Credit Card
* Is Active Member
* Estimated Salary

---

## ⚙️ Model Architecture (ANN)

* Input Layer → Number of features
* Hidden Layer 1 → 64 neurons (ReLU)
* Hidden Layer 2 → 32 neurons (ReLU)
* Output Layer → 1 neuron (Sigmoid)

---

## 🚀 Project Workflow

1. Data Preprocessing

   * Handling categorical variables (LabelEncoder & OneHotEncoder)
   * Feature scaling using StandardScaler

2. Model Training

   * Built ANN using TensorFlow/Keras
   * Used Binary Crossentropy loss
   * Optimizer: Adam

3. Model Saving

   * Saved trained model (`model.h5`)
   * Saved encoders & scaler using pickle

4. Deployment

   * Built interactive UI using Streamlit
   * Real-time prediction system

---

## 📁 Project Structure

```
ANN_Classification/
│
├── app.py
├── model.h5
├── scaler.pkl
├── label_encoder_gender.pkl
├── onehot_encoder_geo.pkl
├── requirements.txt
├── experiments.ipynb
└── README.md
```

---

## ▶️ How to Run the Project

### 1️⃣ Clone Repository

```
git clone https://github.com/yourusername/ANN-Churn-Prediction.git
cd ANN-Churn-Prediction
```

### 2️⃣ Install Dependencies

```
pip install -r requirements.txt
```

### 3️⃣ Run Streamlit App

```
streamlit run app.py
```

---

## 📈 Output

* Predicts probability of customer churn
* Displays:

  * **Churn Probability**
  * Whether customer will churn or not

---

## 💡 Example

```
Churn Probability: 0.78
➡ Customer is likely to churn
```

---

## 📌 Future Improvements

* Add more features for better accuracy
* Use advanced models (XGBoost, Deep Learning tuning)
* Deploy on cloud (AWS / Streamlit Cloud)

---

## 🤝 Contribution

Feel free to fork and improve this project.

---

## 👨‍💻 Author

**Kartik Gupta**
AI/ML Enthusiast 🚀

---
