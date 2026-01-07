# ⚖️ LegalizeAI - Professional Legal Assistant for Pakistan

LegalizeAI is an advanced AI-powered legal assistant designed specifically for Pakistani Law. It combines local knowledge from legal documents (Constitution, PPC) with real-time web search capabilities to provide accurate, up-to-date, and context-aware legal answers.

## 🚀 Features
- **Hybrid Intelligence**: Combines RAG (Retrieval-Augmented Generation) with Google Search (Gemini).
- **Pakistan-Specific**: Strict filtering ensures answers are relevant to Pakistani Law only.
- **Professional UI**: Clean, responsive interface built with Gradio.
- **Source Citations**: References both local PDF documents and web sources.

## 📂 Project Structure & File Descriptions

| File | Description |
|------|-------------|
| `app.py` | **Main Entry Point**. Handles the Gradio User Interface, application startup, and theme settings. |
| `config.py` | **Configuration**. Manage API keys, model names, file paths, and system constants. |
| `logic.py` | **Core Logic**. Orchestrates the hybrid response generation, combining RAG context with Web Search results. |
| `search_engine.py` | **Search Module**. integrates Gemini API for Google Search and implements the "Pakistan-only" system prompt. |
| `ingestion.py` | **Data Ingestion**. Handles loading PDF documents and splitting them into chunks for the database. |
| `vector_store.py` | **Database Layer**. Manages ChromaDB operations, embedding generation, and the retriever tool. |
| `rag_engine.py` | **RAG Chain**. Sets up the LangChain retrieval chain for processing local document queries. |

## 🛠️ How to Use

### Prerequisites
- Python 3.10+
- A Google Gemini API Key
- `Constitution.pdf` and `Pakistan Penal Code.pdf` in the root directory.

### Installation

1. **Clone the repository** (or download the files).
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
3. **Set up Environment Variables**:
   Create a `.env` file in the root directory:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   GROQ_API_KEY=your_groq_api_key_here  # (Optional, if using Groq models)
   ```

### Running the Application

Run the application using Python:
```bash
python app.py
```

The application will initialize the vector store (first time only) and launch a local web server at `http://127.0.0.1:7860`.

### Developer
**Muhammad Hashir Lodhi**
- [GitHub](https://github.com/HashirLodhi)
- [Medium](https://medium.com/@hashirlodhi145)
- [LinkedIn](https://www.linkedin.com/in/hashir-lodhi/)
