# Bajeti Watch — Kenya County Budget Intelligence

🏛️ **Turning 400-page county budget PDFs into plain-language answers for ward residents.**

Built for the Google Cloud Hackathon 2025.

## Architecture

```
User (Streamlit UI)
       │
       ▼
 Orchestrator Agent (ADK · Gemini 2.0 Flash)
 ┌─────┬──────────┬──────────┬──────────┐
 ▼     ▼          ▼          ▼          ▼
Budget  Budget    Gazette    SMS
Ingest  Q&A       Monitor    Digest
 │       │          │          │
 ▼       ▼          ▼          ▼
DocAI  Vertex     Firecrawl  Africa's
GCS    AI Search  KenyaLaw   Talking
       BigQuery   BigQuery
```

## Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/your-repo/bajeti-watch.git
   cd bajeti-watch
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment**
   Copy `.env.example` to `.env` and fill in all values.

4. **Provision GCP Resources**
   ```bash
   python scripts/setup_gcp.py
   ```

5. **Injest Data**
   Drop county budget PDFs into the `assets/` folder and use the UI or CLI to index them.

6. **Run the UI**
   ```bash
   streamlit run ui/app.py
   ```

## Google Cloud Services Used

- **Agent Development Kit (ADK)**: Multi-agent orchestration.
- **Vertex AI Search**: RAG pipeline for budget documents.
- **Document AI**: PDF parsing and table extraction.
- **BigQuery**: Structured budget metrics storage.
- **Cloud Storage**: PDF document hosting.
- **Gemini 2.0 Flash**: Core LLM for agents.
