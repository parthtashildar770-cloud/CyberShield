# 🛡️ CyberShield – AI-Powered Scam & Phishing Detection

CyberShield is a machine-learning-based cybersecurity application designed to detect suspicious URLs and potentially fraudulent messages.

It combines Machine Learning (ML) and rule-based detection techniques to identify phishing attempts, analyze suspicious patterns, and provide users with risk assessments and safety recommendations.

## ✨ Features

### 🔗 URL Phishing Detection
- Analyzes URLs for suspicious patterns.
- Identifies risky domain extensions.
- Detects suspicious keywords and URL structures.
- Checks shortened URLs and suspicious domain characteristics.

### 📩 Scam Message Detection
- Analyzes SMS, WhatsApp messages, and email content.
- Identifies suspicious language and scam-related patterns.
- Detects requests for sensitive information.
- Highlights potentially fraudulent messages.

### 📊 Risk Assessment
- Generates a risk score between 0 and 100.
- Classifies threats into four categories:
  - 🟢 Low
  - 🟡 Medium
  - 🟠 High
  - 🔴 Critical
- Displays a visual risk meter.
- Provides explanations and safety recommendations.

### 🕒 Recent Scan History
- Displays recently analyzed URLs and messages.
- Maintains scan history during the current application session.

## 🧠 Machine Learning Approach

CyberShield combines machine learning and rule-based analysis.

### 1. TF-IDF Vectorization
TF-IDF (Term Frequency–Inverse Document Frequency) converts text into numerical features for machine learning.

### 2. Logistic Regression
Logistic Regression is used to classify messages and URLs into safe and potentially fraudulent categories.

### 3. Rule-Based Detection
Additional security checks identify:
- Suspicious keywords.
- Risky domain extensions.
- Shortened URLs.
- Unusual URL structures.
- Suspicious message patterns.
- Requests for sensitive information.

### 4. Risk Scoring
Machine learning predictions and rule-based checks are combined to generate a risk score and classification.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Scikit-learn | Machine learning |
| TF-IDF | Text feature extraction |
| Logistic Regression | Classification |
| Pandas | Data processing |
| NumPy | Numerical operations |
| Joblib | Model serialization |
| HTML & CSS | Interface styling |
| SVG | Risk meter visualization |

## 📁 Project Structure

text
CyberShield/
│
├── .streamlit/
│   └── config.toml
│
├── models/
│   ├── message_model.joblib
│   └── url_model.joblib
│
├── src/
│   ├── features.py
│   ├── gauge.py
│   ├── predict.py
│   └── train.py
│
├── app.py
├── requirements.txt
└── .gitignore


## ⚙️ Installation and Setup

### Prerequisites
- Python installed on your system.
- Git installed on your system.
- Internet connection for installing dependencies.

### Step 1: Clone the Repository

bash
git clone https://github.com/parthtashildar770-cloud/CyberShield.git


### Step 2: Navigate to the Project Directory

bash
cd CyberShield


### Step 3: Create a Virtual Environment

bash
python -m venv venv


Activate it:

*Windows:*

bash
venv\Scripts\activate


*Linux / macOS:*

bash
source venv/bin/activate


### Step 4: Install Dependencies

bash
pip install -r requirements.txt


### Step 5: Run the Application

bash
streamlit run app.py


Open the application in your browser:

text
http://localhost:8501


## 🚀 How to Use CyberShield

1. Launch the CyberShield application.
2. Select URL Detection or Message Detection.
3. Enter the URL or message you want to analyze.
4. Click the Analyze button.
5. View the generated risk score and classification.
6. Review the explanation and recommended safety actions.

## 🎯 Project Objective

The primary objective of CyberShield is to improve cybersecurity awareness by helping users identify suspicious URLs and fraudulent messages.

The project aims to make phishing detection accessible through an easy-to-use interface powered by machine learning.

## 🔮 Future Enhancements

- Browser extension for real-time URL detection.
- Multilingual scam message detection.
- Improved detection using larger datasets.
- Enhanced detection of impersonation and social engineering.
- Downloadable scan reports.
- Mobile application support.

## ⚠️ Disclaimer

CyberShield is an educational project developed for cybersecurity awareness and phishing detection.

Detection results are estimates and may include false positives or false negatives. Always verify important communications through official channels.

## 👨‍💻 Project Information

*Project Name:* CyberShield

*Category:* Cybersecurity / Machine Learning

*GitHub Repository:*

https://github.com/parthtashildar770-cloud/CyberShield

---

⭐ If you find this project useful, consider starring the repository!
