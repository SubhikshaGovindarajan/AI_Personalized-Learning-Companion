# 🎓 AI Personalized Learning Companion
A Streamlit-based application designed to personalize learning through a clean UI and secure login system.  
This is the GitHub-safe version of the project with AI pages and API keys removed to comply with push protection.

## 📂 Project Structure
AI_Personalized-Learning-Companion/  
│  
├── app.py               # Main Streamlit UI  
├── auth.py              # User authentication logic  
├── requirements.txt     # Dependencies  
└── README.md            # Documentation  

## 🚀 Current Features (Public Version)
- 🔑 Login & authentication system  
- 🖥️ Interactive UI with sidebar navigation  
- 🧩 Modular structure ready for AI expansion  

> Full AI features (PDF Q&A, Summarizer, Test Generator) are present only in the offline working version to keep API keys secure.

## 🧠 Tech Stack
- Streamlit (UI)
- Python (Backend)
- Session-state based authentication

## ▶️ Run Locally
Create a virtual environment:
python -m venv venv

Activate it (Windows):
venv\Scripts\activate

Install dependencies:
pip install -r requirements.txt

Start the app:
streamlit run app.py

## 🔐 Security
The full version uses:
- Hugging Face API Token
- Groq LLM API Key

These were **removed** from this repo.  
To enable AI locally:
set HF_API_KEY=your_hf_key
set GROQ_API_KEY=your_groq_key

## 🔮 Future Enhancements
- Restore AI pages via `.env` secrets  
- Personalized study recommendations  
- Student progress analytics  
- Streamlit Cloud deployment  
- Encrypted user credentials  

## 👩‍💻 Author
Created as part of final-year academic AI application development.
