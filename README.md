# Early-Disease-Prediction-System
Machine Learning Based Early Disease Prediction and Preventive Healthcare Recommendation System 
# 🩺 Machine Learning Based Early Disease Prediction and Preventive Healthcare Recommendation System

## 📌 Project Overview

The **Machine Learning Based Early Disease Prediction and Preventive Healthcare Recommendation System Using Clinical Symptoms** is a machine learning-based web application designed to predict possible diseases based on symptoms provided by users.

The system uses machine learning techniques to analyze the selected symptoms and predict a possible disease. It also provides preventive healthcare recommendations to help users understand basic precautions and maintain better health awareness.

The main objective of this project is to demonstrate how machine learning can support early disease prediction and provide accessible preliminary healthcare information.

## 🎯 Objectives

- To develop a machine learning-based disease prediction system.
- To analyze user-provided clinical symptoms.
- To predict possible diseases using a trained machine learning model.
- To provide preventive healthcare recommendations.
- To develop a simple and user-friendly web interface.

## ✨ Key Features

- **Symptom-Based Prediction:** Users can select symptoms to obtain a possible disease prediction.
- **Machine Learning Integration:** Uses a trained machine learning model for prediction.
- **Healthcare Recommendations:** Provides preventive healthcare information based on the prediction.
- **User-Friendly Interface:** Simple web interface for interacting with the system.
- **Dataset Validation:** Includes a dataset-checking script to support dataset verification.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Frontend | HTML, CSS, JavaScript |
| Backend | Flask |
| Model Storage | Pickle (.pkl) |
| Development Tools | VS Code, Git, GitHub |

## 📂 Project Structure

```text
Early-Disease-Prediction-System/
│
├── dataset/
│
├── machine_learning/
│
├── static/
│
├── templates/
│
├── app.py
├── check_dataset.py
├── disease_model.pkl
├── symptom_columns.pkl
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Early-Disease-Prediction-System.git
```

### 2. Navigate to the project directory

```bash
cd Early-Disease-Prediction-System
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install the required dependencies

Install the Python packages used by the project, including Flask and the required machine learning and data-processing libraries.

### 6. Run the application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 🧠 Machine Learning Model

The project uses a trained machine learning model to identify possible diseases based on the symptoms selected by the user.

The trained model and symptom column information are stored in serialized `.pkl` files and used by the application during prediction.

## 🔮 Future Enhancements

- Integration of additional clinical datasets.
- Improvement of prediction accuracy through model optimization.
- Addition of more disease categories and symptoms.
- Enhanced healthcare recommendation functionality.
- Deployment of the application on a cloud platform.

## ⚠️ Disclaimer

This project is developed for academic and educational purposes. Its predictions and recommendations are not a substitute for professional medical diagnosis, treatment, or consultation.

## 👩‍💻 Developed By

**Sneha Barik**

B.Tech – Computer Science and Engineering

**Project:** Machine Learning Based Early Disease Prediction and Preventive Healthcare Recommendation System Using Clinical Symptoms
