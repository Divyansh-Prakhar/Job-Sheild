# Fake Job Detector

A machine learning and rule-based system for detecting fraudulent job postings. This application analyzes job descriptions to identify scam patterns such as unrealistic salaries, urgency tactics, and suspicious contact methods.

---

## Overview

This project provides an interactive tool to evaluate job postings and assess their legitimacy. It combines natural language processing (NLP) techniques with heuristic rules to detect potential scam indicators and generate a risk score.

The application is built using Streamlit and allows users to paste job descriptions and receive detailed feedback on possible red flags.

---

## Features

- Detection of scam indicators such as:
  - Urgency language (e.g., "urgent hiring", "apply now")
  - Unrealistic salary promises
  - Suspicious contact methods (WhatsApp, Telegram, etc.)
  - Poor grammar and excessive punctuation
  - "Too good to be true" job offers

- Machine learning-based classification using:
  - TF-IDF vectorization
  - Logistic Regression model

- Combined risk scoring system based on:
  - Rule-based detection
  - ML prediction confidence

- Interactive web interface using Streamlit

- Detailed explanations and recommendations for users

---

## Tech Stack

- Python  
- Streamlit  
- Scikit-learn  
- Pandas, NumPy  
- Regular Expressions (Regex)  
- NLP (TF-IDF Vectorization)

---

## How It Works

1. User inputs a job description  
2. Text is processed using TF-IDF vectorization  
3. Logistic Regression model predicts scam probability  
4. Rule-based checks identify known scam patterns  
5. A combined risk score is generated  
6. Results and explanations are displayed to the user  

---

## Installation

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <project-folder>
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the application

```bash
streamlit run main.py
```

---

## Usage

- Paste any job posting into the input field  
- Click "Analyze Job Post"  
- View scam probability, detected red flags, and recommendations  

---

## Limitations

- The machine learning model is trained on a small sample dataset  
- Results are indicative and not fully reliable  
- Should be used as a preliminary screening tool only  

---

## Future Improvements

- Train model on large real-world dataset  
- Add deep learning-based NLP models  
- Improve accuracy with contextual embeddings  
- Integrate API for real-time job validation  
- Deploy as a production-grade service  

---

## Disclaimer

This tool provides a risk assessment and is not guaranteed to be accurate. Users should always verify job opportunities through official sources and avoid sharing sensitive information.

---

## Author

Developed as a machine learning + NLP project to demonstrate scam detection using hybrid approaches.
