# AeroSparksM1  Cloud Movie Recommender

**Team:** Zaynah Mohammad & Nathaniel-Ashton McHenry Moreau  
**One-liner:** Kafka → store → train/eval → Dockerized HTTP API → `/metrics` for Grafana.

---

## 1) Overview
This project ingests **real-time user events** from a managed Kafka topic, updates a lightweight recommender, and serves **Top-N movie recommendations** via a FastAPI service deployed to a serverless runtime.

---

## 2) Architecture (high level)


- **Kafka:** Confluent Cloud (free tier)  
- **Runtime:** Cloud Run or Render (free tier)  
- **Registry:** GHCR (GitHub Container Registry)  
- **Storage:** Cloudflare R2 (or S3/GCS)  
- **Monitoring:** Prometheus metrics + Grafana Cloud dashboard

---

## 3) API Contract
- `GET /healthz` → `200 OK` (service up)  
- `GET /recommendations?user_id=<id>&n=<int>` →  
  ```json
  {
    "user_id": "123",
    "items": [
      {"movie_id": 50, "title": "The Usual Suspects", "score": 0.92},
      {"movie_id": 2571, "title": "The Matrix", "score": 0.90}
    ],
    "model_version": "v0.1.0"
  }
# #4 create & activate venv
  
python -m venv .venv && source .venv/bin/activate

# install deps
pip install -r requirements.txt

## running the tests
pytest -q

# running teh API (auto-reload)
uvicorn src.api:app --reload --port 8000

# The project Structure
/docs                  
/src
  ├─ api.py            
  ├─ model.py          
  ├─ data_io.py        
  └─ kafka_consumer.py # event ingestion (consumer)
/tests                 
/configs              
Dockerfile
requirements.txt
.github/workflows/ci.yml
.gitignore
