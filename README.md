<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=00b09b,96c93d&height=200&section=header&text=CuraMind&fontSize=70&fontColor=ffffff&animation=twinkling" width="100%" />

<img src="https://img.icons8.com/?id=47294&format=png&size=100" width="90" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2500&pause=1000&color=00b09b&center=true&vCenter=true&width=700&height=50&lines=Document-Grounded%20Q%26A%20Chatbot;Streamlit%20+%20LangChain%20+%20Pinecone" alt="Typing SVG" />

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](#)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)](#)
[![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)](#)

</div>

---

## 📖 Overview

**CuraMind** is a retrieval-augmented chatbot: PDFs are chunked and embedded (HuggingFace
embeddings), indexed in **Pinecone**, and queried through a LangChain `RetrievalQA` chain in a
Streamlit chat UI.

## 🏗️ Project Layout

```
CuraMind/
├── app.py       # Streamlit chat UI
├── data/          # Source PDFs
├── model/           # Embedding/index helpers
└── trials.ipynb        # Exploration notebook
```


## ⚡ Setup & Run

### 🪟 Windows / 🍎 macOS / 🐧 Linux
```bash
git clone https://github.com/AfnanSharif/CuraMind.git
cd CuraMind

python -m venv venv
# Windows: venv\Scripts\activate | macOS/Linux: source venv/bin/activate
pip install -r requirements.txt

# set OPENAI_API_KEY and PINECONE_API_KEY in a .env file

streamlit run app.py
```
Open **http://localhost:8501**.

---

<div align="center">

**Created by [AfnanSharif](https://github.com/AfnanSharif)** · ⭐ star this repo if it helped you

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=00b09b,96c93d&height=80&section=footer" width="100%" />

</div>
