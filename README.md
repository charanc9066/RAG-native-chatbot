# 📄 RAG Chatbot – Chat with Multiple PDFs

A **Retrieval-Augmented Generation (RAG) based chatbot** that allows users to interact with multiple PDF documents using natural language. This project leverages modern LLMs and vector search to provide accurate, context-aware answers.

---

## 🚀 Overview

This project implements a **RAG pipeline** where documents are processed, embedded, and stored in a vector database. When a user asks a question, the system retrieves the most relevant information and generates a response using a language model.

The application supports **local deployment** and provides an interactive UI for seamless user experience.

---

## ✨ Features

- 📂 Upload and process **multiple PDF documents**
- 🔍 Semantic search using embeddings
- 🤖 Supports models from **Hugging Face & Ollama**
- 🌐 Simple UI built with **Gradio**
- 💻 Runs locally or on cloud platforms (like Kaggle)
- ⚡ Fast retrieval and response generation
- 🔗 Optional **Ngrok support** for public access  

---

## 🧠 How It Works

1. **Document Ingestion**  
   PDFs are uploaded and split into smaller chunks.

2. **Embedding Generation**  
   Each chunk is converted into vector embeddings.

3. **Vector Storage**  
   Embeddings are stored for fast similarity search.

4. **Query Processing**  
   - User query is converted into embedding  
   - Relevant chunks are retrieved  

5. **Response Generation**  
   Retrieved data + query → passed to LLM → final answer

---

## 🛠️ Tech Stack

- **Programming Language:** Python  
- **LLM Frameworks:** Hugging Face, Ollama  
- **UI:** Gradio  
- **Vector Search:** Embedding-based retrieval  
- **Deployment:** Docker / Local / Kaggle  

---

## 📦 Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/datvodinh/rag-chatbot.git
cd rag-chatbot
