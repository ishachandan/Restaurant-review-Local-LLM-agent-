# Pizza Restaurant Review Chatbot

A local AI-powered chatbot that helps you explore pizza restaurant reviews using RAG (Retrieval-Augmented Generation) with LangChain and Ollama.

## Overview

This project uses LangChain with Ollama to create an intelligent chatbot that can answer questions about pizza restaurants based on customer reviews. It leverages vector embeddings and semantic search to find relevant reviews and generate contextual responses.

## Features

- **Semantic Search**: Uses ChromaDB vector store to find relevant reviews based on your questions
- **Local LLM**: Runs entirely locally using Ollama (llama3.2 model)
- **RAG Architecture**: Combines retrieval and generation for accurate, context-aware responses
- **Interactive CLI**: Simple command-line interface for asking questions

## Prerequisites

- Python 3.8+
- [Ollama](https://ollama.ai/) installed and running
- Required Ollama models:
  - `llama3.2` (for text generation)
  - `mxbai-embed-large` (for embeddings)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd <repository-name>
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Install required Ollama models:
```bash
ollama pull llama3.2
ollama pull mxbai-embed-large
```

## Usage

Run the chatbot:
```bash
python main.py
```

Ask questions about pizza restaurants:
- "Which restaurant has the best crust?"
- "Are there any authentic Italian places?"
- "What do people say about delivery times?"
- "Show me highly rated restaurants"

Type `q` to quit.

## Project Structure

```
.
├── main.py              # Main chatbot application
├── vector.py            # Vector store setup and retriever
├── reviews.csv          # Restaurant reviews dataset
├── requirements.txt     # Python dependencies
└── README.md           # This file
```

## How It Works

1. **Data Loading**: Reviews are loaded from `reviews.csv` containing title, date, rating, and review text
2. **Embedding**: Reviews are converted to vector embeddings using Ollama's mxbai-embed-large model
3. **Vector Storage**: Embeddings are stored in ChromaDB for efficient similarity search
4. **Retrieval**: When you ask a question, the system finds the 7 most relevant reviews
5. **Generation**: The LLM (llama3.2) generates a response based on the retrieved reviews

## Data Format

The `reviews.csv` file should have the following columns:
- `Title`: Review title
- `Date`: Review date
- `Rating`: Numeric rating (1-5)
- `Review`: Full review text

## Dependencies

- `langchain`: LangChain framework
- `langchain-ollama`: Ollama integration for LangChain
- `langchain-chroma`: ChromaDB integration for vector storage
- `pandas`: Data manipulation

## Notes

- The vector database is created on first run and persisted in `chrome_langchain_db/`
- Subsequent runs will reuse the existing vector database
- All processing happens locally - no data is sent to external APIs

## License

MIT License
