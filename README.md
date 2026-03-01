# rag_chatbot
# RAG × Groq Chatbot

A full-stack Retrieval Augmented Generation (RAG) chatbot built with React, FastAPI, FAISS, and Groq LLM.

## Project Structure

```
Chatbot/
├── backend/
│   ├── main.py              # FastAPI server with RAG pipeline
│   ├── requirements.txt     # Python dependencies
│   └── .env                 # API keys (never commit this)
│
└── frontend/
    ├── index.html           # HTML entry point
    ├── package.json         # Node dependencies
    ├── vite.config.js       # Vite configuration
    └── src/
        ├── App.jsx          # Main React component
        ├── main.jsx         # React entry point
        └── index.css        # Global styles
```

## How It Works

```
User → React UI → FastAPI Backend → FAISS Vector DB → Groq LLM → Answer
                        ↓
                  Upload Documents
                  → Chunk → Embed → Store in FAISS
```

1. User uploads a document (.txt, .md, .csv, .json)
2. Document is split into chunks and stored in FAISS vector database
3. User asks a question
4. Most relevant chunks are retrieved from FAISS
5. Chunks + question are sent to Groq LLM
6. LLM generates answer with source citations

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React + Vite |
| Backend | FastAPI + Python |
| Vector DB | FAISS (local) |
| Embeddings | HuggingFace MiniLM-L6-v2 (free) |
| LLM | Groq (llama-3.3-70b) |

## Local Setup

### Prerequisites
- Node.js (nodejs.org)
- Python 3.9+
- Groq API key (console.groq.com — free)

### Backend Setup

```bash
cd backend

# Install dependencies
pip install langchain langchain-community langchain-openai langchain-text-splitters langchain-core faiss-cpu sentence-transformers openai fastapi "uvicorn[standard]" python-multipart

# Add your Groq API key to .env
API_KEY=your-groq-key-here
MODEL=llama-3.3-70b-versatile

# Run backend
python main.py
# Backend runs at http://localhost:8000
```

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Run frontend
npm run dev
# Frontend runs at http://localhost:5173
```

Open http://localhost:5173 in your browser.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | / | Health check |
| GET | /status | Backend status and indexed docs |
| POST | /upload | Upload a document to index |
| POST | /chat | Send a message and get RAG response |
| DELETE | /reset | Clear all indexed documents |

## Deployment

### Backend — Render.com (Free)

1. Push code to GitHub
2. Go to render.com → New Web Service
3. Connect your GitHub repo
4. Set build command: `pip install -r requirements.txt`
5. Set start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
6. Add environment variables:
   - `API_KEY` = your Groq key
   - `MODEL` = llama-3.3-70b-versatile
7. Deploy and copy your URL

### Frontend — Netlify (Free)

1. Update `API_BASE` in `src/App.jsx` with your Render URL
2. Run `npm run build` to create the `dist/` folder
3. Go to netlify.com → Deploy manually
4. Drag and drop the `dist/` folder
5. Done!

## Environment Variables

### Backend `.env`
```
API_KEY=your-groq-key-here
MODEL=llama-3.3-70b-versatile
```

## Features

- Real-time RAG pipeline with source citations
- Document upload (txt, md, csv, json)
- Persistent FAISS vector store
- Chat history context
- LLM-only mode when no documents uploaded
- Backend health status indicator
- Responsive dark UI

## License

MIT
