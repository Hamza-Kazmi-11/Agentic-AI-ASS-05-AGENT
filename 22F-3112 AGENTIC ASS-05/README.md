# CareerPrep Job-Hunting Agent

An intelligent **file-driven AI agent** built in Python that automates the job application workflow by analyzing job descriptions, tailoring resumes, generating interview preparation material, and tracking applications.

This project demonstrates **Agentic AI concepts**, including file-based inputs, decision workflows, memory, and automation.

---

## 🚀 Features

### 🔹 Core Features

* **Job Analysis** — Extracts required skills and keywords from job postings
* **Skill Gap Analysis** — Compares job requirements with resume and calculates match score
* **Resume Tailoring Suggestions** — Provides actionable improvements for targeted roles
* **Interview Question Generator** — Creates role-specific technical and HR questions
* **Application Tracker** — CSV-based system to track applications, statuses, and timelines
* **Smart Reminders** — Generates reminders based on application status
* **Resume Scoring System** — Evaluates resume quality using multiple factors
* **Cover Letter Generator** — Automatically creates personalized cover letters

---

### 🔥 Advanced Features (Extra Marks)

* **Menu-Based Interface** — Interactive CLI to select jobs/resumes or run full pipeline
* **Project-to-Job Mapping** — Maps resume projects to job requirements
* **Interview Answer Generator** — Generates short, structured answers
* **Preparation Checklist Generator** — Pre-interview preparation guidance
* **Reminder Urgency System** — Categorizes reminders (Overdue, Today, Tomorrow, Week)
* **LinkedIn Message Generator** — Professional recruiter outreach message
* **JSON Memory System** — Stores agent state for tracking and reuse

---

## 🧠 Agent Architecture (GAME Framework)

**Goal:**
Assist students in job preparation by analyzing job descriptions, tailoring resumes, generating interview material, and managing applications.

**Actions:**

* Read input files (jobs, resumes, KB)
* Extract keywords and skills
* Perform matching and scoring
* Generate reports and recommendations
* Update tracker and reminders

**Memory:**

* Extracted skills
* Match scores
* Generated outputs
* Application history

**Environment:**

* Local file system (input/output folders)
* Python runtime

---

## 📁 Project Structure

```
job-hunting-agent/
├── app.py
├── requirements.txt
├── README.md
├── reflection.md
│
├── input_jobs/
├── input_resumes/
├── input_kb/
│
├── outputs/
├── tracker/
│   ├── applications.csv
│   └── memory.json
│
└── samples/
```

---

## ⚙️ Setup

No external dependencies required.

```bash
python --version   # Python 3.8+
```

---

## ▶️ How to Run

```bash
cd job-hunting-agent
python app.py
```

---

## 🖥️ Interactive Menu

```
==================================================
  CareerPrep Job-Hunting Agent
==================================================
  1.  Run Full Agent Pipeline
  2.  Score My Resume
  3.  Generate Cover Letter
  4.  View Application Tracker
  5.  Add Application to Tracker
  6.  View Reminders (with urgency)
  7.  Generate Project-to-Job Mapping
  8.  Generate Interview Answers
  9.  Generate Preparation Checklist
  10. Generate LinkedIn Message
  11. View Agent Memory
  0.  Exit
==================================================
```

---

## ⚡ Quick Start

1. Add job postings to `input_jobs/`
2. Add your resume to `input_resumes/`
3. Add knowledge base notes to `input_kb/`
4. Run `python app.py`
5. Select option **1** to run full pipeline

---

## 📊 Output Files

All outputs are saved in `outputs/`:

| File                            | Description                     |
| ------------------------------- | ------------------------------- |
| job_analysis_report.txt         | Extracted job requirements      |
| skill_gap_report.txt            | Match score and missing skills  |
| tailored_resume_suggestions.txt | Resume improvement suggestions  |
| interview_questions.txt         | Generated interview questions   |
| interview_answers.txt           | Generated answers               |
| project_mapping.txt             | Resume project alignment        |
| preparation_checklist.txt       | Interview preparation checklist |
| linkedin_message.txt            | Recruiter outreach message      |
| resume_score_report.txt         | Resume evaluation               |
| cover_letter_*.txt              | Generated cover letter          |
| reminders.txt                   | Smart reminders                 |
| final_agent_report.txt          | Full combined report            |

Tracker data:

* `tracker/applications.csv`
* `tracker/memory.json`

---

## 🧪 Resume Scoring System

The agent evaluates resumes based on:

* Skill match with job description (60%)
* Resume content depth (20%)
* Action verbs and clarity (20%)

---

## ✉️ Cover Letter Generator

Automatically generates a professional cover letter using:

* Job role and company
* Matched skills
* Structured template

---

## 🎯 Learning Outcomes

* File-driven AI agent design
* Keyword extraction and matching
* Resume-job alignment techniques
* Basic NLP concepts
* Workflow automation
* Application tracking systems

---

## 📌 Requirements

* Python 3.8+
* No external libraries required

---

## 🏁 Conclusion

This project demonstrates a **practical implementation of an AI agent** for career preparation, combining automation, analysis, and intelligent recommendations.

It can be extended into:

* Web-based dashboard (Streamlit)
* LLM-powered resume optimization
* Real-time job scraping

---
