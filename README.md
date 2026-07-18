<<<<<<< HEAD
# resume_analyser
A smart AI-powered tool that scans your resume against a target job description, identifies matched and missing skills, highlights unmet requirements, and provides a precise compatibility score to help you optimize your application for ATS success.
# 📄 Resume Analyzer

**Bridge the Gap Between Your Resume and the Job Description.**

A smart AI-powered tool that scans your resume against a target job description, identifies matched and missing skills, highlights unmet requirements, and provides a precise compatibility score to help you optimize your application for ATS success.

---

## 🚀 Short Description

Upload your resume and paste any job description to get an instant skill-gap analysis. The tool extracts keywords, shows you exactly what you're missing, and gives you a match percentage so you can tailor your resume before hitting "Apply."

---

## ✨ Features

- **📎 Resume Upload** – Supports PDF and DOCX file formats.
- **📝 Job Description Input** – Paste any job posting text for comparison.
- **✅ Matched Skills** – Highlights skills from your resume that align with the job.
- **❌ Unmatched Skills** – Identifies critical keywords and requirements you are missing.
- **📋 Requirements Check** – Flags mandatory qualifications that aren't present in your resume.
- **📊 Match Percentage** – Calculates an overall compatibility score (e.g., **74% Match**) based on keyword relevance and skill density.
- **💡 Actionable Insights** – Provides suggestions for keywords to add to improve your score.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React.js / HTML, CSS, JavaScript |
| Backend | Python (Flask / FastAPI) |
| NLP / Parsing | spaCy / NLTK / PyResParser |
| File Handling | PyPDF2 / python-docx |
| Deployment | Docker / Vercel / AWS (optional) |

---

## 📦 Installation & Setup

### Prerequisites
- Python 3.8+
- Node.js & npm (if using React frontend)
- Virtual environment (recommended)

### Backend Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/resume-analyzer.git
cd resume-analyzer/backend

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download spaCy language model
python -m spacy download en_core_web_sm

# Run the server
python app.py
=======
# resume_analyzer
AI-powered Resume Analyzer built with Streamlit, LangChain, and Groq. It parses PDF resumes, extracts structured candidate data, matches resumes with job descriptions, calculates a match score, identifies skills, strengths, gaps, and generates an AI-powered hiring summary.
>>>>>>> da8d9e1b37455739c50859ff81ac0552c8132356
