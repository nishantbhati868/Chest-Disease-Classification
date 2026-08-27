# 🫁 Chest Disease Classification

An end-to-end Deep Learning application for **chest disease classification from chest X-ray images**. The project integrates image processing, a trained TensorFlow/Keras model, a Flask web application, experiment/data management tools, and a prediction pipeline into a complete ML workflow.

## 📌 Project Overview

Chest X-rays are commonly used as an initial diagnostic imaging method for detecting abnormalities in the lungs and chest.

This project demonstrates how a Deep Learning model can be integrated into a real-world application where a user provides a chest X-ray image and receives a model-generated disease classification.

The project covers the complete Machine Learning lifecycle:

```text
Dataset
   ↓
Data Preparation
   ↓
Image Preprocessing
   ↓
Model Training
   ↓
Model Evaluation
   ↓
Model Saving
   ↓
Prediction Pipeline
   ↓
Flask API
   ↓
Web Interface
   ↓
Disease Classification
```

> **Disclaimer:** This project is intended for educational and demonstration purposes only. It is not a medical diagnostic tool and should not be used to make clinical decisions.

---

## ✨ Features

* 🩻 Chest X-ray image classification
* 🤖 Deep Learning model built with TensorFlow/Keras
* 🖼️ Image preprocessing and prediction pipeline
* 🌐 Flask-based web application
* 🔌 REST-style prediction endpoint
* 📦 Modular project architecture
* 📊 Machine Learning experiment workflow
* 🔄 DVC integration for data/model versioning
* 📈 MLflow integration for experiment tracking
* 🐳 Docker support
* ⚙️ Configuration through environment variables
* 🚀 Designed for local and cloud deployment

---

## 🛠️ Tech Stack

### Machine Learning & Deep Learning

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* Scikit-learn
* SciPy

### Backend

* Flask
* Flask-CORS

### MLOps

* DVC
* MLflow

### DevOps & Deployment

* Docker
* Docker Compose
* Git
* GitHub

### Development Tools

* VS Code
* Jupyter Notebook
* Python Virtual Environment

---

## 📂 Project Structure

```text
End-to-End-Chest-Disease-Classification/
│
├── .dvc/                         # DVC configuration
├── .github/                      # GitHub configuration/workflows
├── .jenkins/                     # Jenkins-related configuration
│
├── Artifacts/                    # Generated model/data artifacts
├── Config/                       # Project configuration
├── docs/                         # Documentation
├── Logs/                         # Application/training logs
├── Notebook_Experiments/         # Jupyter notebooks and experiments
│
├── Respire/
│   ├── Components/               # ML pipeline components
│   ├── Config_Entity/            # Configuration entities
│   ├── Constants/                # Project constants
│   ├── Entity/                   # Data/model entities
│   ├── Pipeline/                 # Training & prediction pipelines
│   └── Utils/                    # Utility functions
│
├── templates/
│   └── index.html                # Web interface
│
├── app.py                        # Flask application
├── main.py                       # Main pipeline entry point
├── template.py                   # Project template/configuration helper
├── params.yaml                   # Model/training parameters
├── dvc.yaml                      # DVC pipeline configuration
├── dvc.lock                      # DVC pipeline lock file
├── requirements.txt              # Python dependencies
├── setup.py                      # Python package configuration
├── Dockerfile                    # Docker image configuration
├── docker-compose.yml            # Docker Compose configuration
├── .gitignore                    # Git ignored files
└── README.md                     # Project documentation
```

---

# 🚀 Getting Started

## Prerequisites

Make sure you have the following installed:

* Python 3.10
* Git
* VS Code
* pip
* Docker *(optional)*

You can verify Python with:

```bash
python --version
```

For this project, Python 3.10 is recommended because of TensorFlow compatibility.

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/nishantbhati868/Chest-Disease-Classification.git
```

Move into the project directory:

```bash
cd Chest-Disease-Classification
```

---

## 2. Create a Virtual Environment

### Windows

```powershell
python -m venv env
```

Activate it:

```powershell
.\env\Scripts\Activate.ps1
```

You should see:

```text
(env)
```

in your terminal.

### Alternative Environment

You can also create the environment in a shorter directory path if Windows path-length issues occur:

```powershell
python -m venv C:\venvs\chest-ai
```

Activate it:

```powershell
C:\venvs\chest-ai\Scripts\Activate.ps1
```

---

## 3. Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install project dependencies:

```bash
pip install -r requirements.txt
```

Install the project package:

```bash
pip install -e .
```

---

# 🔐 Environment Variables

The application may require configuration through a `.env` file.

Create a `.env` file in the project root:

```env
API_KEY=your_api_key_here
```

### ⚠️ Security

**Never commit your `.env` file or API keys to GitHub.**

The `.env` file should remain in `.gitignore`.

Before pushing your project, verify:

```bash
git status
```

Make sure `.env` is not included in the files being committed.

---

# ▶️ Run the Application

Start the Flask application:

```bash
python app.py
```

The application runs on port `8080`.

Open your browser and visit:

```text
http://localhost:8080
```

or:

```text
http://127.0.0.1:8080
```

---

# 🔌 API Endpoint

The Flask application provides a prediction endpoint:

```text
POST /predict
```

The endpoint receives an image payload, processes the image, and passes it through the prediction pipeline.

Conceptually:

```text
Client
  ↓
POST /predict
  ↓
Image decoding
  ↓
PredictionPipeline
  ↓
Deep Learning Model
  ↓
Prediction result
  ↓
JSON response
```

---

# 🧠 Machine Learning Pipeline

The project follows a modular ML pipeline.

## 1. Data Ingestion

The required dataset is obtained and prepared for the machine learning workflow.

## 2. Data Preparation

The input data is organized into the required structure for training and validation.

## 3. Image Preprocessing

Chest X-ray images are processed into the format expected by the trained Deep Learning model.

Typical preprocessing operations include:

* Image resizing
* Normalization
* Tensor conversion
* Batch preparation

## 4. Model Training

TensorFlow/Keras is used to train the image classification model.

Training parameters are maintained through:

```text
params.yaml
```

## 5. Model Evaluation

The trained model is evaluated using appropriate classification metrics.

The project also maintains model evaluation information through project artifacts and experiment-tracking components.

## 6. Model Saving

The trained model is stored as an artifact so that it can later be loaded by the prediction pipeline.

## 7. Prediction

When a user submits a chest X-ray image:

```text
X-Ray Image
     ↓
Image Decoder
     ↓
Preprocessing
     ↓
Trained Model
     ↓
Prediction
     ↓
Classification Result
```

---

# 🔄 DVC Integration

This project includes **DVC (Data Version Control)** for managing data and ML pipeline dependencies.

Important files include:

```text
.dvc/
dvc.yaml
dvc.lock
.dvcignore
```

DVC helps maintain reproducibility by tracking data-related stages and pipeline dependencies.

To inspect the DVC pipeline:

```bash
dvc dag
```

To reproduce the pipeline:

```bash
dvc repro
```

> DVC commands may require the project's configured remote/data storage.

---

# 📊 MLflow

MLflow is included for experiment tracking and Machine Learning lifecycle management.

It can be used to track:

* Experiments
* Parameters
* Metrics
* Model versions
* Training runs

This makes it easier to compare different model experiments and maintain reproducibility.

---

# 🐳 Docker

The project also includes Docker configuration.

Build the Docker image:

```bash
docker build -t chest-disease-classification .
```

Run the container:

```bash
docker run -p 8080:8080 chest-disease-classification
```

Then open:

```text
http://localhost:8080
```

If using Docker Compose:

```bash
docker-compose up --build
```

---

# 🧪 Testing the Application

After starting the Flask server:

```bash
python app.py
```

open:

```text
http://localhost:8080
```

Upload a supported chest X-ray image through the web interface and submit it for prediction.

The application sends the image to the prediction pipeline and displays the model's classification result.

---

# 📈 Future Improvements

Possible improvements include:

* [ ] Improve model accuracy
* [ ] Add additional disease classes
* [ ] Add model confidence scores
* [ ] Add more comprehensive model evaluation
* [ ] Add automated testing
* [ ] Add CI/CD pipeline
* [ ] Deploy the application to a cloud platform
* [ ] Improve UI/UX
* [ ] Add user authentication
* [ ] Add prediction history
* [ ] Add model monitoring
* [ ] Improve explainability using Grad-CAM or similar techniques

---

# 🎯 Learning Outcomes

This project helped me gain practical experience with:

* Deep Learning
* Computer Vision
* TensorFlow/Keras
* Image Classification
* Flask API development
* ML pipeline design
* DVC
* MLflow
* Docker
* Git/GitHub
* Python project structuring
* Model deployment concepts

---

# 👨‍💻 Author

**Nishant Singh**

B.Tech Computer Science & Engineering

GitHub:
https://github.com/nishantbhati868

---

# ⭐ Acknowledgements

This project was developed for learning and demonstrating an end-to-end Machine Learning workflow involving Deep Learning, computer vision, Flask, DVC, MLflow, and deployment technologies.

---

# ⚠️ Medical Disclaimer

This application is **not a medical device** and is not intended to diagnose, treat, cure, or prevent any disease.

Predictions generated by the model should not be considered medical advice. Always consult a qualified healthcare professional for medical evaluation and diagnosis.

---

## ⭐ If you find this project useful

Consider giving the repository a ⭐ on GitHub.

Repository:

https://github.com/nishantbhati868/Chest-Disease-Classification
