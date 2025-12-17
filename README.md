# 🕵️ Fake News Detection

---

## 🌍 Overview
With the rapid spread of information on social media and digital platforms, misinformation and misleading news have become a serious global challenge.
Many users share content without verification, leading to confusion and misinformation.

This project aims to analyze news text and identify misleading patterns using Natural Language Processing techniques.

---

## ⚡ Features
- **Text Input** – paste any article/excerpt for analysis  
- **Keyword Detection** – flags phrases like “secret cure,” “shocking,” “fake news”  
- **Sentiment Analysis** – detects emotional/biased tone  
- **Source Credibility Check** – verifies if a link comes from a trusted domain (.gov, .edu, major news sites)  
- **Visual UI** – risk shown with colored progress bar + highlighted risky terms in the text  

---

## 🛠 Tech Stack
- **Backend:** Python, Flask  
- **NLP:** TextBlob  
- **Frontend:** HTML, Bootstrap, CSS (Glassmorphism UI ✨)  
- **Other:** Regex + Validators  

---

## 🚀 How to Run Locally
```bash
# clone the repo
git clone https://github.com/ayush4aryan/misinformation-detector.git
cd misinformation-detector

# install requirements
pip install -r requirements.txt

# download textblob corpora (only needed the first time)
python -m textblob.download_corpora

# run the app
python app.py
Then open your browser at:
👉 http://127.0.0.1:5000



💡 Future Scope
Multilingual misinformation detection
Browser Extension (analyze posts on social media feeds directly)
ML Models for advanced claim verification
👨‍💻 Developed by Team Script Kiddies
(Aalia , Gaurav, Manish , Manshi) ✨
