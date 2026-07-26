# HR Assistant RAG Chatbot

An intelligent, context-aware HR Assistant chatbot powered by **Retrieval-Augmented Generation (RAG)**. This project demonstrates how to build a highly responsive and lightweight document-based Q&A system using **Flask**, **FAISS** (Facebook AI Similarity Search) for local vector indexing, and **Azure OpenAI** for embeddings and response generation.

---

## 🌟 What I Built
This application acts as a virtual HR representative that allows employees to query company policy documents (such as leave policies, holiday calendars, and guidelines) in natural language and receive instant, precise, and polite answers grounded exclusively in the uploaded files.

### Key Features
* **Dynamic Policy Management Dashboard:** An administrative interface to upload or delete policy documents (TXT format).
* **Automated Real-Time Indexing:** Documents are automatically chunked, embedded, and added to the local FAISS search index upon upload, making them searchable instantly.
* **Context-Aware Intelligent Chat:** Interactive chat interface featuring:
  * Conversation history tracking (memory of the last 5 turns) for natural multi-turn discussions.
  * Empathy-driven, professional HR tone configuration.
  * Hallucination prevention rules (the bot will only answer using facts from the uploaded files).
* **Source Attribution:** Shows the top matching source document snippets and similarity scores alongside every generated response.
* **Fully Local Vector Database:** No heavy cloud-native vector database (like Pinecone or Qdrant) is required; it uses a high-performance local FAISS index running purely in-memory.

---

## 🏗️ Technical Architecture
The RAG pipeline operates via the following sequence:

1. **Document Chunking:** Input documents are split into overlapping word-based chunks to preserve surrounding semantic context.
2. **Text Embeddings:** Chunks are converted into high-dimensional vector representations using Azure OpenAI's `text-embedding-3-small` model.
3. **Local Vector Search:** The query vector is compared against document vectors in the FAISS index using L2 distance similarity metrics.
4. **LLM Generation:** The top matched context snippets, chat history, and prompt templates are compiled and sent to Azure OpenAI's GPT deployment to generate clean, plain-text answers.

---

## 🗂️ Project Structure

```
├── main.py               # Flask application server & route handlers
├── requirements.txt      # Project library dependencies
├── rag_utils/            # Core RAG engine modules
│    ├── __init__.py
│    ├── faiss_utils.py   # FAISS database operations and search logic
│    ├── embedding.py     # Azure OpenAI embedding integration
│    ├── gpt.py           # GPT model completion integration
│    ├── prompts.py       # Prompt engineering templates & system instructions
│    └── chunking.py      # Text processing and word-overlapping splitter
└── templates/            # Web User Interface
     ├── index.html       # Chat conversation frontend
     └── manage.html      # Document management dashboard
```
