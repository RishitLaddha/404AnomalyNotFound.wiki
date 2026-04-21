## Project Setup Steps

### Prerequisites
- Python 3.10+
- Node.js 18+
- Docker Desktop (for Kali Linux)
- ngrok account with a reserved domain

### 1. Clone the Repository

```bash
git clone https://github.com/RishitLaddha/404AnomalyNotFound.git
cd 404AnomalyNotFound
```

### 2. Install Python Dependencies

```bash
pip install fastapi uvicorn aiohttp torch flask
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 4. Pull Kali Linux Docker Image

```bash
docker pull kalilinux/kali-rolling
docker run -it kalilinux/kali-rolling /bin/bash
# Inside Kali:
apt update && apt install -y sqlmap nmap nikto dirb gobuster
```

### 5. Run the System (3 terminals simultaneously)

```bash
# Terminal 1 — Vulnerable backend
python3 Simulation-Sandbox/target_app.py

# Terminal 2 — WAF proxy
python3 waf_proxy.py

# Terminal 3 — ngrok tunnel for AI Assistant
ngrok http --domain=tranquil-perm-swung.ngrok-free.dev 5001
```

### 6. Open the Dashboard

Visit [https://404-anomaly-not-found.vercel.app/](https://404-anomaly-not-found.vercel.app/)

> <img width="844" height="445" alt="Screenshot 2026-04-22 at 03 18 30" src="https://github.com/user-attachments/assets/284b41e1-48fe-46bf-b675-9ebb73df3aaf" />

---

## Code Structure

```
404AnomalyNotFound/
│
├── waf_proxy.py                  # Core WAF reverse proxy (FastAPI)
│
├── checkpoints/
│   ├── best.pt                   # Trained Transformer autoencoder weights
│   └── thresholds.json           # Calibrated anomaly threshold values
│
├── data/
│   └── tokenized/
│       ├── benign_sequences.jsonl  # 77K tokenized benign HTTP requests
│       └── vocab.json              # 87-token character-level vocabulary
│
├── Simulation-Sandbox/
│   └── target_app.py             # Intentionally vulnerable Flask app (:8080)
│
├── parser/                       # HTTP log parsing utilities
├── tokenizer/                    # Tokenizer pipeline scripts
│
├── waf.log                       # Live WAF decision log (auto-generated)
│
└── frontend/                     # React + Vite dashboard
    ├── src/
    │   ├── pages/                # Dashboard page components
    │   ├── components/           # Reusable UI components (Nav, Charts)
    │   └── main.jsx              # App entry point
    ├── index.html
    └── package.json
```

> 
<img width="315" height="644" alt="Screenshot 2026-04-22 at 03 39 54" src="https://github.com/user-attachments/assets/3c928a6f-c553-4f47-9ed1-e03f9d4b92af" />


---

## Key Code Snippets

### WAF Proxy — Request Scoring

```python
@app.middleware("http")
async def waf_middleware(request: Request, call_next):
    raw = extract_request_string(request)
    tokens = tokenizer.encode(raw)
    score = model.reconstruction_error(tokens)
    
    if score > threshold:
        log_block(raw, score, mitre_tag(score, raw))
        return JSONResponse({"error": "Blocked by WAF"}, status_code=403)
    
    return await call_next(request)
```

### Transformer Autoencoder — Model Definition

```python
class WAFAutoencoder(nn.Module):
    def __init__(self, vocab_size, d_model=64, nhead=4, num_layers=2):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, d_model)
        encoder_layer = nn.TransformerEncoderLayer(d_model, nhead)
        self.encoder = nn.TransformerEncoder(encoder_layer, num_layers)
        self.decoder = nn.Linear(d_model, vocab_size)

    def forward(self, x):
        emb = self.embedding(x)
        enc = self.encoder(emb)
        return self.decoder(enc)
```

### Threshold Calibration

```python
errors = [reconstruction_error(model, seq) for seq in val_benign]
mean_err = np.mean(errors)
std_err  = np.std(errors)
threshold = mean_err + 3 * std_err   # k=3 chosen empirically

with open("checkpoints/thresholds.json", "w") as f:
    json.dump({"threshold": threshold, "mean": mean_err, "std": std_err}, f)
```

### MITRE ATT&CK Tagging

```python
def mitre_tag(score, raw_request):
    if any(kw in raw_request.lower() for kw in ["select", "union", "or 1=1"]):
        return "T1190 - Exploit Public-Facing App (SQLi)"
    if any(kw in raw_request.lower() for kw in ["<script>", "javascript:"]):
        return "T1059 - Command and Scripting Interpreter (XSS)"
    if "../" in raw_request or "/etc/passwd" in raw_request:
        return "T1083 - File and Directory Discovery"
    if "/admin" in raw_request or "/config" in raw_request:
        return "T1078 - Valid Accounts"
    return "T1190 - Unknown Anomaly"
```

> <img width="1215" height="717" alt="Screenshot 2026-04-21 at 12 31 44" src="https://github.com/user-attachments/assets/a067805e-ee0b-4da2-a845-10257ab7551e" />

---

## Integration Details

The frontend React dashboard communicates with the WAF proxy via REST API calls to the Render-deployed backend. The `VITE_API_URL` environment variable on Vercel points to the Render service URL.

The AI Security Assistant uses the Gemini API and connects to the local Kali attack environment through the ngrok tunnel (`tranquil-perm-swung.ngrok-free.dev`). Commands typed in the dashboard chat are forwarded through ngrok to the local assistant backend, which executes them in the Docker Kali container.

**Repository:** [https://github.com/RishitLaddha/404AnomalyNotFound](https://github.com/RishitLaddha/404AnomalyNotFound)
**Live Demo:** [https://404-anomaly-not-found.vercel.app/](https://404-anomaly-not-found.vercel.app/)