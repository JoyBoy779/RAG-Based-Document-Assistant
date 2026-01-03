# 🚀 RAG System with LangChain and FastAPI 🌐

This project implements a **Retrieval-Augmented Generation (RAG) system** using **LangChain** and **FastAPI** to generate accurate, context-aware responses by combining document retrieval with large language models.

The system processes external documents, converts them into embeddings, stores them in a vector database, and retrieves the most relevant context to enhance generative responses. A FastAPI backend exposes the functionality as a scalable API.

## Key Components

- Document loading and text chunking  
- Embedding generation for semantic search  
- Vector-based retrieval of relevant context  
- Response generation using LLMs  
- FastAPI for serving the RAG pipeline as an API  

## Environment Setup

Create a `.env` file in the root directory and add:
```bash
OPENAI_API_KEY=""
```