# AI-Powered HR Interview Evaluator

A full-stack web application that helps candidates practice HR interviews by recording their video responses, transcribing them with speech recognition, and scoring them against model answers using NLP-based semantic similarity.

## How It Works

1. Log in and select an HR interview question
2. Record your answer via webcam
3. The app transcribes your speech, generates sentence embeddings using a locally-run ONNX model, and computes cosine similarity against a curated model answer
4. Receive a similarity score (0–100%) per answer and a running average across all attempts
5. Submit your session to save your final score

## Features

- Webcam video recording via the browser MediaRecorder API
- Speech-to-text transcription using Google Speech Recognition
- Semantic similarity scoring with `sentence-transformers/all-MiniLM-L6-v2` exported to ONNX Runtime for fast, dependency-light inference
- Mean pooling over token embeddings with attention mask for accurate sentence-level representations
- 18 curated HR questions with reference model answers
- Per-question score history and cumulative average tracking within a session
- User registration, login, and session management (Flask-Login + Werkzeug password hashing)
- Persistent test result storage (SQLite via SQLAlchemy + Flask-Migrate)
- Responsive UI built with Bootstrap 5

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.10, Flask 3.1 |
| NLP / Embeddings | sentence-transformers/all-MiniLM-L6-v2, ONNX Runtime |
| Similarity | scikit-learn cosine similarity |
| Speech-to-Text | SpeechRecognition (Google Web API) |
| Video Processing | MoviePy, FFmpeg |
| Database | SQLite, SQLAlchemy, Flask-Migrate |
| Auth | Flask-Login, Werkzeug |
| Frontend | Bootstrap 5, vanilla JavaScript |
| Deployment | Docker, Gunicorn |

## Installation (Local)

**Prerequisites:** Python 3.10+, FFmpeg installed on your system

```bash
git clone https://github.com/yourusername/ai-interview-evaluator.git
cd ai-interview-evaluator
pip install -r requirements.txt
python app.py
```

Open `http://localhost:8080` in your browser.

## Running with Docker

```bash
docker build -t ai-interview-evaluator .
docker run -p 8080:8080 ai-interview-evaluator
```

Visit `http://localhost:8080`.

## Project Structure

```
ai-interview-evaluator/
├── app.py               # Flask app, routes, embedding logic
├── models.py            # SQLAlchemy models (User, Video, TestResult)
├── requirements.txt
├── Dockerfile
├── onnx_model/
│   └── model.onnx       # Exported sentence-transformer model
├── templates/
│   ├── home.html
│   ├── index.html       # Main interview UI
│   ├── login.html
│   └── register.html
└── static/
    └── scripts.js       # Webcam recording, upload, scoring UI
```

## API Endpoints

| Method | Route | Description |
|---|---|---|
| GET | `/` | Landing page |
| GET/POST | `/task` | Main interview interface |
| POST | `/upload_video` | Accepts base64 video, transcribes and scores |
| POST | `/submit_test` | Saves session average score to DB |
| GET/POST | `/register` | User registration |
| GET/POST | `/login` | User login |
| GET | `/logout` | Logout |
| GET | `/reset` | Clear session score history |

## Future Enhancements

- Performance trend graphs across sessions
- Support for additional question categories (technical, behavioural)
- Multi-language response support
- Exportable score reports (PDF/CSV)
- Admin dashboard to review candidate results
