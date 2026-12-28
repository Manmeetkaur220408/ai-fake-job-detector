# Jobshield - AI Fake Job Detector
Jobshield is a Machine Learning and NLP project that detects fraudulent job postings and evaluates company legitimacy using an interactive 3-tab Gradio dashboard.

## Features
Live Job Analyzer: Calculates fraud probability using TF-IDF and Logistic Regression, detects red-flag phrases, and shows top influential words.
Model Analytics Dashboard: Shows model accuracy, F1-score, class distribution, and confusion matrix.
Company Intelligence & Audit: Checks company trust score based on company profile, website, logo, and recruiter email domain.

## Screenshots
Live Job Analyzer
![Live Job Analyzer](analyzer.png)
Model Analytics Dashboard
![Model Analytics](analytics.png)
Company Intelligence & Audit
![Company Audit](audit.png)

## Tools Used
Python, Pandas, NumPy, Scikit-Learn, Plotly, Gradio

## How to Run
1. Open Jobshield_Fake_Job_Detector.ipynb in Google Colab.
2. Install packages from requirements.txt.
3. Run all cells and upload fake_job_postings.csv.
