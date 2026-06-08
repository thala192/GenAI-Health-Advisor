# 🩺 MediGenAI – Intelligent Healthcare RAG Assistant

## Overview

MediGenAI is a Generative AI-powered healthcare assistant that retrieves information from trusted NHS medical documents and provides context-aware responses to user queries. The application leverages Retrieval-Augmented Generation (RAG) to combine semantic search with large language models, ensuring that answers are grounded in authoritative healthcare content rather than relying solely on model knowledge.

The system uses OpenAI embedding models for document indexing, FAISS for efficient similarity search, and GPT-4o for generating natural language responses. Built with FastAPI and LangChain, it supports conversational interactions while maintaining domain restrictions and safety mechanisms for responsible healthcare assistance.

---

## Key Features

* AI-powered question answering using Retrieval-Augmented Generation (RAG)
* Semantic document retrieval with OpenAI embeddings
* Fast similarity search using FAISS vector database
* Conversational chat experience with memory-enabled interactions
* NHS document-based knowledge retrieval for improved reliability
* Topic-based access control and safety filtering
* FastAPI backend with interactive web interface
* Source-aware responses with healthcare disclaimers

---

## Architecture Workflow

1. User submits a healthcare-related query.
2. Query passes through topic validation and safety checks.
3. Relevant document chunks are retrieved from the FAISS vector database.
4. Retrieved context is combined with the user query.
5. GPT-4o generates an answer grounded in retrieved NHS content.
6. Response is returned along with supporting context and safety notices.

---

## Technology Stack

### Backend

* FastAPI
* Python

### Generative AI & RAG

* LangChain
* GPT-4o
* OpenAI Embeddings (`text-embedding-3-small`)

### Vector Database

* FAISS

### Document Processing

* PyPDF Loader
* Recursive Character Text Splitter

### Additional Components

* ConversationBufferMemory
* Python Dotenv
* Uvicorn

---

## Supported Healthcare Topics

The assistant currently provides information related to:

* Asthma
* Eczema
* Back Pain
* Migraine
* Type 2 Diabetes

Questions outside these supported domains are automatically restricted to maintain response quality and safety.

---

## Sample Query

**User:** What are the common symptoms of asthma?

**Assistant:** Asthma may cause wheezing, shortness of breath, chest tightness, and persistent coughing. The response is generated using information retrieved from NHS clinical documents and presented in a conversational format.

---

## Future Improvements

* Graph RAG integration for advanced medical knowledge retrieval
* Clinical ontology support using SNOMED CT and UMLS
* Multi-document citation and evidence ranking
* RAG evaluation using RAGAS metrics
* Deployment through Streamlit, Gradio, and messaging platforms
* Multi-language healthcare support

---

## Disclaimer

This project is intended for educational and research purposes only. It does not provide medical diagnosis, treatment recommendations, or professional healthcare advice. Users should consult qualified healthcare professionals for medical concerns.
