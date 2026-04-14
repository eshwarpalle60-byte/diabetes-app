# Diabetes Prediction Web Application

This document outlines the plan for building a production-ready Diabetes Prediction web application using Python, Flask, and Scikit-Learn.

## User Review Required

> [!IMPORTANT]
> Please review the chosen approach for the Machine Learning model and UI design. 
> - **Features**: The user inputs specified are Glucose, BMI, Age, Insulin, and Family History. We will train the Random Forest model using **only** these 5 features for consistency with the user interface, dropping the remaining features (Pregnancies, Blood Pressure, Skin Thickness) from the Pima dataset.
> - **Deployment**: The README will include instructions for deploying a Python Flask app. Note that Netlify is primarily for static sites, so we will focus on **Render** as the recommended hosting platform for Flask.
> - Please approve the plan so we can proceed with execution.

## Proposed Changes

We will create a new directory `diabetes_app/` inside the current workspace to house the application.

### Machine Learning Model Layer

#### [NEW] model/train_model.py
A Python script to:
- Download the Pima Indians Diabetes Dataset from a public raw URL.
- Filter the dataset to use only the required features: Glucose, BMI, Age, Insulin, DiabetesPedigreeFunction (Family History).
- Preprocess data: Replace `0` values in Glucose and BMI with the median.
- Train a Random Forest classifier.
- Export the trained model andscaler using `joblib` (`rf_model.pkl` and `scaler.pkl`).

### Backend (Flask Integration)

#### [NEW] app.py
The main Flask backend application that will:
- Serve the HTML interface.
- Provide a POST endpoint `/predict` to accept form data (Glucose, BMI, Age, Insulin, Family History).
- Load the trained `joblib` artifacts.
- Transform the input data and return the predicted diabetes risk.

### Frontend (UI & Design System)

#### [NEW] templates/index.html
A modern, semantic HTML index file focusing on:
- **SEO Best Practices**: Proper title, meta descriptions, and semantic tags.
- **Layout**: A two-column design with a sidebar for input and a main area for results.

#### [NEW] static/style.css
A premium, modern vanilla CSS design featuring:
- A curated dark mode theme with glassmorphism effects.
- Dynamic hover states and micro-animations.
- Modern typography via Google Fonts (Inter/Outfit).

### Deployment Setup

#### [NEW] requirements.txt
List of python dependencies: `Flask`, `pandas`, `scikit-learn`, `joblib`, `gunicorn`.

#### [NEW] README.md
Instructions detailing how to run the app locally and how to deploy it to a platform like Render.

## Verification Plan

### Automated/Local Tests
- Run `train_model.py` to ensure the dataset is processed and models are successfully saved.
- Run `app.py` via an asynchronous terminal command.
- Invoke the Antigravity `browser_subagent` to navigate to `localhost:5000`.
- The subagent will input sample data into the form, submit it, verify the predicted result, and create a screen recording of the interface.

### Final Delivery
- Create a `walkthrough.md` artifact showing the working application and screen recording.
