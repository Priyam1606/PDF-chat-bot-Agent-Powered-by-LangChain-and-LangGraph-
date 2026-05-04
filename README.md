# AI PDF Chatbot & Agent (LangChain + LangGraph)

An AI-powered chatbot that ingests PDF documents, stores embeddings in a vector database, and answers user queries using LLMs.

---

## Demo

<img width="100%" alt="Chat UI" src="https://github.com/user-attachments/assets/3a9ddea7-b718-476b-bdae-38839be20c12" />

---

## Features

- Upload and process PDF documents  
- Generate embeddings and store in vector database  
- Retrieve relevant document chunks  
- Answer questions using LLMs  
- Streaming responses  
- Graph-based workflow using LangGraph  

---

## Architecture


Frontend (Next.js)
↓
Backend (LangGraph)
├── Ingestion (PDF → Embeddings)
└── Retrieval (Query → Response)
↓
Vector Database (Supabase)


---

## Tech Stack

- Backend: Node.js, TypeScript, LangChain, LangGraph  
- AI: OpenAI  
- Database: Supabase (vector store)  
- Frontend: Next.js, React, Tailwind  

---

## Installation

```bash
git clone https://github.com/mayooear/ai-pdf-chatbot-langchain.git
cd ai-pdf-chatbot-langchain
yarn install
Environment Setup
Frontend
NEXT_PUBLIC_LANGGRAPH_API_URL=http://localhost:2024
LANGCHAIN_API_KEY=your_key
LANGGRAPH_INGESTION_ASSISTANT_ID=ingestion_graph
LANGGRAPH_RETRIEVAL_ASSISTANT_ID=retrieval_graph
Backend
OPENAI_API_KEY=your_key
SUPABASE_URL=your_url
SUPABASE_SERVICE_ROLE_KEY=your_key
Run Locally
Backend
cd backend
yarn langgraph:dev
Frontend
cd frontend
yarn dev

Open: http://localhost:3000
