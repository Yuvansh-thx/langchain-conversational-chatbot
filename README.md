# Simple Conversational Chatbot (LangChain + Streamlit)

A multi-turn conversational chatbot built with **Python**, **LangChain**, and **Streamlit**.  
Unlike a one-shot Q&A app, this app remembers earlier turns in the conversation using LangChain's message types and Streamlit's session state. It runs locally with **Ollama** and also supports **OpenAI-compatible Cloud APIs** (Groq, OpenAI, OpenRouter, Gemini) for Streamlit Community Cloud deployment.

---

## How to Use the App

1. **Choose a Provider & Model** in the sidebar (defaults to local Ollama `llama3.2:1b`).
2. **Customize the System Message** (optional) to set the bot's personality or instructions (for example, `"You are a concise Python tutor."`).
3. **Chat normally** in the message box at the bottom—ask follow-up questions like `"Tell me a joke"` followed by `"Explain why that's funny"` to see it remember context.
4. Click **Clear Conversation** in the sidebar anytime to start fresh.

---

## Core Concepts Explained Simply

### 1. Why Chat Models Use Three Message Roles (`SystemMessage`, `HumanMessage`, `AIMessage`)
LLMs don't automatically "remember" past requests—each API call is stateless. To create a real conversation, we send the entire conversation list every turn, labeled by who said what:
- **`SystemMessage`:** Behind-the-scenes instructions that shape how the AI behaves (e.g., *"You are a helpful assistant"*).
- **`HumanMessage`:** Everything you typed.
- **`AIMessage`:** Everything the AI replied earlier.

### 2. How Memory Works (`st.session_state`)
Because Streamlit re-runs your Python script from top to bottom on every click or message, ordinary Python variables reset each time. `st.session_state.session_messages` acts as a temporary backpack attached to your browser tab, keeping the growing list of messages alive between turns.

### 3. Local Ollama vs. Cloud APIs
- **Ollama** runs models privately on your own computer (`http://localhost:11434`) with no API key.
- **Cloud APIs** (like Groq or Gemini) let you deploy the app on **Streamlit Community Cloud** using `st.secrets`.

---

## Run Locally

```bash
ollama pull llama3.2:1b
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
streamlit run app.py
```

Open **http://localhost:8501**.

---

## Project Structure

```text
.
├── app.py                   # Streamlit chat UI + LangChain message history
├── requirements.txt         # Python dependencies
├── .env.example             # Sample environment variables
├── .gitignore               # Excludes .venv, .env, and cache files
├── LICENSE                  # MIT License
├── README.md                # Documentation
└── notebooks/
    └── Chat Model Intro.ipynb
```
