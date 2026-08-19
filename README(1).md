# 🩺 Cancer Risk Prediction System

A machine-learning based web application that predicts **cancer risk** from selected health and lifestyle factors. The project combines a trained **Random Forest** model with a **Flask** web application, user authentication, SQLite storage, and prediction-history tracking.

> **Live Demo:** https://chandraharshini.github.io/cancer-predication/

## 📌 Project Overview

The Cancer Risk Prediction System is designed as an educational machine-learning project to demonstrate how health-related tabular data can be processed, modeled, and integrated into a web application.

The application accepts the following inputs:

- Age
- Gender
- BMI
- Smoking
- Genetic Risk
- Physical Activity
- Alcohol Intake
- Cancer History

The prediction pipeline scales the continuous features (`Age`, `BMI`, `PhysicalActivity`, and `AlcoholIntake`), sends the processed values to the trained model, and returns a **Cancer / No Cancer** prediction with a confidence score.

## ✨ Features

- 🔍 Cancer-risk prediction using machine learning
- 🌲 Random Forest classification model
- 📊 Feature scaling with `StandardScaler`
- 🧑‍💻 Flask backend
- 🔐 User registration and login
- 🔒 Password hashing using Werkzeug
- 🗃️ SQLite database
- 🧾 Prediction history for logged-in users
- 📈 Cancer / No Cancer prediction counts in history
- ⚡ Real-time prediction through a web form
- 🧪 Legacy prediction route retained for the original implementation

## 🧠 Machine Learning

The prediction module loads a trained Random Forest model and scaler from:

```text
rf_model.pkl
scaler.pkl
```

The application uses these features:

```text
Age
Gender
BMI
Smoking
GeneticRisk
PhysicalActivity
AlcoholIntake
CancerHistory
```

The prediction process is:

```text
User Input
    ↓
DataFrame Creation
    ↓
Feature Scaling
    ↓
Random Forest Model
    ↓
Prediction Probability
    ↓
Cancer / No Cancer
    ↓
Confidence Score
```

The model returns the class with the highest predicted probability and exposes that probability as the prediction confidence.

## 📊 Dataset

The project uses:

```text
The_Cancer_data_1500_V2.csv
```

The notebooks include data loading, exploration, preprocessing, model training, model comparison, and evaluation experiments.

Several classification algorithms were explored in the machine-learning work, including:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- SVM
- k-NN
- Naive Bayes
- CatBoost
- XGBoost
- LightGBM

The deployed application uses the saved Random Forest model for prediction.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Flask | Web backend |
| Pandas | Data processing |
| Scikit-learn | Machine learning and preprocessing |
| Joblib | Model/scaler loading |
| SQLite | User and prediction storage |
| Werkzeug | Password hashing |
| Jupyter Notebook | Data analysis and experimentation |
| HTML/CSS | Frontend interface |

## 📂 Project Structure

```text
cancer-predication/
│
├── app.py
├── predict.py
├── db.py
├── requirements.txt
│
├── rf_model.pkl
├── scaler.pkl
│
├── The_Cancer_data_1500_V2.csv
│
├── cancer_pred.ipynb
├── cancer-prediction.ipynb
├── cancer-risk-prediction.ipynb
├── matplot.ipynb
│
├── templates/
│   ├── home.html
│   ├── predict.html
│   ├── login.html
│   ├── register.html
│   ├── history.html
│   └── index.html
│
└── data/
    └── cancer_app.db
```

## 🚀 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/chandraharshini/cancer-predication.git
cd cancer-predication
```

### 2. Create a virtual environment

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

macOS/Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The current requirements include Flask, Pandas, Scikit-learn, Joblib, and Werkzeug.

### 4. Make sure model files are present

Keep these files in the project root:

```text
rf_model.pkl
scaler.pkl
```

### 5. Start the Flask application

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000/
```

## 🔐 User Authentication

Users can create an account with:

- Username
- Email
- Password
- Password confirmation

Passwords are stored as hashes rather than plain text. The application also prevents duplicate usernames and email addresses.

## 🗃️ Database

The application uses SQLite and creates:

```text
data/cancer_app.db
```

Two main tables are used:

### `users`

Stores:

- User ID
- Username
- Email
- Password hash
- Account creation time

### `predictions`

Stores:

- User ID
- Prediction timestamp
- Input health/lifestyle values
- Prediction label
- Diagnosis code
- Confidence score

Logged-in users can view their prediction history.

## 🔌 Flask Routes

| Route | Purpose |
|---|---|
| `/` | Home page |
| `/predict` | Cancer-risk prediction |
| `/register` | User registration |
| `/login` | User login |
| `/logout` | Logout |
| `/history` | View prediction history |
| `/legacy` | Original/legacy prediction interface |
| `/legacy/predict` | Legacy prediction endpoint |

## 📦 Requirements

The main Python dependencies are:

```text
Flask >= 3.0
Pandas >= 2.0
Scikit-learn >= 1.5
Joblib >= 1.3
Werkzeug >= 3.0
```

## ⚠️ Important Disclaimer

This project is intended for **educational and demonstration purposes only**.

It is **not a medical diagnostic tool** and should not be used to diagnose cancer, determine treatment, or replace advice from a qualified healthcare professional. A machine-learning prediction or confidence score does not establish a medical diagnosis.

## 🔮 Future Improvements

- Improve model performance with larger and more diverse datasets
- Add cross-validation and automated model comparison to the deployment pipeline
- Add explainable-AI features such as SHAP
- Add interactive charts for prediction history
- Improve input validation and error handling
- Add a production-grade database
- Deploy the Flask backend on a suitable cloud platform
- Add API endpoints for external applications
- Add automated model retraining
- Add stronger production security and secret management

## 👩‍💻 Author

**Chandra Harshini**

Data Science Student | Machine Learning & Web Development

### 🔗 Project Links

- 🌐 Live Project: https://chandraharshini.github.io/cancer-predication/
- 💻 GitHub: https://github.com/chandraharshini

---

⭐ If you find this project useful, consider giving the repository a star!
