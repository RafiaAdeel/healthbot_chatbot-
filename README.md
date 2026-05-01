# 🩺 HealthBot — AI Health Chatbot

## 📌 Overview
HealthBot is a conversational AI health information chatbot built using prompt engineering (no fine-tuning). It uses the LLaMA 3.1 8B model via Groq API and runs in Jupyter Notebook / JupyterLite.

The chatbot is designed with strict safety guardrails to ensure it only provides general health information and avoids diagnosis or unsafe medical advice.



## ⚙️ Tech Stack
 Python
 LLaMA 3.1 8B (Groq API)
 Prompt Engineering
 Jupyter Notebook / JupyterLite


## 🚀 Features
 Health-only conversation restriction
 Emergency detection (chest pain, stroke, overdose)
 Mental health crisis detection with helplines
 No diagnosis or prescription responses
 Multi-turn memory (conversation context maintained)
 Fully prompt-driven behavior (no fine-tuning)


## 🧠 How It Works
HealthBot behavior is controlled entirely using a system prompt that defines:
Personality
Safety rules
Medical boundaries
Emergency handling
Response formatting

Every user query is processed through Groq API using LLaMA 3.1 8B.


## 📊 Test Suite
The notebook includes 7 automated tests:
General health queries
Medication safety handling
Diagnosis refusal
Emergency detection
Multi-turn memory
Off-topic rejection
Mental health crisis response


## 🔐 Security
API key must never be shared publicly
Key is stored locally in notebook only
Recommended to remove API key before uploading to GitHub
If exposed, revoke immediately from Groq dashboard

## ⚠️ Disclaimer
HealthBot provides general health information only and is not a substitute for professional medical advice. In emergencies, contact local emergency services immediately.


## 👨‍💻 Author
Rafia Adeel
