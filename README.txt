# HR Interview Answer Evaluator

This web application allows users to answer common HR interview questions and evaluates their responses using cosine similarity. Sentence Transformers are used for embedding. It also tracks the average score and displays the current score.

---

## Features

- Select from a list of common HR interview questions
- Submit your answer and receive a similarity score
- Toggle a model answer for comparison
- Track your average score across unique responses
- Session-based answer history

---

## Tech Stack

- **Frontend**: HTML, CSS, Bootstrap 5  
- **Backend**: Flask (Python)  
- **Session Management**: Flask session  
- **Containerization**: Docker (optional)  

---

## Installation (Local)

1. Clone this repository:

   ```bash
   git clone https://github.com/sahajdeepsingh651/AI_Interview_Software.git
   cd AI_Interview_Software
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the Flask app:

   ```bash
   python app.py
   ```

4. Open the app in your browser:

   [http://localhost:5000](http://localhost:5000)

---

## Running with Docker (Optional)

1. Build the Docker image:

   ```bash
   docker build -t ai_interview_software .
   ```

2. Run the container:

   ```bash
   docker run -p 5000:5000 ai_interview_software
   ```

3. Visit:

   [http://localhost:5000](http://localhost:5000)

---

## Project Structure

```
hr-interview-evaluator/
├── templates/
│   └── index.html
├── static/
│   └── style.css  # optional
├── app.py
├── Dockerfile
├── requirements.txt
├── README.md
```

---

## To Do / Future Enhancements

- Add login functionality for persistent history
- Display performance trends
- Support multi-language responses
- Export answer history and scores

---

## Credits

- [Flask Documentation](https://flask.palletsprojects.com/)
- [SentenceTransformers](https://www.sbert.net/)

---

## Disclaimer

This project was made as a quick personal project, so file structure and code optimization were not prioritized.
