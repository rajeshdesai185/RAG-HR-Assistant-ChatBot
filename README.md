# 🤖 Intelligent HR Assistant: RAG-Powered Corporate Policy Chatbot

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Framework-Flask-lightgrey.svg?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![FAISS](https://img.shields.io/badge/VectorDB-FAISS-green.svg?logo=facebook&logoColor=white)](https://github.com/facebookresearch/faiss)
[![OpenAI](https://img.shields.io/badge/LLM-Azure%20OpenAI-orange.svg?logo=openai&logoColor=white)](https://azure.microsoft.com/en-us/products/ai-services/openai-service)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

An enterprise-ready virtual HR representative built using **Retrieval-Augmented Generation (RAG)**. This application bridges the gap between employees and complex, lengthy corporate policy documentation by offering a real-time, conversational interface that answers questions with absolute accuracy.

---

## 💡 Project Perspective & Value Proposition

In modern corporate environments, employees frequently spend valuable time searching through scattered PDF policies, employee handbooks, and intranet portals to find answers regarding leave guidelines, health benefits, appraisal cycles, or compliance rules. 

This project solves this challenge by implementing an **end-to-end RAG system** that processes plain-text policy documents, computes dense vector representations, stores them locally, and uses advanced generative language models to provide answers. The chatbot is specifically designed to prevent hallucinations, ensuring that it never answers using training knowledge and strictly relies on official corporate policies uploaded by the HR team.

---

## ✨ Features & Capabilities

### 1. Conversational HR Agent
* **Context-Grounded Answering:** The LLM is strictly constrained to the uploaded company policies. If a policy is not present, the bot declines to answer, eliminating the risk of incorrect responses.
* **Contextual Conversation Memory:** Maintains memory of the last 5 turns of conversation to enable natural, multi-turn follow-up questions (e.g., asking "Am I eligible?" after querying a specific leave policy).
* **Empathetic & Professional Tone:** Configured with advanced prompt engineering rules to maintain a professional, supportive, and formal HR persona.
* **No Markdown Output:** Responses are generated in clean, plain-text format separated by line breaks, making it highly readable and adaptable to simple text frontends or voice synthesizers.

### 2. Administrative Policy Dashboard
* **Dynamic Document Ingestion:** HR administrators can upload new plain-text policies (.txt) or delete expired ones.
* **Automated Pipeline Execution:** When documents are modified, the system instantly triggers an automated pipeline to re-chunk, re-embed, and rebuild the vector database in the background.
* **Granular Similarity Attribution:** Displays a source breakdown for every answer, including:
  * The exact document name containing the information.
  * Snippets of the matched paragraphs.
  * The calculated Euclidean distance (similarity score) of each retrieved passage.

### 3. Lightweight Infrastructure
* **Local Indexing:** Uses **FAISS (Facebook AI Similarity Search)** as an in-memory vector database, avoiding network latency and recurring costs associated with cloud vector databases.
* **Stateless Data Safety:** Uploaded text policies are read, chunked, and saved locally, and the database keeps matching indices and source snippets in sync locally without exposing data to external databases.

---

## 🏗️ Technical Architecture & Data Flow

The application executes a multi-stage pipeline for document ingestion and real-time retrieval:

### A. Document Ingestion Pipeline
```
[HR Document File] ──> [Semantic Word-Overlapping Splitter] ──> [Azure OpenAI Embeddings] ──> [Local FAISS Index (.index)]
```
* **Chunking Strategy:** Documents are partitioned into overlapping word segments (50-word chunks with a 10% overlap). This design ensures that sentences or concepts split across chunk boundaries are not lost during vector retrieval.
* **Vector Embeddings:** Each chunk is converted into a 1536-dimension float32 vector using the highly efficient `text-embedding-3-small` model from Azure OpenAI.

### B. Query and Retrieval Pipeline
```
[User Query] ────> [Query Vectorization] ────> [FAISS L2 Similarity Search] ────> [Top-K Context Retrieval]
                                                                                          │
[Final Answer] <── [Azure OpenAI Chat Completion] <── [Grounded Prompt Template] <────────┘
```
1. **Query Embedding:** The user's input question is vectorized using the same embedding model.
2. **Nearest Neighbor Search:** The vector is searched against the local FAISS L2 index to find the $K$ most semantically relevant chunks.
3. **Prompt Construction:** The retrieved chunks, along with the recent conversation history, are formatted into a system-prompt container.
4. **Grounded Generation:** The LLM processes the package and responds back using only facts found in the context.

---

## 🗂️ Codebase Architecture

The project adheres to modular software engineering practices:

```
├── main.py                   # Flask server configuration, endpoint routing, and session management
├── requirements.txt          # Defined external dependencies for the Python environment
├── .env.example              # Configuration template for environmental variables
├── templates/                # Web application frontend templates
│    ├── index.html           # Main user chat interface & similarity attribution table
│    └── manage.html          # Administrative panel for file upload and indexing controls
└── rag_utils/                # RAG engine business logic
     ├── __init__.py          # Module initialization
     ├── chunking.py          # Custom semantic chunking functions
     ├── embedding.py         # Azure OpenAI text embedding interface
     ├── gpt.py               # OpenAI chat completion interface
     ├── prompts.py           # System-level guidelines and prompt constraints
     └── faiss_utils.py       # FAISS index building, persistence, loading, and query search
```

---

## 🛡️ Technical Decisions & Rationale

* **Why FAISS L2 Flat Index?** For small-to-medium enterprise policy structures (thousands of pages), flat indexes provide 100% search accuracy (recall) without the quantization distortion or indexing overhead of hierarchical approximations (like HNSW), while search times remain sub-millisecond.
* **Why Azure OpenAI?** It provides enterprise-level security, data privacy policies (ensuring data is not used to train public models), high reliability, and low API response latencies.
* **Flask Session Memory:** Utilizing secure signed cookies for session history keeps the application server stateless, allowing it to scale behind a simple load balancer without requiring a Redis or SQL session store.

---

## 🔮 Future Roadmap

* **Rich Document Parsers:** Integrating document converters (like PyPDF2 or python-docx) to support native PDF, Word, and Excel policy uploads.
* **Advanced Reranking:** Implementing a Cross-Encoder reranking step (e.g., Cohere Rerank) to improve retrieval precision before context is sent to the LLM.
* **Hybrid Search:** Combining semantic similarity with lexical keyword search (BM25) to better handle specific terms, codes, and acronyms.
* **Multi-User Isolation:** Adding authentication layers to partition vector indexes, allowing personalized policy scopes per department or role.
