# RAG Demo with LangChain and Google Generative AI

This project demonstrates a simple Retrieval-Augmented Generation (RAG) workflow using LangChain. It fetches a blog post, splits it into chunks, indexes it in an in-memory vector store with Google Generative AI embeddings, and answers questions with a LangChain Agent.

## Features
- Fetches content via `WebBaseLoader` from a given URL
- Splits content using `RecursiveCharacterTextSplitter`
- Indexes with `InMemoryVectorStore` using `GoogleGenerativeAIEmbeddings`
- Uses a tool to retrieve context for the agent
- Demonstrates dynamic prompt middleware

## Project Structure
- `rag.py`: Main script implementing the pipeline and demo queries
- `.env`: Environment variables (not committed)
- `venv/`: Local virtual environment (ignored)

## Prerequisites
- Python 3.10+
- A Google Generative AI API key

## Setup
1. Create and activate a virtual environment (optional but recommended):
   - Windows (PowerShell):
     ```powershell
     python -m venv venv
     ./venv/Scripts/Activate.ps1
     ```
2. Install dependencies:
   ```bash
   pip install -U langchain langchain-community langchain-google-genai langchain-text-splitters python-dotenv beautifulsoup4
   ```
3. Create a `.env` file in the project root with your credentials:
   ```env
   GOOGLE_API_KEY=your_google_api_key_here
   ```

## Run
```bash
python rag.py
```

You should see logs about total characters, number of splits, added document IDs, and streamed agent responses.

## Notes
- The script currently loads: https://lilianweng.github.io/posts/2023-06-23-agent/
- Update the URL or model names in `rag.py` as desired.

## License
MIT
