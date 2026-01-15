# AI RAG Chatbot using IBM watsonx.ai & LangChain

## Overview
This project implements a Retrieval-Augmented Generation (RAG) chatbot
that allows users to upload PDF documents and ask questions about their content.

The system uses:
- IBM watsonx.ai (Granite model)
- LangChain
- Chroma vector store (in-memory)
- Gradio for UI

## Features
- Upload PDF files
- Chunking with overlap
- Embedding using IBM Slate
- Retrieval-based QA
- Simple web interface

## Tech Stack
- Python
- LangChain
- IBM watsonx.ai
- ChromaDB
- Gradio

## Project Type
AI Capstone Project (IBM AI Engineering / Generative AI Certificate)

## How to Run
```bash
pip install -r requirements.txt
python chatbot.py
