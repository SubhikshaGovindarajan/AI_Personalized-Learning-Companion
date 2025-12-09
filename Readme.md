# 🎓 AI Personalized Learning Companion
A Streamlit-based application designed to enhance learning through personalized assistance and user authentication.  
This repository contains the **clean GitHub version** of the project with **no API keys** and **no AI-processing pages**.

---

## 📂 Project Structure
AI_Personalized-Learning-Companion/  
- app.py  – Main Streamlit UI with navigation  
- auth.py – Login & access control  
- requirements.txt – Dependencies  
- README.md – Documentation  

---

## 🚀 Features (Current GitHub Version)
- 🔑 User login system  
- 🖥️ Sidebar page navigation  
- 🧩 Modular structure ready for AI features

> AI pages (PDF Q&A, Summarizer, Test Generator) were removed from this repo to avoid exposing private API keys.

---

## 🧠 Tech Stack
- Streamlit (UI)  
- Python (Backend)  
- Session-state auth (Local user access handling)

---

## ▶️ Run Locally

Create & activate virtual environment:
python -m venv venv
venv\Scripts\activate



Install dependencies:
pip install -r requirements.txt



Start the app:
streamlit run app.py



---

## 🔐 Security Notes
The full version uses:
- Hugging Face Token (Embeddings)
- Groq API Key (LLM)

Keys are **not included** in this repo.  
To enable full AI functions locally:
set HF_API_KEY=your_hf_key
set GROQ_API_KEY=your_groq_key



---

## 🔮 Future Enhancements
- Restore AI pages via secure `.env` keys
- Personalized study recommendations
- Student progress analytics
- Deploy on Streamlit Cloud
- Secure hashed user credentials

---

## 👩‍💻 Author
Developed as part of final-year AI learning application work.
