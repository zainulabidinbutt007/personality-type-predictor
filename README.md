# 🧠 Personality Type Prediction System

An end-to-end Machine Learning web application that predicts personality types — **Introvert, Extrovert, or Ambivert** — using 29 behavioral and psychological traits.

Built with Python, Scikit-learn, Support Vector Machine (SVM), and Streamlit, this project transforms behavioral inputs into interactive personality predictions.

🔗 **Live Demo:** [Try the Personality Type Predictor](https://personality-type-predictor-built-by-shahzain.streamlit.app/)

---

## 🚀 Project Overview

Personality characteristics influence how individuals interact socially, communicate, and respond to different situations.

This project demonstrates a Machine Learning approach to classifying personality patterns using a synthetic dataset containing 20,000 samples and 29 behavioral features.

Users answer questions through a simple, user-friendly interface and receive:

- **Personality Prediction:** Introvert, Extrovert, or Ambivert
- **Prediction Confidence:** Probability breakdown across the three classes
- **Interactive Visualization:** Visual representation of prediction probabilities
- **Natural Language Inputs:** Simple choices instead of confusing numerical ratings

---

## ✨ Key Features

### 1. Three-Class Personality Classification
- Introvert
- Extrovert
- Ambivert

### 2. User-Friendly Interface
- Natural language answer choices
- No need to enter raw numerical ratings
- Organized, collapsible input sections
- Clean and responsive Streamlit interface

### 3. Prediction & Visualization
- Real-time personality prediction
- Confidence breakdown across all three classes
- Interactive Plotly charts
- Color-coded prediction results

### 4. Machine Learning Pipeline
- Support Vector Machine with RBF kernel
- StandardScaler for feature scaling
- LabelEncoder for target encoding
- Permutation Importance for feature analysis

---

## 🧠 Machine Learning Model

A Support Vector Machine (SVM) classifier with an RBF kernel was trained to identify patterns across 29 behavioral features.

### Model Performance

| Evaluation Metric | Score |
|---|---:|
| Accuracy | ~99.8% |
| Weighted F1-Score | ~99.8% |
| Cross-Validation Accuracy | ~99.7% |

**Selected Model:** Support Vector Machine (SVM)

The model uses a StandardScaler to ensure input features are processed consistently with the training pipeline.

**Important:** These results reflect performance on a synthetic dataset with relatively well-separated personality classes. They should not be interpreted as evidence of equivalent accuracy on real-world personality assessments.

---

## 📊 Dataset Information

The project uses a synthetic dataset with the following characteristics:

| Dataset Detail | Description |
|---|---|
| Total Samples | 20,000 |
| Behavioral Features | 29 |
| Personality Classes | 3 |
| Feature Scale | 0–10 |
| Class Distribution | Approximately 33% each |
| Data Type | Synthetic |

The dataset includes behavioral characteristics related to social interaction, communication, preferences, and other personality-related patterns.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning |
| SVM | Personality classification |
| StandardScaler | Feature scaling |
| Streamlit | Interactive web application |
| Plotly | Interactive visualizations |
| Google Colab | Model training |
| Joblib | Model persistence |

---

## ⚙️ How It Works

1. Users answer behavioral questions through the Streamlit interface.
2. Natural language responses are converted into numerical feature values.
3. Input features are transformed using the trained StandardScaler.
4. The SVM classifier predicts one of the three personality categories.
5. Prediction probabilities are generated and displayed.
6. Results are presented through an interactive interface and visualization.

---

## 📁 Project Structure

```text
personality-type-predictor/
│
├── app.py
├── requirements.txt
├── personality_model.pkl
├── scaler.pkl
├── label_encoder.pkl
├── feature_names.pkl
├── README.md
│
└── notebooks/
    └── Model training notebooks
```

---

## 💻 Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/zainulabidinbutt007/personality-type-predictor.git
```

### 2. Navigate to the Project Directory

```bash
cd personality-type-predictor
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Launch the Application

```bash
python -m streamlit run app.py
```

Open the local application in your browser, usually at:

`http://localhost:8501`

The pre-trained model and preprocessing files are included in the repository, so model retraining is not required to run the application.

---

## 🔮 Future Improvements

- SHAP-based individual prediction explanations.
- Validation using carefully collected real-world data.
- Aggregated personality trends dashboard.
- Expanded behavioral feature analysis.
- Additional model evaluation and testing.

---

## ⚠️ Disclaimer

This project is developed for educational and portfolio demonstration purposes only.

It uses synthetic data and is not a clinically validated psychological assessment tool. Personality predictions should not be treated as psychological diagnoses or definitive descriptions of an individual's personality.

---

## 👨‍💻 Author

**Zain Ul Abidin Butt**

Python | Data Science | Machine Learning

GitHub: [zainulabidinbutt007](https://github.com/zainulabidinbutt007)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Live Application:** [Personality Type Predictor](https://personality-type-predictor-built-by-shahzain.streamlit.app/)
