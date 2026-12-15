# Document Q&A Web Chatbot (Word2Vec & Flask)

A lightweight web-based Question & Answering chatbot built with **Python (Flask)** and **Gensim Word2Vec**. The system extracts structured Q&A pairs from PDF documents into a CSV dataset and retrieves the most relevant answers to user queries using semantic vector embeddings and cosine similarity.

---

## 👥 Authors
* **Bùi Tuấn Tú** (2121050072)
* **Bùi Kim Yến** (2121050274)

---

## ⚙️ How It Works
1. **Data Extraction & Preprocessing (`CSVMaker.py`):** Parses raw PDF documents, cleans text data, and structures Question–Answer pairs into `data.csv`.
2. **Semantic Matching (`Chatbot.py`):** Converts questions into dense vector representations using **Word2Vec** and computes **Cosine Similarity** against user input to find the best-matching answer.
3. **Web Interface (`Chatbot.py` & `index.html`):** Serves a Flask backend connected to a clean HTML/CSS chat interface for real-time interaction.

---

## 🛠️ Tech Stack
* **Backend:** Python, Flask
* **NLP & Data Processing:** Gensim (Word2Vec), Pandas / CSV, Cosine Similarity
* **Frontend:** HTML5, CSS3, JavaScript

---

## 📂 Project Structure
```text
├── CSVMaker.py       # Script to extract and convert Q&A data from PDF to CSV
├── Chatbot.py        # Flask web server & Word2Vec similarity matching logic
├── data.csv          # Processed Question-Answer dataset
├── index.html        # Frontend chat user interface
└── requitement       # Project dependencies list
