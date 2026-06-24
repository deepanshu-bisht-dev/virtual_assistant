# 🤖 Jarvis — A Terminal-Based Virtual Assistant

A simple, conversational AI assistant built in Python using the OpenAI API (GPT-4o). Jarvis runs in your terminal, remembers the context of your conversation, and responds like a chat-based assistant — built to understand how LLM-powered conversational apps work under the hood.

---

## 📌 About This Project

This project explores building a virtual assistant from scratch using OpenAI's Chat Completions API — handling conversation history, message roles, and real-time responses in a clean terminal interface.

- 🎓 B.Tech CSE (AI/ML Specialization), Future University
- 🛠️ Focus: Practical application of LLM APIs in a real, working application
- 📈 Goal: Understand and build on top of conversational AI fundamentals

---

## ✨ Features

- 💬 Continuous, context-aware conversation (remembers previous messages in the session)
- 🧠 Powered by OpenAI's `gpt-4o` model
- ⌨️ Lightweight terminal interface — no extra dependencies beyond the OpenAI SDK

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/deepanshu-bisht-dev/virtual_assistant.git
cd virtual_assistant
```

### 2. Install dependencies

```bash
pip install openai
```

### 3. Add your OpenAI API key

Open `main.py` and replace the placeholder with your own key:

```python
key = "your-api-key-here"
```

> ⚠️ **Security tip:** Don't hardcode your API key directly in the file, especially before pushing to GitHub. Instead, store it in an environment variable and load it like this:
>
> ```python
> import os
> key = os.environ.get("OPENAI_API_KEY")
> ```
>
> Then set it in your terminal before running the script:
>
> ```bash
> export OPENAI_API_KEY="your-api-key-here"   # macOS/Linux
> set OPENAI_API_KEY="your-api-key-here"       # Windows
> ```

### 4. Run Jarvis

```bash
python main.py
```

```
Jarvis: Hi I am Jarvis, How may I help you

User: <your message here>
Jarvis: <response>
```

Keep chatting — Jarvis remembers the conversation until you close the program.

---

## 🧰 Tech Stack

- **Language:** Python 3
- **API:** [OpenAI API](https://platform.openai.com/docs/) (`gpt-4o`)
- **Library:** `openai` Python SDK

---

## 🗺️ Roadmap

- [ ] Move API key to environment variables / `.env` file
- [ ] Add voice input/output for a true "assistant" feel
- [ ] Add exit command and basic error handling
- [ ] Add streaming responses instead of waiting for full completion

---

## 🤝 Connect

Always open to feedback, suggestions, or collaboration ideas.

- GitHub: [@deepanshu-bisht-dev](https://github.com/deepanshu-bisht-dev)

---

⭐ If you find this project useful or interesting, consider giving it a star!
