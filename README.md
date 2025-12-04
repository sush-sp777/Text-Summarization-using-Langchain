# Text Summarization using LangChain 

Summarize small and large documents/PDFs using LangChain and ChatGroq LLM with Stuff, Map-Reduce, and Refine summarization.

---

## Features
- Stuff, Map-Reduce, and Refine summarization
- Load & chunk PDFs (PyPDFLoader, RecursiveCharacterTextSplitter)
- Modern LCEL syntax (| operator)
- Supports small and large documents

---

## 📦 Installation

```bash
pip install langchain-core langchain-community langchain-text-splitters langchain-groq pypdf
```
---
🧠 Summarization Methods

- Stuff: Summarize entire text (small docs)
- Map-Reduce: Chunk → Summarize each → Combine
- Refine: Initial summary → Refine incrementally

