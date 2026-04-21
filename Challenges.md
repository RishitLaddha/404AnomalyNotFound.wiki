# Challenges & Limitations

## 🧱 Problems Faced During Development

---

### 1. Benign Dataset Quality & Diversity

**Problem:** The model's ability to generalize depends entirely on the quality of the benign training corpus. Many publicly available "benign" datasets (e.g., WebGoat sessions) turned out to be 91% HTTP failures (404s, 500s) — structurally unlike real application traffic. Training on such noise caused the model to learn failure patterns rather than normality.

**Solution:** Strictly filtered the dataset to successful responses only (HTTP 2xx/3xx). Combined three different application sources — DVWA, Juice Shop, and WebGoat filtered sessions — to increase structural diversity. Final corpus: 77,000 requests, ~200 unique structural patterns.

---

### 2. Tokenization Design for HTTP Requests

**Problem:** HTTP requests contain mixed content — methods, paths, query strings, headers, body payloads — each with different structural significance. Naive character-level encoding was too granular; word-level tokenization didn't capture attack-specific substrings (e.g., `OR 1=1`, `../`).

**Solution:** Designed a custom character-level tokenizer operating on a vocabulary of 87 tokens that preserves HTTP structure while being sensitive to common attack substrings. Special tokens for `[PAD]`, `[UNK]`, and structural delimiters ensured consistent sequence lengths.

---

### 3. Threshold Calibration (False Positive vs. False Negative Tradeoff)

**Problem:** Setting the anomaly threshold too low caused false positives (legitimate requests blocked); too high missed attacks. There was no labeled ground truth to optimize against in a purely unsupervised setting.

**Solution:** Computed reconstruction error statistics (mean, standard deviation) over a held-out benign validation set. Set the threshold at `mean + k·σ` with `k` tuned empirically. Final thresholds stored in `checkpoints/thresholds.json`. Achieved 0% false positives with 89% block rate on the demo attack set.

---

### 4. Real-Time Proxy Latency

**Problem:** Running a Transformer forward pass per HTTP request introduced latency that could degrade user experience if the WAF was placed in the critical path.

**Solution:** Optimized the model for inference — reduced layer depth, used `torch.no_grad()` for all inference passes, and cached the tokenizer vocabulary. Final inference latency is within acceptable bounds for proxy deployment at demo scale.

---

### 5. Frontend–Backend Integration & CORS

**Problem:** The React dashboard running on Vercel needed to communicate with the backend WAF proxy deployed on Render. Cross-Origin Resource Sharing (CORS) restrictions, environment variable management, and mismatched API endpoint URLs caused repeated integration failures during early deployment.

**Solution:** Added explicit CORS middleware to the FastAPI backend, standardized all API base URLs through Vite environment variables (`VITE_API_URL`), and configured Render's environment to expose the correct port. Also resolved multiple issues across 4 iterative fix rounds (P1–P4) covering routing, API connectivity, and UI rendering bugs.

---

### 6. Training Infrastructure

**Problem:** Local machines lacked the GPU memory to train the Transformer autoencoder in reasonable time. CPU training was impractically slow for 77K sequences.

**Solution:** Used Google Colab with T4 GPU for training. Total training time: ~10 minutes for 26 epochs with early stopping. Model checkpoint (`best.pt`) and thresholds exported and committed to the repository.

---

## ⚠️ Limitations of the System

**Dataset Scale:** 77K requests with approximately 200 unique structural patterns is sufficient for a proof-of-concept but insufficient for production deployment. A real-world WAF would need millions of diverse benign requests across many application types, user behaviors, and traffic patterns to achieve robust generalization.

**Prototype Threshold:** The current anomaly threshold is calibrated on the demo dataset. In a new deployment environment, the threshold would need recalibration against that application's specific traffic baseline.

**HTTP/2 and Encrypted Traffic:** The current implementation operates on HTTP/1.1 at the proxy level. HTTP/2 multiplexing and HTTPS termination are not implemented; production use would require TLS offloading and protocol adaptation.

**Single-Application Training:** The model was trained on traffic from three simulated vulnerable applications. Production deployment requires training on the target application's own benign traffic for best accuracy.

**Adversarial Evasion:** A sufficiently knowledgeable attacker aware of the model's architecture could craft requests that mimic the statistical properties of benign traffic. Adversarial robustness evaluation is left for future work.

**No Rate Limiting / DDoS Protection:** The WAF focuses on payload anomaly detection. Volumetric DDoS attacks are out of scope and require complementary network-level protections.