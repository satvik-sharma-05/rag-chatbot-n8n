# RAG Chatbot using n8n

This project is a Retrieval-Augmented Generation (RAG) based chatbot built using n8n.  
It retrieves relevant information from a knowledge base and generates accurate, context-aware responses using an AI model.

The project demonstrates how RAG can be implemented using low-code automation workflows for real-world AI applications.

---

## Demo

[![RAG Chatbot Demo](Capture.PNG)](https://youtu.be/Sz-O8Wl1Ckw?si=bjqmm3jnqtv0LYBU)

Click the image above to watch the full workflow demonstration.
or
Video link : https://youtu.be/Sz-O8Wl1Ckw?si=bjqmm3jnqtv0LYBU
---

## How It Works

1. Documents are ingested into the workflow  
2. Text is split into smaller chunks  
3. Embeddings are generated for each chunk  
4. Embeddings are stored in a vector database  
5. User queries are embedded at runtime  
6. Relevant chunks are retrieved using similarity search  
7. The AI model generates responses using the retrieved context  

---

## Features

- Retrieval-Augmented Generation architecture  
- Vector similarity search for relevant context  
- Context-aware AI responses  
- Reduced hallucinations  
- Fully built using n8n workflows  

---

## Tech Stack

- n8n  
- Large Language Model (LLM)  
- Embedding model  
- Vector database  

---

## Files in This Repository

- `rag basic.json`  
  n8n workflow export for the RAG chatbot  

- `Capture.PNG`  
  Screenshot of the complete n8n workflow  

- `README.md`  
  Project documentation  

---

## How to Use

1. Import `rag basic.json` into n8n  
2. Configure required credentials (LLM, embeddings, vector store)  
3. Add your documents for ingestion  
4. Execute the workflow  
5. Start interacting with the chatbot  

---

## Project Purpose

This project was built to demonstrate:
- Practical implementation of RAG  
- AI automation using n8n  
- Vector databases and embeddings  
- Real-world AI workflow design  

---

## Author

Satvik Sharma  
AI Automation and n8n Workflow Projects
