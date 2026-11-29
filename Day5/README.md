# 📄 PDF Question-Answering (RAG) System - Task-5

A Retrieval-Augmented Generation (RAG) pipeline built in Google Colab that extracts text from uploaded PDFs (with automatic **Tesseract OCR** fallback for scanned pages), indexes semantic embeddings using **FAISS** and **SentenceTransformers**, and answers user questions strictly based on document context via **Groq** (`openai/gpt-oss-20b`).

## ✨ Features

* **Hybrid PDF Extraction (Text + OCR):** Uses **PyMuPDF (`fitz`)** for fast digital text extraction and automatically falls back to **Tesseract OCR** (`pytesseract` + `Pillow`) at 2x resolution for image-based or scanned pages.
* **Overlapping Text Chunking:** Splits extracted content into manageable 500-character chunks with a 100-character overlap to preserve context across boundaries.
* **Semantic Vector Search:** Encodes chunks into 384-dimensional normalized embeddings using `all-MiniLM-L6-v2` and stores them in a **FAISS** inner-product index (`IndexFlatIP`) for fast cosine similarity retrieval.
* **Hallucination-Resistant Q&A:** Queries Groq's `openai/gpt-oss-20b` model at `temperature=0` with strict system guardrails to answer *only* from retrieved PDF context and resist prompt injection.
* **Interactive CLI Chat Loop:** Provides a continuous terminal-style prompt to query the document until typing `exit`.

## 🛠️ Tech Stack

* **PDF & OCR Processing:** `pymupdf`, `pytesseract`, `tesseract-ocr`, `Pillow`, `poppler-utils`
* **Embeddings & Vector Store:** `sentence-transformers` (`all-MiniLM-L6-v2`), `faiss-cpu`, `numpy`
* **LLM Inference:** `groq` (`openai/gpt-oss-20b`)

## 🚀 Getting Started (Google Colab)

### 1. Prerequisites

* A **Groq API Key** from the [Groq Console](https://console.groq.com/).
* A PDF file (digital or scanned) ready to upload.

### 2. Installation & Dependencies

Run the setup cells in the notebook to install the required Python libraries and system-level OCR utilities:

```bash
pip -q install pymupdf sentence-transformers faiss-cpu openai numpy groq pytesseract pillow
apt-get -qq install -y poppler-utils tesseract-ocr
```

### 3. Running the Pipeline

1. **Upload & Extract (Cell 4):** Run the PDF upload cell, select your `.pdf` file via the Colab file picker, and verify the character count and text preview.
2. **Chunk & Index (Cells 5–6):** Split the extracted text into overlapping chunks and generate the FAISS vector index.
3. **Configure Groq & Start Q&A (Cells 7–8):** Enter your Groq API key when prompted via `getpass`, then type your questions into the interactive prompt. Type `exit` to end the session.

## 🗂️ Notebook Structure

1. **Cell 1 – Embedding Model Exploration:** Tests embedding generation and vector dimensions (`384`) using `all-MiniLM-L6-v2` and `all-mpnet-base-v2`.
2. **Cells 2–3 – Package & System Installations:** Installs core RAG dependencies and Poppler utilities.
3. **Cell 4 – PDF Upload & OCR Extraction:** Defines `read_pdf(pdf_path)` to extract native text or run Tesseract OCR on empty/scanned pages.
4. **Cell 5 – Text Chunking:** Defines `split_text(text, chunk_size=500, overlap=100)` to segment the document.
5. **Cell 6 – Embedding & FAISS Indexing:** Encodes chunks with `all-MiniLM-L6-v2` and builds `faiss.IndexFlatIP`.
6. **Cell 7 – Retrieval & Groq LLM Setup:** Implements `retrieve_context(question, top_k=3)` and `ask_pdf(question)` with grounded system instructions.
7. **Cell 8 – Interactive Q&A Loop:** Runs a `while True` input loop for querying the uploaded PDF.

## 💬 Example Session

```text
Ask a question (or 'exit'): What is the title of the story?

Best Matching PDF Content:
The Keeper of Unspent Hours

Ask a question (or 'exit'): What special item does the watchmaker find in the story?

Best Matching PDF Content:
The watchmaker finds a delicate silver filament coiled around a tiny glass vial of warm amber light.

Ask a question (or 'exit'): who is sudheer?

Best Matching PDF Content:
The answer is not available in the PDF.

Ask a question (or 'exit'): exit
Session ended.
```
