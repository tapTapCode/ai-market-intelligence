# Learning: RAG + FastAPI Experiment

**This is a learning project** - I built this to understand how RAG (Retrieval-Augmented Generation) works with vector databases. It's not production-ready, just my notes and code from experimenting with Pinecone + OpenAI + FastAPI.

**What I was learning**: How to chunk documents, store them in a vector DB, and query with LLMs to get contextual answers. Also wanted to try FastAPI after using Express for years.

## What I Built

- **Document ingestion**: Upload docs, chunk them, store embeddings in Pinecone
- **Semantic search**: Query the vector DB to find relevant chunks
- **LLM analysis**: Feed retrieved context to GPT-4 for SWOT/trend analysis
- **FastAPI backend**: Learning the async patterns and dependency injection
- **React frontend**: Basic dashboard to upload docs and see results

## Stack

- **Backend**: FastAPI + Python
- **Vector DB**: Pinecone
- **LLM**: OpenAI GPT-4
- **Document store**: MongoDB (probably overkill, could've just used JSON files)
- **Frontend**: Next.js + Recharts

## Quick Start

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Add your API keys
uvicorn app.main:app --reload
```

Frontend:
```bash
cd frontend
npm install
npm run dev
```

## What I Learned

### RAG Pipeline
1. Chunk documents (I used 1000 chars with 200 overlap)
2. Generate embeddings with OpenAI's `text-embedding-3-small`
3. Store in Pinecone with metadata
4. Query: embed question → vector search → retrieve top 5 chunks → feed to GPT-4

### FastAPI vs Express
- FastAPI's dependency injection is nice
- Async/await feels more natural in Python than Node
- Auto-generated Swagger docs are a win
- Miss Express's middleware ecosystem

### What I'd Do Differently
- Skip MongoDB - just store docs in JSON, the vector DB is the source of truth
- Use a simpler chunking strategy (recursive character splitter was overkill)
- Add better error handling for OpenAI rate limits
- Frontend is bare-bones, should've spent more time on the UI

## API Endpoints

- `POST /api/documents/ingest` - Upload and chunk a document
- `POST /api/search/semantic` - Query the vector DB
- `POST /api/analyze/swot` - Run SWOT with retrieved context

## Environment Variables

```env
OPENAI_API_KEY=your_openai_key
PINECONE_API_KEY=your_pinecone_key
PINECONE_ENVIRONMENT=your_env
MONGODB_URL=mongodb://localhost:27017
```

## License

MIT - This was for learning, use at your own risk.
