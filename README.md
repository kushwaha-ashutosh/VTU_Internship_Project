# ⚡ LLM Diagnostic Assistant for EV Technicians

An AI-powered diagnostic assistant designed to help Electric Vehicle (EV) technicians quickly identify issues and retrieve accurate repair procedures using **Large Language Models (LLMs)** and **Retrieval-Augmented Generation (RAG)**.

---

## 🚀 Overview

Modern EV repair manuals are extensive and difficult to navigate during real-time diagnostics. This project solves that problem by enabling technicians to ask questions in natural language and receive **precise, context-aware, and cited answers** directly from technical documentation.

---

## 🧠 Key Features

- 🔍 Semantic Search over EV repair manuals
- 🤖 LLM-powered responses using RAG pipeline
- 📚 Source-cited answers for reliability
- ⚡ Fast retrieval using vector databases
- 🛠️ Designed for real-world EV diagnostic workflows

---

## 🏗️ System Architecture

```
User Query
↓
Embedding Model
↓
Vector Database (FAISS / Pinecone)
↓
Relevant Context Retrieval
↓
LLM (RAG Pipeline)
↓
Final Answer + Citations
```

---

## 🛠️ Tech Stack

- **Backend:** Python, FastAPI
- **LLM Framework:** LangChain
- **Embeddings:** Hugging Face / OpenAI
- **Vector Database:** FAISS (or Pinecone – planned)
- **Deployment:** Docker (planned)
- **Version Control:** Git & GitHub

---

## 📂 Project Structure

```
.
├── app/           # FastAPI backend
├── data/          # EV manuals & documents
├── embeddings/    # Vector storage
├── rag/           # RAG pipeline logic
├── utils/         # Helper functions
├── requirements.txt
└── README.md
```

---

## ⚙️ How It Works

1. EV manuals are ingested and split into chunks
2. Each chunk is converted into vector embeddings
3. Stored in a vector database for efficient retrieval
4. User asks a question
5. Relevant context is retrieved
6. LLM generates a context-aware answer with citations

---

## 📌 Current Status

🚧 **Project Stage:** Planning / Initial Development

- Designing RAG pipeline
- Evaluating embedding models
- Structuring EV manual dataset

---

## 🎯 Future Improvements

- Fine-tuned domain-specific LLM
- Real-time diagnostic suggestions
- Voice-based query support
- Cloud deployment (AWS/GCP)
- Advanced UI for technicians

---

## 👥 Team

- **Ashutosh Kushwaha** – Group Leader (Software Engineer – Backend)
- **Nagu HP** – Software Engineer – Frontend
- **Adish A M** – Software Engineer – Machine Learning
- **Likhith Gowda M A** – Software Engineer – Data
- **Himanth M** – Software Engineer – Cloud
- **Ajay Kumar** – Software Engineer – DevOps

---

## 📎 Repository

[https://github.com/kushwaha-ashutosh/VTU_Internship_Project](https://github.com/kushwaha-ashutosh/VTU_Internship_Project)

---

## 📜 License

This project is developed as part of an internship program. License details will be updated soon.

---

## 💡 Inspiration

Bridging the gap between complex EV documentation and practical diagnostics using AI.
