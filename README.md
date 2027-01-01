# HridayCare.github.io
Screens tabular health indicators(blood pressure, BMI, resting heart rate, activity level) to flag preventive checkup recommedations, Aligned SDG: SDG 3(Good Health &amp; Well-being)
# HridayCare ❤️

**10-Year Coronary Heart Disease Risk Predictor**

A simple and educational Streamlit web app that estimates a person’s 10-year risk of coronary heart disease (CHD) using the classic Framingham Heart Study dataset.

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28%2B-FF4B4B)](https://streamlit.io/)
[![Status](https://img.shields.io/badge/Status-Educational-orange)]()

---

## What the Project Does

HridayCare lets users enter basic health information and instantly receive an estimated **10-year risk of coronary heart disease**.

### Input features
- Age & Sex
- Smoking status & cigarettes per day
- Education level
- Blood pressure medication
- History of stroke or hypertension
- Diabetes
- Total cholesterol
- Systolic & Diastolic blood pressure
- BMI
- Heart rate
- Blood glucose

The app trains a **Logistic Regression** model (with class balancing) on the Framingham Heart Study data and returns:
- A risk probability (%)
- A clear risk category (Low / Moderate / Higher)

> **Disclaimer**: This is an educational tool only. It is **not** a medical diagnosis and should never replace professional medical advice.

---

## Why This Project is Useful

- Makes heart-disease risk estimation accessible to everyone
- Helps students and learners understand real-world cardiovascular risk models
- Demonstrates a complete ML workflow: data → preprocessing → model → interactive web app
- Runs fully offline after setup (no account or internet required)
- Lightweight and easy to run on any computer




## Screenshots

 Home / Input Form      |        Prediction Result 
<img width="855" height="910" alt="image" src="https://github.com/user-attachments/assets/712984d5-d4fc-480d-8aea-6e0fb853f17b" />
<img width="845" height="903" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/68640c55-d86f-48ac-8e5d-a36cd37a063d" />



 


---

## How to Get Started

### 1. Prerequisites
- Python 3.8 or higher
- pip

### 2. Install dependencies
```bash
pip install streamlit scikit-learn pandas numpy

(i) Project structure
hridaycare/

├── app.py

├── framingham.csv

└── README.md

(ii) Download the dataset
Download the Framingham dataset and save it as `framingham.csv` in the project folder:

**Direct link**:  
[https://raw.githubusercontent.com/GauravPadawe/Framingham-Heart-Study/master/framingham.csv](https://raw.githubusercontent.com/GauravPadawe/Framingham-Heart-Study/master/framingham.csv)

(iii) Run the app
streamlit run app.py
Windows tip:
If streamlit is not recognized, use:
python -m streamlit run app.py



Tech Stack:
|     Component     |     Technology    |

|      Frontend     |      Streamlit     |
| Machine Learning  | scikit-learn (Logistic Regression) |
|   Data Handling   |    pandas + numpy  |
|       Dataset     | Framingham Heart Study |

Dataset: The model is trained on the public Framingham Heart Study dataset (subset with ~4,240 observations).
Key variables include demographic, lifestyle, and clinical measurements used to predict 10-year coronary heart disease risk (TenYearCHD).

Who Maintains & Contributes

HridayCare is maintained as an educational open-source project.
Original concept & data: Framingham Heart Study (public domain)
Application development: Mohsin Imam, Project author
Contributions: Bug fixes, UI improvements, additional models, and documentation are welcome

How to contribute

Fork the repository
Create a new branch (git checkout -b feature/your-feature)
Make your changes
Submit a Pull Request

Acknowledgements/Sources:

Framingham Heart Study data
Streamlit team for the excellent framework
scikit-learn community
https://raw.githubusercontent.com/GauravPadawe/Framingham-Heart-Study/master/framingham.csv
kaggle.com
who.int


This repository has been acrhived.
