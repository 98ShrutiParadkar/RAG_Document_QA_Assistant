
# 📄 PDF-Based Question Answering System using RAG

An AI-powered Retrieval-Augmented Generation (RAG) application that allows users to ask questions about PDF documents and receive context-based answers using semantic search and transformer-based language models.

## 🚀 Project Overview

This project implements a RAG pipeline that extracts text from PDF documents, converts text into vector embeddings, retrieves relevant information using FAISS, and generates answers using Google's FLAN-T5 model.

## ✨ Key Features

- 📁 PDF document text extraction.
- ✂️ Text chunking with overlapping segments.
- 🧠 Semantic embeddings using Sentence Transformers.
- 🔍 Similarity search using FAISS.
- 🤖 Context-based answer generation using FLAN-T5.
- 📌 Retrieves the top 3 relevant text chunks.
- 💬 Answers questions based on PDF content.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| PyMuPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| FAISS | Vector similarity search |
| Hugging Face Transformers | Language model integration |
| FLAN-T5 Small | Answer generation |
| NumPy | Numerical operations |
| Flask | Web application framework |

## ⚙️ RAG Architecture

```text
PDF Document
     |
     v
Text Extraction (PyMuPDF)
     |
     v
Text Chunking
(500 words, 100 overlap)
     |
     v
Embedding Generation
(all-MiniLM-L6-v2)
     |
     v
FAISS Vector Index
     |
     v
User Question
     |
     v
Semantic Search
(Top 3 Relevant Chunks)
     |
     v
Retrieved Context
     |
     v
FLAN-T5 Small
     |
     v
Generated Answer
```

## 🧠 Models Used

**1. Embedding Model**

`sentence-transformers/all-MiniLM-L6-v2`

Converts text chunks and user queries into numerical embeddings for semantic similarity search.

**2. Language Generation Model**

`google/flan-t5-small`

Generates answers using the context retrieved from the PDF document.

## 📦 Installation

Install the required dependencies:

```bash
pip install flask pymupdf faiss-cpu numpy sentence-transformers transformers torch
```

## 📂 Project Structure

```text
PDF-RAG-Question-Answering/
│
├── RAG.ipynb
├── requirements.txt
└── README.md
```

## 🎯 Learning Outcomes

- Understanding Retrieval-Augmented Generation (RAG).
- Working with transformer-based embedding models.
- Implementing vector search using FAISS.
- Building semantic document retrieval pipelines.
- Integrating Hugging Face language models.
- Understanding the connection between information retrieval and LLMs.

## 🔮 Future Improvements

- Support multiple PDF uploads.
- Build an interactive user interface.
- Display source page numbers.
- Improve retrieval accuracy using advanced embedding models.
- Deploy the application online.

---

**Developed as a hands-on project to explore RAG, semantic search, vector databases, and open-source Large Language Models.**
