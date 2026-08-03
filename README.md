# AI-Powered Resume Screening and ATS Feedback System

An ATS-style resume and job-description analyzer for academic use. It extracts resume text, compares it with a job description using TF-IDF and cosine similarity, identifies skill gaps, and stores analysis history locally.

## Run locally

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
flask --app app run --debug
```

Open `http://127.0.0.1:5000`.

## Scope and ethics

The score is an ATS-style compatibility estimate, not a hiring decision. Suggestions only recommend highlighting skills the candidate genuinely possesses.
