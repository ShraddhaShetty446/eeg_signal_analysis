# 🧠 NeuroDetect - Advanced EEG Seizure Detection Platform

<div align="center">

![React](https://img.shields.io/badge/React-18.2.0-blue?logo=react)
![Python](https://img.shields.io/badge/Python-3.8+-green?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-TabNet%20%7C%20QDA-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Active-success)

</div>

---

# 🎯 Overview

**NeuroDetect** is an advanced web application designed to detect **epileptic seizures from EEG (Electroencephalogram) signals** using modern machine learning techniques.

The system combines **TabNet deep learning models** and **Quadratic Discriminant Analysis (QDA)** to provide accurate EEG classification and analysis.

The platform provides:

* Real-time EEG signal analysis
* Machine learning based seizure detection
* Interactive EEG visualization
* Patient data management
* Professional medical reporting

---

# ✨ Key Features

## 🏥 Core Medical Functionality

* Real-time EEG signal analysis
* Dual machine learning models (TabNet + QDA)
* EEG waveform visualization
* Brain wave frequency analysis (Delta, Theta, Alpha, Beta, Gamma)
* Patient management system
* Professional medical report generation

---

## 🎨 User Experience

* Modern healthcare user interface
* Responsive design for mobile, tablet, and desktop
* Real-time processing indicators
* Multi-format EEG file support

Supported formats:

* `.edf`
* `.csv`
* `.mat`
* `.txt`

---

## 📊 Advanced Analytics

* Model accuracy metrics
* Confidence score analysis
* Historical analysis tracking
* Model performance comparison

---

# 🛠️ Technology Stack

## Frontend

* React 18
* React Router
* React Icons
* CSS3
* JavaScript ES6+

---

## Backend

* Python 3.8+
* FastAPI / Flask
* Uvicorn
* Pandas
* NumPy

---

## Machine Learning

* TabNet Neural Network
* Scikit-learn QDA Classifier
* SciPy Signal Processing
* Joblib Model Serialization
* Feature Engineering for EEG Signals

---

# 📋 System Requirements

| Component | Requirement             |
| --------- | ----------------------- |
| Node.js   | v16+                    |
| Python    | 3.8+                    |
| RAM       | 8GB minimum             |
| Storage   | 2GB free space          |
| Browser   | Chrome / Firefox / Edge |

---

# 🚀 Installation Guide

## 1️⃣ Clone the Repository

```
git clone https://github.com/rakeshhc22/NeuroDetect.git
cd NeuroDetect
```

---

# 2️⃣ Backend Setup

Create Python virtual environment

```
python -m venv venv
```

Activate environment

### Windows

```
venv\Scripts\activate
```

### macOS / Linux

```
source venv/bin/activate
```

Install dependencies

```
pip install -r requirements.txt
```

---

# 3️⃣ Frontend Setup

Navigate to frontend directory

```
cd frontend
```

Install dependencies

```
npm install
```

or

```
yarn install
```

---

# ⚙️ Environment Configuration

Create a `.env` file in the root directory.

```
BACKEND_HOST=localhost
BACKEND_PORT=8000
FRONTEND_PORT=3000

REACT_APP_API_URL=http://localhost:8000
REACT_APP_ENVIRONMENT=development

MAX_FILE_SIZE=100MB
UPLOAD_DIRECTORY=./uploads
ALLOWED_EXTENSIONS=.edf,.csv,.mat,.txt

MODEL_DIRECTORY=./models
TABNET_MODEL_PATH=./models/tabnet_model.zip
QDA_MODEL_PATH=./models/qda_model.pkl
```

---

# ▶️ Running the Application

## Start Backend

```
cd backend
python -m uvicorn app.main:app --reload --port 8000
```

---

## Start Frontend

```
cd frontend
npm start
```

---

# 🌐 Application Access

| Service           | URL                        |
| ----------------- | -------------------------- |
| Frontend          | http://localhost:3000      |
| Backend API       | http://localhost:8000      |
| API Documentation | http://localhost:8000/docs |

---

# 🧠 Machine Learning Architecture

## TabNet Model

* Attention-based deep learning architecture
* Designed for tabular EEG feature data
* Provides feature interpretability

### Performance

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 95.1% |
| Precision | 94.8% |
| Recall    | 95.4% |
| F1 Score  | 95.1% |

---

## QDA Model

Quadratic Discriminant Analysis statistical classifier.

### Performance

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 93.3% |
| Precision | 92.9% |
| Recall    | 93.7% |
| F1 Score  | 93.3% |

---

# 📁 Project Structure

```
NeuroDetect
│
├── frontend
│   ├── public
│   └── src
│       ├── components
│       ├── pages
│       ├── css
│       ├── App.js
│       └── index.js
│
├── backend
│   ├── app
│   │   └── main.py
│   ├── ml_models
│   └── utils
│
├── models
│   ├── tabnet_model.zip
│   └── qda_model.pkl
│
├── scripts
│
├── requirements.txt
├── package.json
└── README.md
```

---

# 🔗 API Endpoints

## Authentication

```
POST /api/auth/login
```

---

## Upload EEG File

```
POST /api/upload/eeg
```

---

## Run Analysis

```
POST /api/analyze/{file_id}
```

---

## Fetch Results

```
GET /api/analysis/{analysis_id}
```

---

# 🔐 Security

* Secure file validation
* Protected file uploads
* Data encryption
* Role-based access control
* Secure HTTPS communication

---

# 🧪 Testing

Frontend

```
npm test
```

Backend

```
pytest
```

---

# 🤝 Contributing

Steps to contribute:

1. Fork the repository
2. Create a feature branch

```
git checkout -b feature/new-feature
```

3. Commit changes

```
git commit -m "Added new feature"
```

4. Push changes

```
git push origin feature/new-feature
```

5. Create Pull Request

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Your Name**

GitHub: https://github.com/yourusername

---

# ⭐ Support the Project

If you found this project helpful:

⭐ Star the repository
🤝 Contribute to development
📢 Share with the research community

---

<div align="center">

### Made with ❤️ for healthcare innovation

</div>
