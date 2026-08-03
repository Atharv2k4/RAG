# ⚡ RAG — Retrieval-Augmented Generation Demo

![Python](https://img.shields.io/badge/python-3.12%2B-blue)
![ChromaDB](https://img.shields.io/badge/ChromaDB-supported-green)
![LangChain](https://img.shields.io/badge/LangChain-v1.3-blueviolet)

A clean, notebook-first RAG example that ingests text and PDF documents, builds embeddings, stores them in ChromaDB, and answers queries with a Groq LLM.

---

## ✨ What’s inside

- **Document ingestion** from `.txt` and `.pdf`
- **Chunking pipeline** with `RecursiveCharacterTextSplitter`
- **Embeddings** via `sentence-transformers`
- **Vector search** backed by `ChromaDB`
- **RAG answer generation** with `langchain-groq`
- **Notebook walkthrough** in `notebook/document.ipynb`

---

## 📁 Project structure

- `notebook/document.ipynb` — main interactive workflow
- `data/text_files/` — sample text documents
- `data/pdf/` — PDF source directory
- `data/vector_store/` — persisted Chroma vector database
- `src/rag/` — package entrypoint
- `.env` — local secrets (ignored by Git)

---

## 🚀 Setup

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirement.txt
```

> If you prefer the `pyproject.toml` install path:
>
> ```powershell
> pip install .
> ```

---

## 🔧 Environment variables

Create a local `.env` file with:

```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=your_preferred_groq_model_here
```

- `GROQ_API_KEY` is required for Groq inference.
- `GROQ_MODEL` lets you choose a current supported model instead of a deprecated default.
- `.env` is already ignored through `.gitignore`.

---

## ▶️ Usage

### Jupyter Notebook

Open `notebook/document.ipynb` and run the cells in order to:
1. ingest documents
2. split and embed text
3. persist vectors in ChromaDB
4. run retrieval
5. generate responses with Groq

### Command line

```powershell
python -m rag
```

This prints a simple confirmation message from the package entrypoint.

---

## 💡 Notes

- Keep keys and tokens out of source control.
- Use `.env` only for local development.
- If Groq reports a model deprecation, update `GROQ_MODEL` to a supported model.
- The vector store persists to `data/vector_store/` so you can reuse embeddings without recomputing them.

---

## 🛡️ Security reminder

Never commit `.env` or any API keys to GitHub. The `.gitignore` already excludes `.env` and `.venv`.

---

## 📚 Useful links

- [LangChain docs](https://python.langchain.com/)
- [ChromaDB docs](https://www.trychroma.com/docs)
- [Groq API docs](https://console.groq.com/docs)
