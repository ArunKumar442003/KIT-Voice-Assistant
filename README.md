# KIT Voice Assistant
Starter integration, not a completed college API integration. Python 3.10+.
Copy .env.example to .env, set credentials, install requirements, run `python -m streamlit run app.py`.
Place provided PDFs in knowledge/; admission brochure filename must begin with admission.
Adapt PATHS, login response fields, request payloads and response handling to the actual college API documentation. Server must enforce authenticated identity, permissions and college rules. Never publish credentials or private documents. Streamlit Cloud: configure environment secrets and deploy app.py. SQLite history is local and not durable across cloud restarts; public history is session-only. Voice uses recorded turns, not full-duplex streaming. gTTS sends reply text to an external service. No live integration tests have been performed.
