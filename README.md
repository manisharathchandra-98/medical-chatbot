# Medical Chatbot (RAG) — Flask + LangChain + Pinecone + OpenAI

A Retrieval-Augmented Generation (RAG) medical chatbot:
- PDFs are embedded and stored in Pinecone (vector database).
- At question time, the app retrieves relevant chunks and sends them to an OpenAI chat model.
- A Flask UI calls the backend and shows the final answer.

> Disclaimer: This project is for educational purposes only and is not medical advice.

---

## End-to-end workflow

### 1) Document ingestion + indexing (trials.ipynb)
Use `trials.ipynb` to build the knowledge base:
1. Load PDFs from `data/`
2. Split text into chunks
3. Generate embeddings using a Hugging Face embedding model
4. Create/connect a Pinecone index (index name must match the app)
5. Upsert chunk vectors into Pinecone

If you skip indexing, retrieval will return nothing useful.

---

### 2) Question answering (app.py)
When a user sends a message:
1. Flask receives the message on `/get`
2. The app retrieves top matches from Pinecone (k=3)
3. Retrieved chunks are passed into a LangChain RAG pipeline
4. OpenAI (gpt-4o) generates a grounded response
5. Flask returns the answer back to the UI

Flow:
```text
User (Browser UI)
   |
   |  POST /get (msg=...)
   v
Flask (app.py)
   |
   |  Retriever (Pinecone, k=3)
   v
Pinecone Index (medical-chatbot)
   |
   |  Top matching chunks
   v
LangChain Retrieval Chain
   |
   |  Context + user question
   v
OpenAI Chat Model (gpt-4o)
   |
   v
Answer -> Flask -> UI
```

# What app.py does

- Loads environment variables from .env
- Connects to Pinecone index: medical-chatbot
- Uses similarity retrieval with k=3
- Uses OpenAI model: gpt-4o
- Runs Flask on http://localhost:8080

# Technical stack

- Python
- Flask (backend + routes + template rendering)
- LangChain (RAG pipeline)
- OpenAI via langchain_openai (ChatOpenAI, model: gpt-4o)
- Pinecone via langchain_pinecone (vector store + retrieval)
- Hugging Face embeddings (via src.helper)
- python-dotenv (load .env) + .env file for secrets
- Custom modules: src.helper, src.prompt

Setup
1) Create .env
OPENAI_API_KEY=your_openai_key
PINECONE_API_KEY=your_pinecone_key

2) Install dependencies
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

3) Index your PDFs (required)
Run trials.ipynb after placing PDFs in data/.

Run the app
python app.py

Open:
http://localhost:8080/

Routes:
GET / renders chat.html
POST /get expects form field msg and returns the answer
