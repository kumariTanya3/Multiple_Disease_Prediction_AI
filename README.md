# AI-ML Medical Prediction

A web-based application for predicting multiple health conditions—namely Breast Cancer, Diabetes, and Heart Disease—using pre-trained machine learning models presented through Streamlit.

---

##  Table of Contents

- [Project Overview](#project-overview)  
- [Features](#features)  
- [Installation](#installation)  
- [Usage](#usage)  
- [File Structure](#file-structure)  
- [Tech Stack](#tech-stack)  
- [Models & Data](#models-––-data)  
- [Contributors](#contributors)  
- [Acknowledgements](#acknowledgements)  
- [Disclaimer](#disclaimer)

---

##  Project Overview

This application allows users to assess their risk level for three major diseases:
- **Breast Cancer**
- **Diabetes**
- **Heart Disease**

By entering basic health information through a user-friendly interface, users receive real-time predictions using trained ML models :contentReference[oaicite:2]{index=2}.

---

##  Features

- **Multiple Disease Prediction**: Run predictions for Breast Cancer, Diabetes, and Heart Disease.  
- **Real-Time Results**: Instant feedback via ML models.  
- **User-Friendly UI**: Built with Streamlit for smooth interactions.  
- **Local Execution**: Runs entirely offline—no external data sharing.  
- **Authentication (if implemented)**: Optionally secure access via login (based on login.html and signup.html files present).  

---

##  Installation

1. Clone the repo:
   ```bash
   git clone https://github.com/AY-ADITI/AI-ML_Medical_prediction.git
   cd AI-ML_Medical_prediction

pip install -r requirements.txt

streamlit run app4.py

streamlit run app.py   # Breast Cancer
streamlit run app1.py  # Diabetes
streamlit run app2.py  # Heart Disease


