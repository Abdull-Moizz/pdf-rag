# DocMind — PDF Q&A with Retrieval-Augmented Generation

DocMind lets you upload one or more PDFs and ask questions about them in a chat interface. It extracts text, tables, scanned pages and images from the PDFs, indexes them with a **hybrid BM25 + FAISS** retriever, and sends the most relevant passages to an LLM on **Groq** to produce the answer.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-vector%20search-0467DF)
![Groq](https://img.shields.io/badge/Groq-LLM-F55036)

---

## Features

- **Multi-PDF upload**: ask questions across several documents at once; answers stay balanced across sources.
- **Rich extraction**
  - Column-aware text extraction (PyMuPDF), so two-column papers read in the right order
  - Tables converted to Markdown with `pdfplumber`, keeping rows and columns intact
  - OCR fallback with Tesseract for scanned pages
  - Image captioning with a Groq vision model, so figures become searchable text (skipped silently if unavailable)
- **Hybrid retrieval**: dense cosine similarity (`all-MiniLM-L6-v2` + FAISS) combined with sparse BM25 keyword scoring
- **Smarter queries**: domain-safe spell correction, query expansion (synonyms/rewrites), intent detection and page-aware lookups ("what is on page 3?")
- **Word-based chunking**: about 200-word chunks with a 30-word overlap, split on sentence boundaries
- **Caching**: processed PDFs are cached by MD5 hash in `pdf_cache/`, so re-uploading a file is instant
- **Streaming answers** from `llama-3.1-8b-instant` on Groq

## How it works

```
PDF ──► ingest.py ──────────────────────────────► retriever.py ─────────────► app.py
        • text / tables / OCR / image captions     • spell-correct + expand     • builds prompt
        • sentence-aware word chunks                • BM25 + FAISS scores        • streams answer
        • embeddings (MiniLM) + FAISS + BM25        • page/source diversify      from Groq LLM
```

| File | Purpose |
|---|---|
| `app.py` | Streamlit UI: upload, processing status, chat, answer streaming |
| `ingest.py` | PDF extraction, chunking, embedding, FAISS + BM25 index building, caching |
| `retriever.py` | Hybrid retrieval, query expansion, spell correction, intent detection |
| `styles.py` | Custom CSS for the UI |
| `Data/NIPS.pdf` | Sample paper you can use to try the app |

## Getting started

### Prerequisites

- Python **3.10+**
- A free **Groq API key** from <https://console.groq.com/keys>
- *(Optional, for scanned PDFs)* [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) installed and on your `PATH`

### Installation

```bash
git clone https://github.com/Abdull-Moizz/pdf-rag.git
cd pdf-rag

python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### Configure the API key

Use **one** of the following:

- **`.env` file** in the project root (already ignored by git):
  ```env
  GROQ_API_KEY=your_groq_api_key_here
  ```
- **Streamlit secrets** in `.streamlit/secrets.toml` (used when deploying to Streamlit Cloud):
  ```toml
  GROQ_API_KEY = "your_groq_api_key_here"
  ```

### Run

```bash
streamlit run app.py
```

Open <http://localhost:8501>, upload a PDF (try `Data/NIPS.pdf`), wait for processing to finish, and start asking questions.

> The first run downloads the `all-MiniLM-L6-v2` embedding model (~90 MB).

## Tech stack

Streamlit · Groq (Llama 3.1 for answers, Llama 4 Scout for image captions) · sentence-transformers · FAISS · rank-bm25 · PyMuPDF · pdfplumber · pytesseract · pyspellchecker

## Author

**Abdul Moiz**: [GitHub](https://github.com/Abdull-Moizz) · [LinkedIn](https://www.linkedin.com/in/abdul-moiz-333027374/)
