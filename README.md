**Disease Detection from Symptoms – Machine Learning Project**

**Project Overview**

This project is a machine learning-based disease prediction system that takes a list of patient symptoms as input and predicts the most likely disease along with a suggested prescription. The model is trained on a structured dataset of 1,000 medical cases, each containing up to five symptoms, the diagnosed disease, and the prescription.The key goal is to build an intelligent system that can support basic medical diagnosis using classical machine learning techniques and user-friendly symptom input.

**Features**

Accepts 1 to 5 symptoms from users in any order.
Predicts both disease and prescription using a multi-output classification model.
Implements a binary bag-of-symptoms feature engineering approach.
Uses Random Forest Classifier for robust prediction performance.
Includes feature importance analysis to understand which symptoms most influence predictions.
Simple command-line interface for interactive diagnosis.

**Technologies Used**

Python
Pandas
NumPy
Scikit-learn
Matplotlib

**How It Works**

The dataset is preprocessed to convert symptoms into binary indicators.
Label encoding is used for disease and prescription targets.
A multi-output Random Forest model is trained to predict both outputs.
The user provides symptoms through input, and the system returns the diagnosis and recommended treatment.
Feature importances are calculated and visualized to interpret model behavior.

**Future Improvements**

Deploy as a Streamlit web app for easy access and usage.
Add support for real clinical datasets to improve reliability.
Include spelling correction or auto-suggestion for user-input symptoms.
Provide alternative treatment options and medical disclaimers.

**Disclaimer**

This project is for educational and demonstration purposes only. It is not intended for real medical use or diagnosis.
