<html><head></head><body><h1>Technologies Used</h1>
<h2>Programming Languages</h2>

Language | Version | Role
-- | -- | --
Python | 3.10+ | WAF proxy, model training, tokenizer, backend
JavaScript (ES2022) | — | React dashboard frontend
Bash | — | Docker setup, terminal commands, attack scripts

</body></html># Technologies Used

## Programming Languages

| Language | Version | Role |
|----------|---------|------|
| Python | 3.10+ | WAF proxy, model training, tokenizer, backend |
| JavaScript (ES2022) | — | React dashboard frontend |
| Bash | — | Docker setup, terminal commands, attack scripts |

---

## Frameworks / Libraries

### Backend & ML
| Library | Purpose |
|---------|---------|
| PyTorch | Transformer autoencoder — model definition, training, inference |
| FastAPI | WAF proxy and REST API server |
| Uvicorn | ASGI server running FastAPI |
| aiohttp | Async HTTP proxying — forwarding allowed requests to backend |
| Flask | Simulation Sandbox target app (`target_app.py`) |

### Frontend
| Library | Purpose |
|---------|---------|
| React 18 | Dashboard UI framework |
| Vite 5 | Frontend build tool and dev server |
| Recharts | Live attack charts and visualizations |
| Tailwind CSS | Utility-first styling |
| React Router | Client-side routing across dashboard pages |

### AI & APIs
| Library | Purpose |
|---------|---------|
| Google Gemini API | AI security assistant powering natural-language WAF analysis |
| ngrok | Tunnel exposing local AI assistant backend to the internet |

---

## Tools

| Tool | Purpose |
|------|---------|
| Git + GitHub | Version control and repository hosting |
| Docker | Running Kali Linux for attack tool execution |
| Kali Linux (Docker image) | Attack platform — sqlmap, nikto, nmap, dirb, gobuster |
| sqlmap | SQL injection testing against :8080 and :8000 |
| nikto | Web server vulnerability scanner |
| nmap | Network port and service scanner |
| dirb | Directory brute-force scanner |
| gobuster | Directory and DNS brute-force tool |
| Google Colab (T4 GPU) | Model training infrastructure |
| Kaggle Notebooks | Alternative training platform — [[WAF Training Notebook](https://www.kaggle.com/code/wsijdicudhincjfc/waf-training-pinnacle)](https://www.kaggle.com/code/wsijdicudhincjfc/waf-training-pinnacle) |
| Vercel | Frontend deployment (React dashboard) |
| Render | Backend deployment (WAF proxy API) |
| Postman | API testing during development |

---

## Hardware

| Hardware | Specification | Purpose |
|----------|--------------|---------|
| Local Machine | Any modern laptop/desktop | Running Docker, serving frontend dev server |
| Google Colab T4 GPU | 16GB VRAM | Transformer autoencoder training (~10 min) |
| Vercel Edge Network | Cloud CDN | Dashboard delivery |
| Render Cloud | Cloud compute | Hosting WAF proxy in production |

---

## MITRE ATT&CK Techniques Detected

| Technique ID | Name | Trigger |
|-------------|------|---------|
| T1190 | Exploit Public-Facing Application (SQLi) | `OR 1=1`, `UNION SELECT`, etc. |
| T1059 | Command and Scripting Interpreter (XSS) | `<script>`, `javascript:` in headers/params |
| T1083 | File and Directory Discovery | `../`, `/etc/passwd`, path traversal |
| T1078 | Valid Accounts (Auth bypass) | `/admin`, `/config` anomalous access |