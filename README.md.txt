🏦 Credit Risk Prediction API

This project provides a machine learning model, encapsulated in a Flask API, to predict the probability of default (risk score) for loan applicants based on various financial and personal features.

The front-end is a simple, single-page HTML application that consumes the API in real-time.

🚀 How to Run Locally

Prerequisites

Python 3.8+

The two model artifact files: xgb_credit_risk_model.pkl and label_encoders.pkl (These must be placed in the root directory alongside app.py).

Steps

Clone the Repository:

git clone [YOUR_GITHUB_REPO_URL]
cd credit-risk-prediction-api


Setup Virtual Environment (Recommended):

python -m venv venv
source venv/bin/activate   # On Linux/macOS
venv\Scripts\activate      # On Windows


Install Dependencies:

pip install -r requirements.txt


Run the Flask API Server:

python app.py


The server will start running, usually at http://127.0.0.1:5000.

Open the Frontend:
Open the credit_risk_api_demo.html file in your web browser. The JavaScript in this file is configured to communicate with the local Flask server at http://127.0.0.1:5000/predict.

⚙️ Project Files

File

Description

app.py

The main Flask application that loads the ML model and exposes the /predict endpoint.

credit_risk_api_demo.html

The responsive, single-page web interface (frontend) for user input and results display.

requirements.txt

Lists all necessary Python packages for the API server.

.gitignore

Specifies files/directories to ignore in Git (e.g., model artifacts, virtual environments).

README.md

This documentation file.

💡 API Endpoints

Method

Endpoint

Description

Request Body Example

POST

/predict

Predicts the probability of default based on applicant data.

{ "person_age": 30, "person_income": 65000, "loan_amnt": 15000, ... }

GET

/

Health check.

N/A