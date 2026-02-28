# Technical Architecture

## Architecture Pattern
Xenone uses a Retrieval-Augmented Generation (RAG) architecture to ensure all AI responses are grounded in real team knowledge.

## Core Components
- Capture Layer: Slack & Discord bots
- Knowledge Store: ChromaDB (vector database)
- Retrieval: Semantic similarity search
- Inference: Local LLM via Ollama
- Interface: Chat commands + Streamlit dashboard

## Data Flow
1. Emoji reaction triggers capture
2. Message embedded and stored
3. Query retrieves relevant context
4. AI generates grounded response
5. Exit brief aggregates captured knowledge