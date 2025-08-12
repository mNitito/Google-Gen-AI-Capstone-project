### `README.md` for AI Legal Aid Assistant

# ⚖️ Gen AI Google Capstone Project: A Justice Chatbot

## Introduction

This is a Gen AI Capstone Project focused on creating a "Justice Chatbot". The goal is to make legal information more accessible to people who might be overwhelmed by legal jargon, such as a laborer who is wrongly evicted or a person with a disability who is mistreated in public spaces. The creators learned by making this chatbot and hope others can learn with them.

## The Problem

Many people, like a laborer who has been evicted or an individual with a disability, face legal issues but are unable to fight for their rights because legal documents are filled with complex jargon. This project aims to simplify this information.

## The Solution: A Justice Chatbot

The Justice Chatbot is a tool built with GenAI that:
* Reads real legal PDFs, specifically focusing on labor and disability rights.
* Understands user questions, for example, "Can I get compensation?".
* Retrieves the most relevant legal information using Retrieval-Augmented Generation (RAG).
* Explains legal concepts in simple, human-friendly language.
* Can help by drafting letters, creating a justice roadmap, and running a mock court for support.

## Dataset and Retrieval Process

The dataset for this project consists of legal PDFs stored in a `pdfs` folder. This folder contains two subfolders: `Disability Rights` and `Labour Rights`, each containing relevant PDF documents. These PDFs are our dataset that we feed into the model to make the RAG process effective and the chatbot relevant.

## Capstone Pipeline Overview

The project is structured into a six-phase pipeline:
* **Phase 1:** Clean and chunk the legal PDFs.
* **Phase 2:** Turn chunks into embeddings using ChromaDB.
* **Phase 3:** Use RAG to fetch relevant chunks and answer with an LLM.
* **Phase 4:** Create a chatbot interface for conversations.
* **Phase 5:** Implement a Smart Agent that generates letters and picks topics.
* **Phase 6:** Add advanced help features like a mock court, a justice roadmap, and emotional support.

## Technologies Used

* **PyMuPDF:** For extracting and cleaning text from PDFs.
* **ChromaDB:** For creating embeddings from document chunks and serving as a vector store.
* **RAG (Retrieval-Augmented Generation):** The core mechanism for retrieving and generating answers.
* **LLMs (Large Language Models):** Used to understand questions and provide simple explanations.
