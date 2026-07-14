# 🧑‍⚕️ AI Health Assistant

> An AI-powered healthcare application that predicts the likelihood of multiple diseases using Machine Learning models and an interactive Streamlit interface.

The application analyzes patient medical information and provides instant predictions for three common diseases, demonstrating the complete workflow of **Machine Learning model development, evaluation, and deployment**.

---

# 📸 Application Preview



## 🩺 Diabetes Prediction

```markdown
![Diabetes](assets/diabetes.png)
```

---

## ❤️ Heart Disease Prediction

```markdown
![Heart](assets/heart.png)
```

---

## 🧠 Parkinson's Disease Prediction

```markdown
![Parkinson](assets/parkinsons.png)
```

---

# 🚀 Features

### 🩺 Disease Prediction

- Diabetes Risk Prediction
- Heart Disease Prediction
- Parkinson's Disease Prediction

### 🤖 Machine Learning

- Multiple ML algorithms evaluated
- Best-performing model selected for each disease
- Fast inference using serialized models

### 🎨 User Experience

- Interactive Streamlit interface
- Clean and responsive design
- User-friendly input forms
- Real-time predictions

### ⚡ Performance

- Cached model loading
- Fast prediction response
- Lightweight deployment

---

# 🧠 Machine Learning Pipeline

```text
          Medical Data
                │
                ▼
      Data Preprocessing
                │
                ▼
     Feature Engineering
                │
                ▼
      Model Training
                │
                ▼
 Model Evaluation & Selection
                │
                ▼
      Model Serialization
          (Pickle Files)
                │
                ▼
      Streamlit Application
                │
                ▼
      Disease Prediction
```

---

# 📊 Prediction Modules

## 🩺 Diabetes Prediction

Uses patient information including:

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

---

## ❤️ Heart Disease Prediction

Predicts cardiovascular disease using:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate
- Exercise-Induced Angina
- ST Depression
- Major Vessels
- Thalassemia

---

## 🧠 Parkinson's Disease Prediction

Predicts Parkinson's disease using voice-related biomarkers:

- Fundamental Frequency
- Jitter
- Shimmer
- Harmonic-to-Noise Ratio
- RPDE
- DFA
- Spread Measures
- D2
- PPE

---

# 🤖 Machine Learning Models

Several algorithms were trained and compared.

- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- Gradient Boosting
- K-Nearest Neighbors
- XGBoost

The highest-performing model for each dataset was selected and saved using **Pickle** for deployment.

---

# 🛠️ Tech Stack

## Programming

- Python

## Machine Learning

- Scikit-learn
- XGBoost

## Data Processing

- Pandas
- NumPy

## Model Deployment

- Streamlit
- Streamlit Option Menu

---

# 📂 Project Structure

```text
AI_Health_Assistant/
│
├── datasets/
│
├── models/
│   ├── diabetes_model.pkl
│   ├── heart_model.pkl
│   └── parkinsons_model.pkl
│
├── assets/
│   └── screenshots/
│
├── app.py
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/youssifshalaby/ai-health-assistant.git
```

Move into the project directory

```bash
cd ai-health-assistant
```

Create a virtual environment

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Application

```bash
streamlit run app.py
```

---

# 📈 Current Capabilities

- ✅ Diabetes Prediction
- ✅ Heart Disease Prediction
- ✅ Parkinson's Disease Prediction
- ✅ Interactive Web Interface
- ✅ Fast ML Predictions
- ✅ Multiple Trained Models
- ✅ User-Friendly Experience

---

# 🔮 Future Improvements

- [ ] Explainable AI (SHAP)
- [ ] Probability Scores
- [ ] Confidence Visualization
- [ ] Medical Report Generation (PDF)
- [ ] Electronic Health Record Integration
- [ ] Deep Learning Models
- [ ] Additional Disease Prediction Modules
- [ ] Docker Deployment
- [ ] Cloud Deployment

---

# 👨‍💻 Author

**Youssef Ayman Shalaby**

AI Engineer | Machine Learning Engineer | Data Scientist

📧 Email: youssifshalabe@gmail.com

💼 LinkedIn: https://www.linkedin.com/in/youssifshalaby

💻 GitHub: https://github.com/youssifshalaby

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

It motivates me to continue building practical AI and Machine Learning projects.

---

## 📜 License

This project is licensed under the MIT License.
