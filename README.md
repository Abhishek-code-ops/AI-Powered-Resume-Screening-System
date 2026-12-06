# AI-Powered Resume Screening System

A **Machine Learning Resume Classification & Screening Web App** built with **Python, Streamlit, TF-IDF, and Scikit-Learn**.

## Overview

Classifies uploaded resumes into target job categories using a trained TF-IDF + Scikit-Learn classification pipeline (`Resume_Screening_Model.ipynb`) served through an interactive Streamlit interface (`app.py`).

## Key Features

- **Multi-Format Resume Support:** Accepts `PDF`, `DOCX`, and `TXT` resumes.
- **TF-IDF Feature Extraction:** Uses pre-trained `tfidf.pkl`, `encoder.pkl`, and `clf.zip` model artifacts for fast inference.
- **Text Cleaning Pipeline:** Strips URLs, special characters, and formatting noise before classification.
- **Streamlit Dashboard:** Instant category prediction in the browser.

## Tech Stack

- **Language:** Python
- **ML / NLP:** Scikit-Learn, TF-IDF Vectorizer, LabelEncoder, Pandas, NumPy
- **Web UI:** Streamlit

## Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/Abhishek-code-ops/AI-Powered-Resume-Screening-System.git
cd AI-Powered-Resume-Screening-System

# 2. Install dependencies
pip install streamlit scikit-learn pandas numpy PyPDF2

# 3. Run the Streamlit app
streamlit run app.py
```
