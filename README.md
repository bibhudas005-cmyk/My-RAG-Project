---

# RAG Document Q&A with Groq and Llama 3.1

This is a high-performance **Retrieval-Augmented Generation (RAG)** application that allows users to query multiple research papers simultaneously. The system uses **Groq's LPUs** for near-instant inference and **HuggingFace** for local vector embeddings.

---

## 🚀 Features
* **Rapid Inference**: Powered by the `llama-3.1-8b-instant` model via Groq.
* **Local Embeddings**: Uses `all-MiniLM-L6-v2` from HuggingFace to ensure efficient document vectorization without additional API costs.
* **Multi-Document Support**: Automatically ingests all PDF files located in the `research_papers/` directory.
* **Context-Aware Answers**: Provides responses strictly based on the provided document context with a "Document Similarity Search" breakdown.

---

## 🛠️ Project Structure
* **`app.py`**: The main Streamlit application containing the RAG pipeline and UI logic.
* **`research_papers/`**: Directory where your PDF source documents are stored.
* **`.env`**: (Hidden) Contains sensitive API credentials.
* **`.gitignore`**: Prevents `.env` and `venv/` from being uploaded to GitHub.
* **`requirements.txt`**: List of all Python dependencies required to run the project.

---

## ⚙️ Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/bibhudas005-cmyk/My-RAG-Project.git
cd My-RAG-Project
```

### 2. Configure Your Environment
Create a `.env` file in the root directory and add your Groq API key:
```text
GROQ_API_KEY=your_groq_api_key_here
```

### 3. Install Dependencies
Ensure you have your virtual environment activated, then run:
```bash
pip install -r requirements.txt
```

### 4. Run the Application
```bash
streamlit run app.py
```

---

## 📖 How to Use
1.  Place your PDF research papers into the `research_papers/` folder.
2.  Launch the Streamlit app and click the **"Document Embedding"** button to initialize the vector database.
3.  Enter your question in the text input to get an AI-generated answer based on your documents.

---

## 🧰 Requirements
* Python 3.10+
* Streamlit
* LangChain (with Community & Classic extensions)
* Groq API Key
* FAISS (for vector storage)


