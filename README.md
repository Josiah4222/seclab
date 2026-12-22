# Ledgernote
Flask notes app: signup, login, dashboard. **Deliberately vulnerable: run locally only, never expose it.**

## Run
    SECRET_KEY=$(openssl rand -hex 32) docker compose up --build
or
    pip install -r requirements.txt && flask --app wsgi run
Open http://127.0.0.1:8000 (Docker) or http://127.0.0.1:5000 (flask).

## Test and scan
    pip install pytest bandit semgrep
    python -m pytest
    bandit -r app
    semgrep scan --config p/python --config p/flask .

Score your tools first, then check ANSWERS.md.
