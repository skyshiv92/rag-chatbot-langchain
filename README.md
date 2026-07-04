# LLM RAG Chatbot using LangChain

A Retrieval-Augmented Generation (RAG) chatbot that answers questions from PDF documents using **LangChain**, **FAISS**, **HuggingFace Embeddings**, and **Llama-2-7B**. The application allows users to upload documents, retrieve relevant context using semantic search, and generate accurate responses through a simple Streamlit interface.

---

## Features

* PDF document ingestion
* Automatic text chunking
* Semantic embeddings using HuggingFace models
* Vector database creation with FAISS
* Context-aware question answering using Retrieval-Augmented Generation (RAG)
* Llama-2-7B integration through CTransformers
* Interactive Streamlit web application
* Docker support for deployment

---

## Tech Stack

* Python
* LangChain
* Streamlit
* FAISS
* HuggingFace Embeddings
* CTransformers
* Llama-2-7B (GGML)
* PyPDFLoader
* Docker

---

## Project Architecture

```text
PDF Documents
      │
      ▼
Document Loader
      │
      ▼
Text Chunking
      │
      ▼
Embeddings Generation
      │
      ▼
FAISS Vector Store
      │
      ▼
Similarity Search
      │
      ▼
Retrieved Context
      │
      ▼
Llama-2-7B
      │
      ▼
Generated Answer
```

---

## Project Structure

```text
├── app.py
├── src/
│   ├── helper.py
│   ├── prompt.py
├── research/
├── data/
├── vectorstore/
├── requirements.txt
├── Dockerfile
└── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/<skyshiv92>/rag-chatbot-langchain.git
cd rag-chatbot-langchain
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run app.py
```

---

## How It Works

1. Upload one or more PDF documents.
2. The documents are split into smaller chunks.
3. Each chunk is converted into vector embeddings.
4. Embeddings are stored in a FAISS vector database.
5. When a question is asked, the system retrieves the most relevant chunks.
6. The retrieved context is passed to the LLM.
7. The model generates a context-aware response.

---

## Skills Demonstrated

* Retrieval-Augmented Generation (RAG)
* Large Language Models (LLMs)
* Prompt Engineering
* Semantic Search
* Vector Databases
* Document Question Answering
* Information Retrieval
* Streamlit Application Development

---

## Future Improvements

* Multi-document conversations
* Conversation memory
* Hybrid search (BM25 + Vector Search)
* Support for multiple LLMs
* Cloud deployment on AWS/GCP
* User authentication

---

## Author

**Shiv Kant Kumar**

* GitHub: https://github.com/skyshiv92
* LinkedIn: https://www.linkedin.com/in/shivkant-kumar-63946741b/