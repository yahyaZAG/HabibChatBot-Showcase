#  Habib - Enterprise AI Banking Concierge

<div align="center">
  <img src="assets/chat-avatar-tooltip.png" alt="Habib Avatar" width="150"/>
  <p><em>An intelligent, secure, and highly interactive virtual banking assistant built for BMCE Bank of Africa.</em></p>
</div>

---

## 📖 Overview

**Habib** is a full-stack, AI-powered banking assistant engineered to provide instant, accurate, and secure answers to customer inquiries. Built with enterprise-grade safety in mind, it utilizes an advanced **Retrieval-Augmented Generation (RAG)** pipeline to ensure all responses are strictly grounded in official bank policies. 

This project demonstrates end-to-end full-stack development, integrating a highly animated **Angular** frontend with a robust **Python FastAPI** backend, orchestrated by **LangChain** and powered by local, open-weights Large Language Models (**Ollama**).

## ✨ Technical Highlights (For Technical Reviewers)

As a candidate demonstrating full-stack and AI engineering capabilities, this project highlights several advanced implementations:

* **Custom Hybrid Search Algorithm:** To overcome the limitations of pure semantic search, I implemented a hybrid retrieval system. It combines vector similarity search (ChromaDB) with regex-based keyword extraction to ensure extremely high accuracy on banking acronyms and specific terminology.
* **LLM Compute Optimization:** Implemented a fuzzy-matching (`thefuzz`) interception layer for common small-talk (e.g., greetings, thanks). This bypasses the LLM entirely for trivial queries, saving compute resources and reducing response latency to near-zero.
* **Bulletproof Guardrails:** The system is constrained by strict meta-prompts. If a user attempts a prompt injection or asks out-of-domain questions (e.g., general knowledge), the backend forces a deterministic fallback response, ensuring brand safety.
* **Real-Time HTTP Streaming:** The backend streams the LLM generation character-by-character via HTTP chunking, processed asynchronously in Angular, providing a smooth, ChatGPT-style user experience.
* **Micro-Interactions & UI/UX:** The frontend features complex SVG manipulation and CSS keyframe animations. The avatar actively tracks the user's mouse cursor, blinks, "breathes," and checks its watch if the user is idle, creating a highly engaging, human-like interface.

---

##  System Architecture

```mermaid
graph TD
    Client[Angular Frontend] -->|HTTP POST Request| API[FastAPI Server]
    Client <-->|SSE Streaming| API
    
    subgraph Backend Pipeline
        API --> Interceptor{Fuzzy Matching Interceptor}
        Interceptor -->|Small Talk Detected| ReturnFast[Instant Pre-computed Response]
        Interceptor -->|Banking Query| RAG[LangChain RAG Pipeline]
        
        RAG --> Embed[HuggingFace Embeddings]
        Embed --> VectorDB[(ChromaDB Vector Store)]
        VectorDB -->|Top K Context| ContextBuilder[Context & History Builder]
        
        ContextBuilder --> Prompt[Strict System Meta-Prompt]
        Prompt --> LLM((Local LLM: Qwen2 via Ollama))
    end
    
    LLM -->|Streamed Output| API
```

---

##  Application Gallery

### Seamless Conversation Flow
![Conversation Flow](assets/chat-conversation-flow.png)

### Core Q&A and Document Retrieval
<p align="center">
  <img src="assets/chat-document-query.png" width="45%" />
  <img src="assets/chat-faq-response.png" width="45%" />
</p>

### Strict AI Guardrails (Out-of-Domain Rejection)
![Guardrail Example](assets/chat-guardrail-fallback.png)

### Real-time Processing & Proactive Engagement
<p align="center">
  <img src="assets/chat-thinking-state.png" width="45%" />
  <img src="assets/chat-quick-replies.png" width="45%" />
</p>

### Custom UI Components
![Avatar Tooltip](assets/chat-avatar-tooltip.png)

### AI Model & Vector Database Configuration
![LLM Configuration](assets/backend-llm-configuration.png)

### Seamless Website Integration
![Habib Widget Integration](assets/website-widget-integration.png)

---

## 🛠️ Technology Stack

### Frontend Architecture
* **Framework:** Angular 17+ (Standalone Components)
* **Styling:** Tailwind CSS, Custom CSS Keyframes, SVG Animations
* **Key Features:** Proactive tooltips, DOM manipulation for cursor tracking, asynchronous HTTP stream decoding.

### Backend & AI Architecture
* **API Framework:** FastAPI, Pydantic, Uvicorn
* **AI Orchestration:** LangChain
* **Large Language Model:** Qwen2 served locally via Ollama
* **Embeddings Model:** `paraphrase-multilingual-MiniLM-L12-v2` (HuggingFace)
* **Vector Database:** ChromaDB
* **Data Processing:** Pandas (for parsing `.xlsx` FAQ datasets), TheFuzz (Levenshtein distance matching)

---

##  Installation & Local Development

### Prerequisites
* Node.js (v18+) and Angular CLI
* Python 3.9+
* [Ollama](https://ollama.com/) installed and running (`ollama run qwen2`)

### 1. Setting up the Backend
```bash
# Clone the repository and enter the backend directory
cd hotline-ai

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install fastapi pydantic pandas thefuzz langchain langchain-community langchain-core chromadb sentence-transformers uvicorn openpyxl

# Start the FastAPI streaming server
python main.py
```
### 2. Setting up the Frontend
```bash
# Navigate to the frontend directory
cd ChatBotHabib

# Install Node dependencies
npm install

# Start the Angular development server
ng serve
```

---

##  Future Enhancements
* **Conversation Memory Persistence:** Implement Redis or PostgreSQL to store conversation history securely across sessions.
* **Agentic Capabilities (Function Calling):** Allow Habib to trigger real banking APIs (e.g., `check_balance()`, `initiate_transfer()`) rather than just retrieving FAQ data.
* **Voice Integration:** Add Whisper (Speech-to-Text) and a TTS engine to allow users to speak directly to Habib.

---
*This project was developed as a showcase of modern Full-Stack and AI Engineering capabilities.*
