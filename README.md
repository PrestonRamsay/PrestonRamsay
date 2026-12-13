### Hi, I'm Preston 👋

![](https://raw.githubusercontent.com/PrestonRamsay/PrestonRamsay/master/images/Banner.png)

I'm a quality engineer moving into AI engineering. I spent 6 years at PNC writing test automation (500+ Java tests, regression cycles cut from 3–5 days to 1). Now I build LLM and ML systems in Python, and I test them the same way: golden sets, metrics, and CI.

Open to **AI Engineer**, **SDET** and **AI evaluation** roles, in Cincinnati or remote.

#### ⭐️ &nbsp; Projects

**[SRD Rules Assistant](https://github.com/PrestonRamsay/dnd-rules-assistant)**: RAG over a 403-page rules PDF
- Hybrid search (sentence-transformer embeddings + a hand-written BM25, merged with reciprocal rank fusion); Claude answers only from the retrieved passages, cites pages, and says when something isn't covered.
- A 30-question golden set runs in CI with 91 offline tests. Retrieval hit@5 went from 0.87 to 0.97 and MRR from 0.72 to 0.87.

**[Pulse](https://github.com/PrestonRamsay/pulse)**: predicting MBTA bus delays
- Pipeline loading 7.5M bus stop events into PostgreSQL, with a daily pull from the MBTA API.
- 38 tracked MLflow runs (logistic regression, gradient-boosted trees, PyTorch); the final model reached 0.75 AUC on held-out weeks vs. 0.68 for a schedule-only baseline.

**[Pulse API](https://github.com/PrestonRamsay/pulse-api)**: serving that model
- FastAPI + Docker, request validation and API-key auth, 39 pytest tests, 12.5 ms p95 latency.

#### 🛠 &nbsp; Tools

Python · Claude API · RAG · LLM evaluation · scikit-learn · PyTorch · MLflow · FastAPI · Docker · pytest · Java · Selenium · Cucumber · Karate · SQL

#### 📫 &nbsp; How to reach me

![](https://raw.githubusercontent.com/PrestonRamsay/PrestonRamsay/master/images/email.png) preston.ramsay@outlook.com
[![LinkedIn](https://raw.githubusercontent.com/PrestonRamsay/PrestonRamsay/master/images/linkedin.png)](https://www.linkedin.com/in/prestonramsay/) www.linkedin.com/in/prestonramsay/
