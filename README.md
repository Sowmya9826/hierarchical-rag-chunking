Hierarchical RAG Chunking

This project implements a hierarchical chunking pipeline for Retrieval-Augmented Generation (RAG), combining custom and semantic chunking techniques.

Approach
Parent Chunking (Custom Chunking):
  The document is first split into sections using heading-based pattern matching (e.g., "1 Introduction", "2 Background"). This preserves the natural structure of the document.

Child Chunking (Semantic Chunking):
  Each parent section is further divided into smaller chunks using semantic chunking with embeddings. This ensures chunks are split based on meaning rather than fixed size.

What it does
- Uploads and parses a PDF using PyMuPDF
- Extracts and cleans text from all pages
- Creates **parent chunks using custom heading-based chunking**
- Applies **semantic chunking to generate child chunks**
- Stores the hierarchical structure (parent → children) in JSON format

Tech Stack
Python, PyMuPDF, LangChain, HuggingFace Embeddings, Sentence Transformers

Key Insight
Combining custom (structure-aware) chunking with semantic chunking provides the best balance between preserving document structure and improving retrieval quality in RAG systems.
