# LU03 RAG Bot

A Streamlit-based chatbot that uses a knowledge base to answer questions. The included PDF documents cover Docker, Git, REST API design, and SQL indexing.

## Project structure

- `app.py` — Streamlit application
- `rag_core.py` — Retrieval-augmented generation (RAG) logic
- `knowledge_base/` — PDF documents used as source material
- `requirements.txt` — Python dependencies

## Setup

From the project directory, create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
Install the project dependencies:
python -m pip install -r requirements.txt
Run
streamlit run app.py
If the streamlit command isn’t found, try:
python -m streamlit run app.py
Knowledge base
The documents in knowledge_base/ are the source material for the chatbot. Add or replace documents there as needed. The app’s ingestion and indexing behavior depends on the implementation in
