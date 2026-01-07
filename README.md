Below is a **corrected and ready-to-use README** based on your current folder structure.

You already have:

* `rag basic.json` (workflow)
* `Capture.PNG` (workflow screenshot)

No need to create an `assets` folder unless you want to later.

---

# RAG Chatbot using n8n

## Overview

This project implements a Retrieval-Augmented Generation (RAG) based chatbot using n8n.
The chatbot retrieves relevant information from a vector store and uses a Large Language Model to generate accurate, context-aware responses grounded in external data.

This project demonstrates how RAG can be implemented using low-code automation tools for real-world AI applications.

---

## How It Works

1. Documents are ingested into the workflow
2. Text is split into smaller chunks
3. Each chunk is converted into embeddings
4. Embeddings are stored in a vector database
5. User queries are embedded at runtime
6. Relevant chunks are retrieved using similarity search
7. The LLM generates a response using the retrieved context

---

## Features

* Retrieval-Augmented Generation architecture
* Vector similarity search
* Context-aware AI responses
* Reduced hallucinations
* Built fully using n8n workflows

---

## Tech Stack

* n8n
* Vector database
* Embedding model
* Large Language Model

---

## Workflow Screenshot

```md
![RAG Chatbot Workflow](./Capture.PNG)
```

This screenshot shows the complete n8n workflow for document ingestion, retrieval, and response generation.

---

## Demo Video

A full demo of the workflow is available here:

Google Drive Video Link:
[https://drive.google.com/file/d/YOUR_VIDEO_ID/view](https://drive.google.com/file/d/YOUR_VIDEO_ID/view)

Replace `YOUR_VIDEO_ID` with your actual Google Drive video link.

---

## Files in This Repository

* `rag basic.json`
  n8n workflow export for the RAG chatbot

* `Capture.PNG`
  Screenshot of the complete workflow

---

## How to Use

1. Download or clone this repository
2. Import `rag basic.json` into n8n
3. Configure required credentials (LLM, embeddings, vector store)
4. Add documents for ingestion
5. Execute the workflow and query the chatbot

---

## Purpose of This Project

This project was created to demonstrate:

* Practical implementation of RAG
* AI automation using n8n
* Vector databases and embeddings
* Real-world AI workflow design

---

## Author

Satvik Sharma
AI Automation and n8n Workflow Projects

---


