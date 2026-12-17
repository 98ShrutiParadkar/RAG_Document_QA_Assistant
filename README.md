
---
title: PDF RAG Assistant
emoji: 📄
colorFrom: blue
colorTo: indigo
sdk: gradio
python_version: "3.12"
app_file: app.py
pinned: false
---

# PDF AI Assistant using RAG

An interactive PDF question-answering application using Retrieval-Augmented Generation.

## Technologies

- Python
- Gradio
- PyMuPDF
- Sentence Transformers
- FAISS
- Hugging Face Transformers
- FLAN-T5 Small

## Features

- Upload PDF documents.
- Extract and process PDF text.
- Generate semantic embeddings.
- Retrieve relevant document chunks using FAISS.
- Generate answers using FLAN-T5.
- Display retrieved document context.

## RAG Pipeline

PDF Upload → Text Extraction → Chunking → Embeddings → FAISS Search → FLAN-T5 → Answer

## Models

**Embedding:** all-MiniLM-L6-v2

**Generation:** google/flan-t5-small

## How to Use

1. Upload a PDF document.
2. Enter your question.
3. Click Ask Question.
4. View the generated answer.
5. Expand Retrieved Document Context to inspect relevant passages.

---

Developed as a hands-on project to explore Retrieval-Augmented Generation and semantic search.
