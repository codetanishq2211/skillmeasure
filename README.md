# Skill Measure AI Platform

A full-stack skill assessment platform that extracts skills from uploaded PDF resumes and generates tailored multiple-choice quizzes and coding challenges, with student and teacher dashboards.

## Features

- **Resume Parsing & Skill Extraction:** Extracts text from PDF resumes using PyMuPDF with Tesseract OCR fallback (`pytesseract` + `pdf2image`).
- **Automated Assessments:** Generates skill-matched technical quizzes and coding challenges via FastAPI.
- **Role-Based Portal:** Student login (`login.html`), resume upload (`upload.html`), quiz (`quiz.html`), coding assessment (`coding.html`), and teacher analytics dashboard (`teacher-dashboard.html`).
- **Cloud Deployment Ready:** Configured for multi-service deployment on Render via `render.yaml`.

## Project Structure

| Path | Description |
| --- | --- |
| `skill-platform/frontend/` | Static HTML/CSS/JS frontend served by the Node.js server |
| `skill-platform/node-server/` | Express server (`server.js`) handling uploads, SQLite persistence, and teacher APIs |
| `skill-platform/python-ai/` | FastAPI service (`main.py`) for resume parsing, quiz generation, and coding prompts |
| `render.yaml` | Render deployment blueprint for Node.js and Python services |
| `.env.example` | Environment variable template |

## Local Setup

### Prerequisites

- Python 3.11+
- Node.js 18+
- Tesseract OCR (required for scanned PDF fallback)

### 1. Start the Python AI Service

```bash
cd skill-platform/python-ai
python -m venv .venv
pip install -r requirements.txt
python main.py
```

Runs by default on `http://127.0.0.1:8003` (configurable via `PORT`).

### 2. Start the Node.js Server

```bash
cd skill-platform/node-server
npm install
npm start
```

Runs by default on `http://localhost:3000` (configurable via `PORT` and `PYTHON_BACKEND_URL`).

### 3. Open the App

Visit `http://localhost:3000/` in your browser.

## Privacy & Security Notes

- Uploaded resume PDFs (`uploads/`) and local SQLite databases (`*.db`) are excluded via `.gitignore` and should never be committed to version control.
- Do not commit `.env` files or personal student records.
