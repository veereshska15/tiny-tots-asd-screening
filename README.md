<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&section=header&text=TinyTots&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI-Powered%20Early%20ASD%20Screening%20%7C%20Explainable%20Machine%20Learning&descAlignY=60&descSize=18" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&duration=3000&pause=900&color=00D9FF&center=true&vCenter=true&width=800&lines=AI-Powered+Developmental+Screening;Hybrid+Machine+Learning+%7C+Random+Forest+%2B+Logistic+Regression;Explainable+AI+with+SHAP;Adaptive+Questionnaire+%7C+Domain+Scoring;FastAPI+%2B+React+%2B+TypeScript" alt="Typing SVG" />

<br/><br/>

<a href="https://github.com/veereshska15/tiny-tots-asd-screening">
<img src="https://img.shields.io/github/stars/veereshska15/tiny-tots-asd-screening?style=for-the-badge&logo=github&label=STARS" />
</a>

<a href="https://github.com/veereshska15/tiny-tots-asd-screening/forks">
<img src="https://img.shields.io/github/forks/veereshska15/tiny-tots-asd-screening?style=for-the-badge&logo=github&label=FORKS" />
</a>

<a href="https://github.com/veereshska15/tiny-tots-asd-screening">
<img src="https://img.shields.io/github/last-commit/veereshska15/tiny-tots-asd-screening?style=for-the-badge&logo=git&label=LAST%20COMMIT" />
</a>

<br/><br/>

<a href="http://localhost:8080">
<img src="https://img.shields.io/badge/Frontend-React%20%7C%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
</a>

<img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />

<img src="https://img.shields.io/badge/ML-Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />

<img src="https://img.shields.io/badge/XAI-SHAP-8A2BE2?style=for-the-badge" />

</div>

---

# 🧠 TinyTots

> **TinyTots is an AI-powered early developmental screening and decision-support platform designed to analyze toddler screening responses using hybrid machine learning, domain-based scoring, adaptive questioning, and explainable AI.**

The system combines **rule-based developmental scoring** with a machine-learning ensemble consisting of:

* 🌲 Random Forest
* 📈 Logistic Regression
* 🔍 SHAP Explainable AI
* 🧩 Adaptive / conditional questions
* 📊 Domain-level analysis
* 🎯 Risk classification
* 📋 Actionable recommendations
* 📄 Automated reports
* 📈 Follow-up screening and trend comparison

> ⚠️ **Important:** TinyTots is a screening and decision-support application. It is **not intended to replace professional clinical evaluation or provide a medical diagnosis.**

---

# ✨ Why TinyTots?

Traditional screening workflows can produce a simple score without explaining the factors behind it.

TinyTots attempts to provide a richer screening workflow:

```text
                    ┌───────────────────────┐
                    │      Child Data       │
                    │  + Screening Answers  │
                    └───────────┬───────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │ Adaptive Questionnaire │
                    │  Stage 1 → Stage 2    │
                    └───────────┬───────────┘
                                │
                    ┌───────────┴───────────┐
                    │                       │
                    ▼                       ▼
             Rule-Based Score          ML Prediction
                    │               ┌───────────────┐
                    │               │ Random Forest │
                    │               │      +        │
                    │               │ Logistic Reg. │
                    │               └───────┬───────┘
                    │                       │
                    └───────────┬───────────┘
                                ▼
                      ┌──────────────────┐
                      │ Hybrid Risk Score│
                      └────────┬─────────┘
                               │
             ┌─────────────────┼─────────────────┐
             ▼                 ▼                 ▼
       Domain Analysis     SHAP Explainability  Confidence
             │                 │                 │
             └─────────────────┼─────────────────┘
                               ▼
                    ┌────────────────────┐
                    │ Recommendations &  │
                    │ Professional Report│
                    └─────────┬──────────┘
                              │
                              ▼
                       Screening History
                         & Trend Analysis
```

---

# 📊 Project Statistics

<div align="center">

<table>
<tr>
<td align="center">
<h2>2</h2>
<p>ML Models</p>
</td>

<td align="center">
<h2>16</h2>
<p>ML Features</p>
</td>

<td align="center">
<h2>3</h2>
<p>Analysis Domains</p>
</td>

<td align="center">
<h2>2</h2>
<p>Screening Stages</p>
</td>

<td align="center">
<h2>SHAP</h2>
<p>Explainability</p>
</td>
</tr>
</table>

</div>

---

# 🎯 Core Features

## 🧒 Child Information

Collects screening context including:

* Age in months
* Sex
* Ethnicity
* Jaundice history
* Family ASD history
* Screening completed by

The backend validates the supported age range of **12–48 months**.

---

## 📝 Adaptive Screening

TinyTots supports a multi-stage screening workflow:

```text
Stage 1
   │
   ├── Initial screening
   │
   ▼
Risk / trigger evaluation
   │
   ├── No additional stage required
   │
   └── Stage 2 required
             │
             ▼
       Deeper screening
```

Conditional questions can also be triggered according to previous responses.

---

## 🧠 Hybrid Machine Learning

TinyTots uses two trained models:

### 🌲 Random Forest

Primary tree-based model used for prediction and SHAP explainability.

### 📈 Logistic Regression

Secondary probabilistic model providing an additional prediction signal.

### 🔀 Ensemble

When both models are available:

```text
Ensemble Probability
=
0.60 × Random Forest
+
0.40 × Logistic Regression
```

The system can also fall back to Random Forest when Logistic Regression is unavailable.

---

# 📊 Domain-Based Analysis

Screening responses are organized into developmental domains.

```text
┌──────────────────────────────┐
│       Developmental          │
│          Analysis            │
└──────────────┬───────────────┘
               │
       ┌───────┼────────┐
       ▼       ▼        ▼
    Social   Communi-  Behavioral
             cation
       │       │        │
       └───────┼────────┘
               ▼
        Overall Risk Score
```

Each domain receives:

* Percentage score
* Item count
* Flagged items
* Interpretation

---

# 🎚️ Risk Classification

The scoring engine converts screening information into an overall score from **0–100**.

The system supports:

| Level        | Interpretation                |
| ------------ | ----------------------------- |
| 🟢 Low       | Lower screening concern       |
| 🟡 Moderate  | Moderate screening concern    |
| 🟠 High      | Higher screening concern      |
| 🔴 Very High | Significant screening concern |

The system also performs **borderline detection** when a score is close to a risk threshold.

---

# 🔍 Explainable AI — SHAP

One of TinyTots' key technical features is **Explainable AI**.

The system uses:

```text
SHAP TreeExplainer
        │
        ▼
Random Forest
        │
        ▼
Feature Contributions
        │
   ┌────┴────┐
   ▼         ▼
Risk       Protective
Factors     Factors
```

Instead of showing only:

```text
Risk Score: 67%
```

the system can provide feature-level contributions.

Example:

```text
Top factors contributing toward risk
─────────────────────────────────────
Communication difficulty      +XX%
Limited social response       +XX%
Behavioral indicators         +XX%

Factors reducing predicted risk
─────────────────────────────────────
Positive social interaction   -XX%
Other protective responses    -XX%
```

SHAP explanations are generated from the Random Forest model.

---

# 📈 Confidence Analysis

The prediction pipeline also calculates a confidence assessment.

The API can return:

```text
Confidence Percentage
Confidence Level
Low-Confidence Note
```

This helps prevent the result from being presented as absolute certainty.

---

# 🧩 Adaptive & Conditional Questions

TinyTots can determine whether additional questions should be presented based on previous answers.

```text
Question A
    │
    ▼
User Response
    │
    ├───────────────┐
    │               │
    ▼               ▼
No trigger       Trigger
                    │
                    ▼
              Follow-up
               Question
```

This creates a more flexible screening workflow than a completely static questionnaire.

---

# 📋 Recommendations Engine

The recommendation engine considers:

```text
Risk Level
     +
Domain Scores
     +
Child Age
     +
Borderline Status
     +
Screening Trend
```

It then generates structured recommendations.

Recommendations may include areas such as:

* Developmental monitoring
* Communication support
* Social interaction activities
* Professional evaluation
* Speech-language evaluation
* Early intervention
* Follow-up screening

---

# 📄 Automated Reports

TinyTots generates a detailed screening report containing information such as:

```text
Child Information
       ↓
Screening Results
       ↓
Overall Score
       ↓
Risk Classification
       ↓
Domain Analysis
       ↓
ML Transparency
       ↓
Recommendations
       ↓
Previous Screening Comparison
```

The frontend also includes client-side report generation functionality.

---

# 📈 Screening History & Trend Analysis

The backend stores previous screening results and can compare them with a new screening.

```text
Previous Screening
       │
       ▼
Current Screening
       │
       ▼
Score Comparison
       │
       ▼
Trend Detection
```

This supports follow-up analysis such as:

* Improving
* Stable
* Declining

---

# 🏗️ Project Architecture

```text
tiny-tots-assess-main/
│
├── backend/
│   ├── main.py
│   ├── predictor.py
│   ├── scorer.py
│   ├── questions.py
│   ├── recommendations.py
│   ├── explainer.py
│   ├── report.py
│   ├── storage.py
│   │
│   ├── asd_model.pkl
│   ├── asd_lr_model.pkl
│   ├── encoders.pkl
│   │
│   ├── balanced_qchat.csv
│   ├── cleaned_qchat.csv
│   └── Toddler Autism dataset July 2018.csv
│
├── screening_history/
│
├── tiny-tots-assess-main/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── screening/
│   │   │   └── ui/
│   │   │
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── pages/
│   │
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.ts
│   └── tsconfig.json
│
├── screening_history/
├── .gitignore
└── package-lock.json
```

---

# 🔌 API Documentation

The backend is built using **FastAPI**.

Base URL during local development:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

## Available Endpoints

### `GET /`

Checks API availability.

```http
GET /
```

---

### `GET /questions/stage1`

Returns the Stage 1 screening questions.

```http
GET /questions/stage1
```

---

### `GET /questions/stage2`

Returns Stage 2 screening questions.

```http
GET /questions/stage2
```

---

### `POST /questions/conditional`

Returns conditional questions triggered by the supplied answers.

```http
POST /questions/conditional
```

---

### `POST /predict`

Main screening and prediction endpoint.

```http
POST /predict
```

The response can contain:

```text
overall_score
risk_level
risk_label
borderline information
stage information
conditional questions
domain scores
model transparency
SHAP explainability
confidence
recommendations
report
comparison
trend
age adjustment
```

---

### `GET /history/{child_name}/{gender}`

Retrieves screening history.

```http
GET /history/{child_name}/{gender}
```

---

# 🧪 Machine Learning Pipeline

The ML pipeline uses the following feature structure:

```text
A1 ─┐
A2  │
A3  │
A4  │
A5  │
A6  ├── Screening Features
A7  │
A8  │
A9  │
A10 ┘

Age_Mons
Sex
Ethnicity
Jaundice
Family_mem_with_ASD
Who completed the test
```

Total:

```text
16 ML input features
```

### Prediction pipeline

```text
Raw Questionnaire
       │
       ▼
Feature Encoding
       │
       ▼
┌──────┴────────┐
│               │
▼               ▼
Random Forest   Logistic Regression
│               │
└──────┬────────┘
       ▼
Weighted Ensemble
       │
       ▼
Probability
       │
       ├───────────────┐
       ▼               ▼
SHAP             Confidence
       │               │
       └───────┬───────┘
               ▼
         Final Analysis
```

---

# 🛠️ Technology Stack

## Frontend

<p align="center">

<img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
<img src="https://img.shields.io/badge/React_Router-6-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white"/>

</p>

## Backend

<p align="center">

<img src="https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-2-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Uvicorn-Server-499848?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Pydantic-Validation-E92063?style=for-the-badge"/>

</p>

## Machine Learning

<p align="center">

<img src="https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
<img src="https://img.shields.io/badge/Random_Forest-Model-228B22?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Logistic_Regression-Model-4682B4?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SHAP-Explainable_AI-8A2BE2?style=for-the-badge"/>

</p>

## Frontend Utilities

<p align="center">

<img src="https://img.shields.io/badge/Recharts-Visualization-FF6384?style=for-the-badge"/>
<img src="https://img.shields.io/badge/jsPDF-PDF-FF0000?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Zod-Validation-3E67B1?style=for-the-badge"/>

</p>

---

# ⚙️ Installation

## 1. Clone the repository

```bash
git clone https://github.com/veereshska15/tiny-tots-asd-screening.git
cd tiny-tots-asd-screening
```

---

# 🐍 Backend Setup

Navigate to the backend:

```bash
cd backend
```

Create a virtual environment:

### Windows

```powershell
python -m venv venv
```

Activate it:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

Return to the project root:

```powershell
cd ..
```

Start FastAPI:

```powershell
python -m uvicorn backend.main:app --reload --port 8000
```

Backend:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

---

# ⚛️ Frontend Setup

Open a second terminal.

Navigate to:

```bash
cd tiny-tots-assess-main
```

Install dependencies:

```bash
npm install
```

Start Vite:

```bash
npm run dev
```

Frontend:

```text
http://localhost:8080
```

---

# 🚀 Run the Complete Application

You need **two terminals**.

### Terminal 1 — Backend

```powershell
cd backend
.\venv\Scripts\Activate.ps1
cd ..
python -m uvicorn backend.main:app --reload --port 8000
```

### Terminal 2 — Frontend

```powershell
cd tiny-tots-assess-main
npm run dev
```

Then open:

```text
http://localhost:8080
```

---

# 📸 Screenshots / Demo

> Add your real application screenshots here.

Recommended screenshots:

### 🏠 Landing Page

```text
docs/screenshots/landing.png
```

### 👶 Child Information

```text
docs/screenshots/child-info.png
```

### 📝 Questionnaire

```text
docs/screenshots/questionnaire.png
```

### 📊 Results Dashboard

```text
docs/screenshots/results.png
```

### 🔍 Explainable AI

```text
docs/screenshots/shap.png
```

### 📄 Generated Report

```text
docs/screenshots/report.png
```

Example Markdown:

```markdown
## 📸 Application Preview

| Landing | Screening | Results |
|---|---|---|
| ![Landing](docs/screenshots/landing.png) | ![Screening](docs/screenshots/questionnaire.png) | ![Results](docs/screenshots/results.png) |
```

---

# 🧪 Development Commands

### Frontend

```bash
npm run dev
```

Production build:

```bash
npm run build
```

Lint:

```bash
npm run lint
```

Tests:

```bash
npm test
```

Preview production build:

```bash
npm run preview
```

---

# 🔐 Security & Privacy

TinyTots may process sensitive developmental screening information.

Before deploying publicly:

* Do not commit API keys.
* Do not commit passwords or secrets.
* Do not expose real patient/child information.
* Use synthetic or anonymized data for demonstrations.
* Secure the backend before production deployment.
* Review `screening_history/` before sharing the repository publicly.

---

# ⚠️ Medical Disclaimer

TinyTots is an **early screening and decision-support prototype**.

It does not provide a medical diagnosis and should not replace:

* Pediatric assessment
* Developmental evaluation
* Clinical diagnosis
* Qualified healthcare professionals

Screening results should be interpreted appropriately and followed by professional evaluation when concerns are identified.

---

# 🌐 Future Roadmap

* [ ] Secure user authentication
* [ ] Cloud database integration
* [ ] Production deployment
* [ ] Doctor / clinician dashboard
* [ ] Parent dashboard
* [ ] Multilingual support
* [ ] Mobile application
* [ ] Automated model monitoring
* [ ] Improved validation with larger datasets
* [ ] Secure encrypted screening history
* [ ] Advanced longitudinal analysis
* [ ] Model performance dashboard

---

# 🏆 Project Highlights

```text
╔════════════════════════════════════════════╗
║              TINYTOTS AI                   ║
╠════════════════════════════════════════════╣
║                                            ║
║  🧠 Hybrid Machine Learning                ║
║  🔍 Explainable AI                         ║
║  📝 Adaptive Screening                     ║
║  📊 Domain-Based Analysis                  ║
║  🎯 Risk Classification                    ║
║  📈 Confidence Analysis                    ║
║  📋 Recommendations                        ║
║  📄 Automated Reports                      ║
║  📊 Screening History                      ║
║  🔄 Trend Detection                        ║
║                                            ║
╚════════════════════════════════════════════╝
```

---

# 👨‍💻 Author

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=120&text=VEERESH%20S&fontSize=42&fontColor=ffffff&animation=fadeIn&color=0:0F172A,50:0EA5E9,100:7C3AED" width="80%"/>

<br/><br/>

**AI/ML Engineering Student**

Building projects around:

`Artificial Intelligence` · `Machine Learning` · `Python` · `Full-Stack Development`

<br/>

<a href="https://github.com/veereshska15">
<img src="https://img.shields.io/badge/GitHub-veereshska15-181717?style=for-the-badge&logo=github"/>
</a>

</div>

---

# ⭐ Support

If you found TinyTots interesting:

⭐ Star the repository
🍴 Fork the project
🐛 Report issues
💡 Suggest improvements
🤝 Contribute

---

<div align="center">

### 🧠 Built with AI • ❤️ Built for Early Screening • 🚀 Built to Learn

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:7C3AED,50:0EA5E9,100:0F172A"/>

</div>
