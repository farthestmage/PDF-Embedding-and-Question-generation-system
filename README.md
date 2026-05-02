# PDF Embedding and Question generation system 

A fully local, privacy-first Retrieval-Augmented Generation (RAG) pipeline that allows users to upload PDF documents and ask questions about their content. This project processes documents locally using state-of-the-art vector embeddings and answers queries using a local Large Language Model (LLM), ensuring no sensitive data ever leaves your machine.

## Tech Stack
- **Backend**: Python, Flask, Flask-WTF
- **RAG Orchestration**: LangChain
- **Vector Database**: ChromaDB
- **LLM Engine**: Ollama (Running `mistral` for generation and `nomic-embed-text` for embeddings)
- **Document Processing**: PyPDFDirectoryLoader, RecursiveCharacterTextSplitter

##  Prerequisites
Before you begin, ensure you have the following installed:
1. **Python 3.8+**
2. **Ollama**: Download and install from [ollama.com](https://ollama.com/)
3. Once Ollama is installed, pull the required models by running these commands in your terminal:
   ```bash
   ollama pull mistral
   ollama pull nomic-embed-text
   ```

##  Installation

1. **Clone the repository** (or download the source code):
   ```bash
   git clone <your-repo-url>
   cd <repository-directory>
   ```

2. **Set up a virtual environment (recommended)**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install the required dependencies**:
   ```bash
   pip install flask flask-wtf werkzeug langchain langchain-community langchain-chroma pypdf
   ```

##  Usage

1. **Start the Flask Application**:
   ```bash
   flask --app main run
   ```
   *(Or alternatively: `python main.py` if configured)*

2. **Access the Web Interface**:
   Open your browser and navigate to `http://localhost:5000/home`

3. **Workflow**:
   - **Upload**: Upload a PDF file through the web interface. The file will be saved to the `./data` directory.
   - **Process**: Hit the endpoint/button to process the data. The backend will parse the PDFs, chunk the text, generate embeddings, and store them in the Chroma vector database (`./chroma`).
   - **Query**: Ask questions related to your PDFs. The system will retrieve the top 5 most relevant chunks from ChromaDB and instruct Mistral to construct a precise answer.

##  System Architecture

### 1. Document Ingestion (`populate_database.py`)
- **Load**: Reads PDFs from the `/data` folder.
- **Split**: Divides large documents into manageable chunks (800 characters with 80 character overlap).
- **Embed**: Converts text chunks into vector representations using `nomic-embed-text`.
- **Store**: Saves the vectors and metadata into a persistent ChromaDB instance.

### 2. Retrieval & Generation (`query_data.py`)
- **Query Processing**: Takes user input and generates an embedding vector.
- **Similarity Search**: Queries ChromaDB for the 5 nearest neighbor chunks (Cosine Similarity).
- **Prompt Construction**: Injects the retrieved chunks into a strict system prompt.
- **Inference**: Sends the prompt to the local `mistral` model to generate the final human-readable response.

##  Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.
