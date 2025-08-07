# Google-Cloud-Platform-App-Deployment

# Flask App Deployment on Google Cloud Platform (GCP) 

This project demonstrates the deployment of a Flask web application on Google Cloud Platform (GCP) App Engine The app takes user inputs via a simple web form, processes them with a machine learning model, and displays results, including dynamic data visualizations using Plotly.

## Project Overview

- Flask is used as the web framework for handling HTTP requests.
- The machine learning model is loaded from a `.joblib` file and performs predictions based on user inputs.
- Plotly is used for creating interactive graphs that visualize the relationship between the model's predictions and input features.
- The application is deployed on Google Cloud Platform to make it publicly accessible.

## Features

- A web form to input user data such as age, sex, smoker status, region, etc.
- Model prediction based on the input data.
- Dynamic data visualizations using Plotly to show predicted insurance charges by different features.
- Deployed on Google Cloud Platform (App Engine).

## Prerequisites

- Python 3.12 or later
- Google Cloud SDK: Make sure to install and initialize the GCP SDK.
- GCP Project with App Engine enabled.
- Google Cloud Billing enabled.

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/your-repository.git
cd your-repository

## File Structure

GCP/
│
├── main.py              # Flask app entry point
├── requirements.txt     # List of dependencies
├── app.yaml             # GCP App Engine configuration
├── templates/           # HTML templates folder (index.html, result.html)
└── static/              # (Optional) Static files (CSS, JS, images)

Files
main.py
The main Flask app that loads the model and scaler, handles user input, performs predictions, and renders results along with dynamic Plotly graphs.

app.yaml
The configuration file that tells GCP how to run the app. This includes specifying the runtime environment, instance settings, and how to handle HTTP requests.

requirements.txt
Contains the necessary Python packages including Flask and gunicorn, which is used to run the app in production.

