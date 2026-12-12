# PDF Chatbot with RAG (LangChain + Chroma + Llama 3.3)

Upload a PDF and ask questions about it. The app splits the document into chunks, turns them into embeddings, stores them in a Chroma vector database, and for each question retrieves the most relevant chunks and has Llama 3.3 70B (on IBM watsonx) answer from them. Answers come from your document instead of the model's memory.

![Screenshot](https://github.com/frozzel/Data-Summarization-Using-RAG-and-LangChain/blob/344fdb53b3d6ff5a54ec8074b2e6cb9d14ee6fbd/Screenshot%202025-10-08%20at%209.08.45%E2%80%AFAM.png)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Chroma](https://img.shields.io/badge/Chroma_vector_DB-FF6446?style=flat-square) ![Llama](https://img.shields.io/badge/Llama_3.3_70B-0467DF?style=flat-square&logo=meta&logoColor=white) ![IBM](https://img.shields.io/badge/IBM_watsonx-054ADA?style=flat-square&logo=ibm&logoColor=white) ![Docker](https://img.shields.io/badge/Dockerfile-2496ED?style=flat-square&logo=docker&logoColor=white)

## How it works

```mermaid
flowchart TB
    subgraph Ingest["1 · Upload (once per PDF)"]
        PDF["PDF"] --> LOAD["PyPDFLoader"] --> SPLIT["RecursiveCharacterTextSplitter<br/>chunks"] --> EMB["Instructor embeddings<br/>(Hugging Face)"] --> VDB[("Chroma<br/>vector store")]
    end
    subgraph Ask["2 · Each question"]
        Q["User question"] --> RET["Retriever<br/>top matching chunks"]
        VDB --> RET
        RET --> LLM["Llama 3.3 70B<br/>on IBM watsonx"]
        Q --> LLM
        LLM --> A["Answer based on the PDF"]
    end
```

## Key pieces

- **`worker.py`**: the RAG pipeline. It loads the PDF, splits it into chunks, embeds them with `HuggingFaceInstructEmbeddings`, builds a Chroma store, and answers with a LangChain `RetrievalQA` chain backed by `WatsonxLLM`. Chunks are 1,024 characters with a 64-character overlap, and retrieval uses MMR (maximal marginal relevance, k = 6) so the chunks sent to the model are relevant without repeating each other.
- **`worker_huggingFace.py`**: the same pipeline using an open model from Hugging Face instead of watsonx.
- **`server.py`**: Flask API with `/process-document` (upload a PDF) and `/process-message` (ask a question), plus the chat UI in `templates/` and `static/`.
- **`Dockerfile`**: run the whole app in a container.

## Run it locally

```bash
git clone https://github.com/frozzel/Data-Summarization-Using-RAG-and-LangChain.git
cd Data-Summarization-Using-RAG-and-LangChain
pip install -r requirements.txt
python server.py        # open http://localhost:8000
```

You'll need IBM watsonx credentials for the Llama model, or switch to `worker_huggingFace.py`.

## What I'd add next

Show the source page next to each answer, re-rank retrieved chunks before sending them to the model, and add a small test set of questions to measure answer quality.

---
Built by [Dennis Hickox](https://linkedin.com/in/dennis-hickox-1b0a10227) as part of the IBM AI Developer program · Apache 2.0 License
