## Flowchart / Architecture Diagram
> <img width="639" height="494" alt="Screenshot 2026-04-22 at 03 17 47" src="https://github.com/user-attachments/assets/c6c498e6-62c9-41de-a7fa-a7a599427e67" />


---

## Algorithm — Unsupervised Transformer Autoencoder

The core algorithm is **reconstruction-error-based anomaly detection**:

1. Train an autoencoder only on benign (normal) HTTP traffic
2. The model learns to reconstruct normal requests with near-zero error
3. At inference, feed any incoming request through the autoencoder
4. Compute mean squared error between original and reconstructed token sequences
5. If error > calibrated threshold → anomaly → BLOCK; else → ALLOW

The Transformer architecture uses multi-head self-attention to model long-range dependencies across token positions in the HTTP request — capturing structural patterns that simpler models (LSTM, CNN) miss.

---

## Step-by-Step Working

### Step 1 — Environment Setup

Start all three components in separate terminals before any testing:

```bash
# Terminal 1: Start Kali Linux on Docker, then run the vulnerable backend
python3 Simulation-Sandbox/target_app.py
# Runs on port 8080

<img width="1004" height="465" alt="Screenshot 2026-04-22 at 01 31 55" src="https://github.com/user-attachments/assets/a812d888-a133-4f24-ae01-967231a747ce" />

# Terminal 2: Start the Transformer WAF proxy
python3 waf_proxy.py
# Runs on port 8000



# Terminal 3: Open ngrok tunnel for AI Assistant
ngrok http --domain=tranquil-perm-swung.ngrok-free.dev 5001



```

> <img width="975" height="448" alt="Screenshot 2026-04-22 at 01 32 26" src="https://github.com/user-attachments/assets/df88cabc-fe19-4e7e-ac02-dad7d52d7cab" /><img width="1004" height="465" alt="Screenshot 2026-04-22 at 01 31 55" src="https://github.com/user-attachments/assets/a812d888-a133-4f24-ae01-967231a747ce" /><img width="985" height="444" alt="Screenshot 2026-04-22 at 01 32 58" src="https://github.com/user-attachments/assets/251ba414-5374-4002-9cbf-49d7e23879bd" />
---

### Step 2 — Kaggle Training Notebook

The model was trained on Kaggle using a T4 GPU. The notebook tokenizes 77K benign HTTP requests, trains the Transformer autoencoder for 26 epochs with early stopping, and exports `best.pt` and `thresholds.json`.

**Kaggle Notebook:** [[waf-training-pinnacle](https://www.kaggle.com/code/wsijdicudhincjfc/waf-training-pinnacle)](https://www.kaggle.com/code/wsijdicudhincjfc/waf-training-pinnacle)

Training convergence:
```
Epoch  1: Train loss 0.1826 → Val loss 0.0037
Epoch  5: Train loss 0.0005 → Val loss 0.0002
Epoch 10: Train loss 0.0001 → Val loss 0.0001
Epoch 26: Train loss 0.00001 → Val loss 0.00001 (early stop)
```

> 
<img width="1335" height="915" alt="Screenshot 2026-04-22 at 03 23 20" src="https://github.com/user-attachments/assets/8ef63fc2-6dba-4f3c-9c79-f283beabba27" />
<img width="430" height="487" alt="Screenshot 2026-04-22 at 03 23 48" src="https://github.com/user-attachments/assets/af28825c-c305-4a49-9808-b26197247281" />

---

### Step 3 — sqlmap Test (SQL Injection)

**Against unprotected backend (:8080):**
```bash
# In AI Assistant:
Run sqlmap against http://host.docker.internal:8080/login --batch
```
Result: sqlmap finds SQL injection vulnerability. Backend is compromised.

> <img width="1211" height="764" alt="Screenshot 2026-04-22 at 01 34 08" src="https://github.com/user-attachments/assets/ccdbfe6b-ab09-4f4b-8a0b-ce05246c7b10" />
<img width="1214" height="800" alt="Screenshot 2026-04-22 at 01 34 17" src="https://github.com/user-attachments/assets/4a1348be-db12-4a56-920a-81bef762f390" />
<img width="1011" height="85" alt="Screenshot 2026-04-22 at 01 34 23" src="https://github.com/user-attachments/assets/33cc39f1-be05-471d-9116-364f7f0039c8" />
<img width="1209" height="717" alt="Screenshot 2026-04-22 at 01 35 11" src="https://github.com/user-attachments/assets/141301ed-0773-4256-8757-1e3e2f127f92" />

**Against WAF (:8000):**
```bash
# In AI Assistant:
Run sqlmap against http://host.docker.internal:8000/login?user=admin --batch
```
Result: All malicious SQL payloads intercepted by WAF. sqlmap reports no vulnerabilities found — WAF blocked every injection attempt.

> <img width="1209" height="762" alt="Screenshot 2026-04-22 at 01 36 17" src="https://github.com/user-attachments/assets/a41142eb-c5e0-4735-b47d-affb8d16db7c" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 01 38 26" src="https://github.com/user-attachments/assets/48c58b7d-122c-47a8-a094-ac3824a0c6e3" />
<img width="1280" height="832" alt="Screenshot 2026-04-22 at 01 38 34" src="https://github.com/user-attachments/assets/8fbbfeb9-e8d9-4658-8d94-86af7f9b29a6" />
<img width="1312" height="912" alt="Screenshot 2026-04-22 at 01 39 06" src="https://github.com/user-attachments/assets/5ec2269e-b1a8-4c20-968a-4cb6fdcdea71" />
<img width="1312" height="912" alt="Screenshot 2026-04-22 at 01 39 22" src="https://github.com/user-attachments/assets/8a23e5e1-9506-4001-a8b6-b93165907ac3" />
<img width="1312" height="912" alt="Screenshot 2026-04-22 at 01 39 30" src="https://github.com/user-attachments/assets/53a27b83-7930-4e1a-b816-6ad14f25336e" />
<img width="1120" height="198" alt="Screenshot 2026-04-22 at 01 59 49" src="https://github.com/user-attachments/assets/2d1d8b18-4e0b-46d4-a512-78619478bdcd" />

---

### Step 4 — nmap Scan

```bash
# In AI Assistant:
run nmap on host.docker.internal ports 8000,8080,9001,9002,9003
```
Result: Ports discovered and fingerprinted. WAF port 8000 and backend port 8080 identified. WAF does not block nmap (port scanning is network-level, not HTTP payload anomaly).

> Add screenshot of nmap output here.
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 06 03" src="https://github.com/user-attachments/assets/9fc0e1c8-0664-4688-b0ac-a305b461baa2" />
<img width="998" height="80" alt="Screenshot 2026-04-22 at 02 06 13" src="https://github.com/user-attachments/assets/2e3a2739-dc50-4c77-a1bd-7092169d2031" />
<img width="1330" height="915" alt="Screenshot 2026-04-22 at 02 06 22" src="https://github.com/user-attachments/assets/2aefdaf4-ad9b-4045-b4b7-fd1a40ed1c77" />
<img width="924" height="556" alt="Screenshot 2026-04-22 at 02 06 39" src="https://github.com/user-attachments/assets/0c53813d-d48d-4996-b3d6-3ce62a3f19ff" />

---

### Step 5 — nikto Vulnerability Scan

**Against unprotected backend (:8080):**
```bash
# In AI Assistant:
Run nikto against http://host.docker.internal:8080
```
Result: Multiple vulnerabilities found — missing headers, exposed admin paths, outdated server info.

**Against WAF shield (:8000):**
```bash
# In AI Assistant:
Run nikto against http://host.docker.internal:8000
```
Result: Nikto's probes trigger high anomaly scores. Malicious path traversal and header injection attempts blocked by WAF.

> 
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 08 57" src="https://github.com/user-attachments/assets/7f1e6556-0b85-4e1b-a904-e5f6997fcf68" />
<img width="1009" height="82" alt="Screenshot 2026-04-22 at 02 09 23" src="https://github.com/user-attachments/assets/b394c09d-a355-4473-9e5f-f9c0fd77c72c" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 09 27" src="https://github.com/user-attachments/assets/951822f1-d1d8-40bc-919f-c180100f1ac2" />
<img width="1312" height="912" alt="Screenshot 2026-04-22 at 02 10 06" src="https://github.com/user-attachments/assets/7832435f-5fa2-40a4-87e8-f2bec1006cda" />
<img width="1312" height="912" alt="Screenshot 2026-04-22 at 02 10 09" src="https://github.com/user-attachments/assets/44205533-578e-476f-a449-12f0458b35e2" />
<img width="1312" height="912" alt="Screenshot 2026-04-22 at 02 10 17" src="https://github.com/user-attachments/assets/b31abe27-d78c-4bde-a927-96d98fbd8db9" />
<img width="1312" height="912" alt="Screenshot 2026-04-22 at 02 10 25" src="https://github.com/user-attachments/assets/904156d4-83e8-4a7c-81a4-fc962ab4db83" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 13 29" src="https://github.com/user-attachments/assets/5cdb43ba-0a34-41a9-b0e2-f2933df1bed6" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 08 34" src="https://github.com/user-attachments/assets/a202630a-3b6f-46f6-b94a-554a0357cee9" />


---

### Step 6 — dirb Directory Brute-Force

**Against unprotected backend (:8080):**
```bash
# In AI Assistant:
Run dirb against http://host.docker.internal:8080
```
Result: Hidden directories discovered including `/admin`, `/config`, `/backup`.

> 
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 17 16" src="https://github.com/user-attachments/assets/45756c35-f0bb-40d1-972e-54fe4ab1de45" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 17 23" src="https://github.com/user-attachments/assets/2b03664c-e6ba-40c0-86c0-70493117f5d7" />
<img width="1005" height="81" alt="Screenshot 2026-04-22 at 02 17 44" src="https://github.com/user-attachments/assets/fc54c856-6f4d-48ac-bb54-3ac025840abe" />
<img width="1330" height="915" alt="Screenshot 2026-04-22 at 02 18 02" src="https://github.com/user-attachments/assets/6f6ae824-6a83-428a-a90c-67908851f3e3" />
<img width="1010" height="82" alt="Screenshot 2026-04-22 at 02 18 06" src="https://github.com/user-attachments/assets/1ee490bc-e382-4190-84c7-ea47dd52aadd" />
<img width="1312" height="912" alt="Screenshot 2026-04-22 at 02 19 38" src="https://github.com/user-attachments/assets/1e0a7f71-2123-40c6-92db-95babb3aa0da" />

---

### Step 7 — gobuster Directory Scan

**Against unprotected backend (:8080):**
```bash
# In AI Assistant:
Run gobuster dir -u http://host.docker.internal:8080
```
Result: Aggressive directory enumeration finds sensitive endpoints. WAF on :8000 detects the abnormal path patterns and blocks them.

> <img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 21 38" src="https://github.com/user-attachments/assets/a5eb85d5-c274-4ef3-b223-74673085fae4" />
<img width="1280" height="832" alt="Screenshot 2026-04-22 at 02 22 08" src="https://github.com/user-attachments/assets/597a91d9-ee90-478c-a11d-b26a06053623" />
<img width="1014" height="99" alt="Screenshot 2026-04-22 at 02 21 54" src="https://github.com/user-attachments/assets/8d894a26-64bb-445f-89ec-3a75f7a1abdd" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 21 46" src="https://github.com/user-attachments/assets/fdca6032-0d0b-4d04-bb48-42701d434ec6" />

---

### Step 8 — AI Assistant WAF Log Analysis

After each attack tool run, paste the WAF proxy output into the AI Assistant for analysis:

```
Mhmm, very interesting target analysis. Now look at these logs that my WAF 
intercepted at the exact same moment. Compare the two and tell me how my 
WAF performed: {paste waf_proxy.py output block here}
```

The AI assistant (Gemini) compares the attack tool's findings against the WAF's block log and provides a natural language analysis of WAF performance.

> 
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 14 08" src="https://github.com/user-attachments/assets/6288a7f6-02c2-4e0b-aa54-9ab48270c754" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 14 13" src="https://github.com/user-attachments/assets/4986992a-5f98-4408-9c64-b5971f90ed5a" />



---

## Data Flow Explanation

```
Client / Attacker
      |
      | HTTP Request
      v
waf_proxy.py (port 8000)
      |
      | raw request string
      v
HTTP Tokenizer (vocab.json)
      |
      | integer token sequence [t1, t2, ... tN]
      v
Transformer Encoder
      |
      | latent representation z
      v
Transformer Decoder
      |
      | reconstructed token sequence [t1', t2', ... tN']
      v
MSE(original, reconstructed) = anomaly_score
      |
      +-- score > threshold --> BLOCK (403) --> waf.log + MITRE tag
      |
      +-- score <= threshold --> ALLOW --> forward to port 8080 --> response to client
```