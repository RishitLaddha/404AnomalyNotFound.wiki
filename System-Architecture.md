## Architecture Diagram

> <img width="1119" height="530" alt="Screenshot 2026-04-22 at 03 17 15" src="https://github.com/user-attachments/assets/44fe5a0a-f98a-4030-b34c-35bb15e98347" />

---

## Architecture Overview

The WAF operates as a **reverse proxy** sitting between the client and the vulnerable backend. Every HTTP request passes through the WAF first — it tokenizes, scores, and decides allow or block before the request ever reaches the application.

There are five layers:

**Client Layer** — browsers and attacker tools (sqlmap, nikto, dirb, gobuster) send requests to port 8000.

**WAF Layer (port 8000)** — `waf_proxy.py` receives the request, runs it through the character-level tokenizer, feeds the token sequence into the Transformer autoencoder, computes reconstruction error, and compares against the calibrated threshold stored in `thresholds.json`. Anomalous requests are blocked with 403; normal requests are forwarded.

**Backend Layer (port 8080)** — `target_app.py` (the Simulation Sandbox) is the intentionally vulnerable target. It only receives requests that the WAF has allowed through.

**Logging & Intel Layer** — every WAF decision is written to `waf.log` with a MITRE ATT&CK technique tag (T1190 for SQLi, T1059 for XSS, T1083 for path traversal, T1078 for auth bypass).

**Frontend Layer (Vercel)** — the React + Vite dashboard polls the WAF's API for live logs, displays attack statistics and charts, and hosts the Gemini-powered AI security assistant. The AI assistant connects to the backend via an ngrok tunnel on port 5001.

**Training (Kaggle)** — the Transformer autoencoder was trained offline on a T4 GPU on Kaggle. The trained weights (`best.pt`) and calibrated thresholds (`thresholds.json`) are committed to the repo and loaded by the WAF proxy at startup.

---

## Modules / Components Description

### `waf_proxy.py`
The core of the system. A FastAPI application that acts as a reverse proxy. On each incoming request it calls the tokenizer, runs the model, computes reconstruction error, compares to threshold, and either returns 403 (block) or proxies the request to the backend and returns its response.

### HTTP Tokenizer
Custom character-level tokenizer with a vocabulary of 87 tokens. Converts raw HTTP request strings (method + path + headers + body) into fixed-length integer sequences. Handles `[PAD]` and `[UNK]` tokens. Vocabulary stored in `data/tokenized/vocab.json`.

### Transformer Autoencoder (`best.pt`)
An encoder-decoder Transformer trained exclusively on 77,000 benign HTTP requests. The encoder compresses the token sequence into a latent representation; the decoder attempts to reconstruct it. Low reconstruction error = normal traffic. High error = anomaly.

### Threshold Engine (`thresholds.json`)
Stores the calibrated anomaly threshold — computed as mean + k·σ of reconstruction errors over a held-out benign validation set. The WAF loads this at startup and compares each request's score against it.

### `Simulation-Sandbox/target_app.py`
A deliberately vulnerable Flask application running on port 8080. Used as the attack target during testing. Never exposed directly — all traffic routes through the WAF on port 8000.

### React Dashboard (`frontend/`)
Built with React + Vite, deployed on Vercel. Shows live WAF decisions, blocked request logs with MITRE tags, request volume over time, and block/allow ratios. Includes the AI assistant UI.

### AI Security Assistant
Powered by Gemini API. Accessible via the dashboard. Connected to the local WAF backend through an ngrok tunnel. Can run attack tools (sqlmap, nikto, nmap, dirb, gobuster) via natural language commands and analyze WAF logs in response.