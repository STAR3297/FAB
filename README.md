# Real-Time Social Media Feedback Analysis Engine (FAB)

A full-stack **Python (Flask) + React + Groq LLM** application that aggregates real-time customer and product feedback from **Reddit** and **YouTube**, performs hybrid **VADER + Groq LLM sentiment classification**, extracts key topics/trends, and generates executive AI summaries with interactive Chart.js visualizations.

## Key Features
- **Multi-Platform Live Ingestion:** Collects real-time discussions and comments from Reddit (`PRAW` / public endpoints) and YouTube Data API v3 (`data_collector.py`).
- **Hybrid NLP & Groq LLM Analysis:** Combines fast VADER lexical scoring with **Groq API (`llama-3.3-70b-versatile`)** batch sentiment classification (`nlp_processor.py`) and executive insight summarization (`ai_summary.py`).
- **Interactive Analytics Dashboard:** React 19 + Chart.js frontend visualizing sentiment distribution, platform breakdowns, trending keywords, and AI-generated takeaways.
- **Resilient Fallback Mode:** Includes `/health` API diagnostics and automatic fallback/mock mode when external API credentials are omitted.

## System Architecture
```text
[React 19 + Chart.js Dashboard]
       │  (GET /analyze?query=<topic>)
       ▼
[Flask REST API (backend/app.py)]
       ├──► DataCollector (Reddit + YouTube Live Ingestion)
       ├──► NLPProcessor (VADER + Groq LLM Batch Sentiment & Keyword Extraction)
       └──► AISummary (Groq LLM Executive Synthesis)