# Fraudulent Job Posting Detection

A machine learning project to identify fake job advertisements using NLP and classification models.  
Built as part of my MSc studies at Queen Mary University of London.

---

## Problem

Fraudulent job postings expose job seekers to data theft and financial scams.  
This project frames detection as a binary classification task — legitimate vs. fraudulent — using the EMSCAD dataset.

---

## Dataset

**EMSCAD Fake Job Postings** — University of the Aegean  
- 17,880 job postings total  
- ~800 fraudulent (~4.8% of dataset)  
- Features: job title, description, company profile, location, employment type, and metadata flags

---

## Approach

### Text Features
- TF-IDF vectorisation on job title, description, and company profile
- Unigrams and bigrams to capture common fraud phrases

### Metadata Features
- `has_company_logo` — fraudulent posts less likely to have a logo  
- `telecommuting` — flag for remote-only postings  
- `employment_type` and `required_experience` — encoded categorically

### Models Used
- **Logistic Regression** — interpretable baseline
- **Support Vector Machine (SVM)** — strong performance on high-dimensional text

### Evaluation
- Precision, Recall, F1-score, AUC-ROC  
- Focus on **recall**: missing a fraudulent post is the more costly error

---

## Project Structure
