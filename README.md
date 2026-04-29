# SciRAG v2.0 — Scientific Retrieval-Augmented Generation

> Ask any scientific question — get grounded, cited answers from real research, backed by an autonomous AI Agent Council.

**SciRAG** is a modular scientific research engine that combines dense vector retrieval, agentic LLM workflows, and stealth data ingestion to deliver hallucination-free, citation-backed answers to complex scientific questions.

## Architecture

```mermaid
graph TD
    A[User Query] --> B[Planner<br/>LLM Entity Extraction]
    B --> C[Retriever<br/>OpenAlex API + ChromaDB]
    C --> D[Reranker<br/>Cross-Encoder]
    D --> E[Analyst<br/>LLM Claim Generation]
    E --> F[Editor<br/>Cited Markdown Report]
    
    classDef llm fill:#4f46e5,stroke:#312e81,stroke-width:2px,color:#fff;
    classDef db fill:#059669,stroke:#064e3b,stroke-width:2px,color:#fff;
    classDef core fill:#d97706,stroke:#92400e,stroke-width:2px,color:#fff;
    
    class B,E,F llm;
    class C db;
    class D core;
```

### Agent Council Architecture

```mermaid
graph TD
    Report[Cited Markdown Report] --> Debate
    
    subgraph Debate [Multi-Agent Debate]
        Advocate[Advocate Agent<br/>Defends research validity] <--> Sceptic[Sceptic Agent<br/>Challenges evidence & methods]
        Advocate --> Judge[Judge Agent]
        Sceptic --> Judge
        Judge --> Verdict[Final Verdict & Confidence Score]
    end
    
    classDef agent fill:#7c3aed,stroke:#4c1d95,stroke-width:2px,color:#fff;
    classDef final fill:#16a34a,stroke:#14532d,stroke-width:2px,color:#fff;
    
    class Advocate,Sceptic,Judge agent;
    class Verdict final;
```

## Stack

| Layer | Technology |
|---|---|
| **LLM Inference** | Groq (`llama-3.3-70b-versatile`) |
| **Embeddings** | `text-embedding-004` / Local HuggingFace Models |
| **Vector Store** | ChromaDB (persistent, MMR retrieval) |
| **Orchestration** | LangChain (LCEL) & CrewAI (Debate Agents) |
| **Data Source** | OpenAlex API + stealth full-text scraping |
| **Frontend** | Streamlit |

## Quick Start

```bash
# 1. Clone and install
git clone https://github.com/joshi-mitali/SciRag.git
cd SciRag
pip install -r requirements.txt
pip install -e ".[dev]"

# 2. Configure
cp .env.example .env
# Edit .env — set GROQ_API_KEY and other required keys

# 3. Start the UI
python app.py
```

## Project Structure

```text
SciRag/
├── app.py                     # Root execution wrapper
├── app/
│   ├── config.py              # Pydantic-settings configuration
│   ├── llm_factory.py         # Provider-agnostic LLM factory
│   ├── schemas.py             # Core data models
│   ├── agent_council/         # CrewAI debate agents (Advocate, Sceptic, Judge)
│   ├── chains/                # LCEL LangChain workflows (Planner, Reranker, etc.)
│   ├── frontend/              # Streamlit UI & reusable components
│   ├── ingestion/             # Web scraping, OpenAlex API, and document chunking
│   └── retrieval/             # Embeddings, Vector store setup, and MMR logic
├── model-finetune/
│   └── SciRAG_Gemma3_1B_UltraOptimized.ipynb # QLoRA fine-tuning notebook
├── pyproject.toml             # Project metadata
├── requirements.txt           # Dependency lockfile
├── .env.example               # Environment variables template
└── README.md                  # Project documentation
```

