# FAQ Chatbot

A chatbot that answers questions about the CodeAlpha AI internship. Built for the CodeAlpha AI internship (Task 2).

## How it works
1. FAQs (questions, alternative wordings and answers) are stored in `faqs.json`.
2. Text is cleaned with NLTK: lowercase, remove punctuation, tokenize, remove stop words, stem.
3. TF-IDF (single words and word pairs) turns the FAQs and the user's question into vectors.
4. Cosine similarity finds the closest FAQ, and its answer is shown.
5. If the best score is below a threshold, the bot says it does not know.

## Features
- Simple chat web page (Flask, HTML, CSS, JavaScript)
- Handles reworded questions
- Test script (`test_bot.py`) to measure accuracy

## Tech used
Python, Flask, NLTK, scikit-learn

## How to run
```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt'); nltk.download('punkt_tab')"
python app.py
```
Then open http://127.0.0.1:8080

## Project files
- `app.py` Flask server
- `chatbot.py` matching logic
- `preprocess.py` text cleaning
- `faqs.json` FAQ data
- `templates/index.html` chat page