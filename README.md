# 🌐 Advanced Website Analyzer

An **AI-powered website analysis tool** built using **Python and Streamlit**.  
This application extracts text from websites and provides intelligent insights such as **summaries, sentiment analysis, language detection, topic graphs, and AI-based question answering**.

The project uses **Large Language Models (LLM)** to analyze website content and generate summaries or answers.

---

## 🚀 Features

### 📝 Website Summary
- Extracts text content from a website
- Generates a concise **AI-based summary**

### 💬 Chat with Website
- Ask questions about the website content
- AI answers based on extracted text

### 📊 Text Statistics
- Word count analysis
- Top frequent words visualization
- Word cloud generation

### 😊 Sentiment Analysis
- Analyzes sentiment of sentences
- Displays sentiment distribution graph

### 🌍 Language Detection & Translation
- Detects the language of website content
- Translate text into multiple languages

### 🕸 Topic Relationship Graph
- Visualizes relationships between words
- Graph generated using NetworkX

### 🕷 Website Crawler
- Crawls multiple pages from the same website
- Extracts and summarizes content from each page

---

## 🛠 Tech Stack

**Programming Language**
- Python

**Framework**
- Streamlit

**Libraries**
- requests
- BeautifulSoup
- pandas
- matplotlib
- nltk
- wordcloud
- plotly
- networkx
- aiohttp
- langdetect
- googletrans

**AI Model**
- Together AI (LLM API)

---

## 📂 Project Structure
Advanced-Website-Analyzer
│
├── main.py
├── requirements.txt
├── README.md
└── venv/

---

## ⚙️ Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/advanced-website-analyzer.git
cd advanced-website-analyzer
```

### 2️⃣ Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Mac / Linux**

```bash
source venv/bin/activate
```

### 3️⃣ Install required libraries

```bash
pip install -r requirements.txt
```

### 4️⃣ Run the application

```bash
streamlit run main.py
```

The application will open automatically in your browser.

---

## 📊 Example Use Cases

* Website content analysis
* Blog or article summarization
* SEO content insights
* Sentiment analysis of website text
* Research and information extraction

---

## 🔐 API Key Note

This project uses an API key for Together AI.

For security reasons, never expose your API key publicly.

Use environment variables instead:

```python
import os
api_key = os.getenv("TOGETHER_API_KEY")
```

---

## 👩‍💻 Author

**Muskan**
B.Tech CSE (AI/ML) Student

Interested in:

* Artificial Intelligence
* Machine Learning
* Data Science
* Research

---

## ⭐ Future Improvements

* Multi-website comparison
* SEO score analysis
* Named entity recognition
* Topic modeling
* Cloud deployment

---

⭐ If you like this project, consider **starring the repository**.

---

## 🚀 How to Add This README to GitHub

1. Open **README.md** in your project
2. Paste this content
3. Save the file

Then push to GitHub:

```bash
git add README.md
git commit -m "Added project README"
git push
```
