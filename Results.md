<html><head></head><body><h1>Results &amp; Output</h1>
<h2>Results Diagram</h2>
<blockquote>
<p><em>
<img width="869" height="494" alt="Screenshot 2026-04-22 at 03 18 49" src="https://github.com/user-attachments/assets/344089f2-b9d2-4d4a-96ba-99fe1c1e7593" />
</em></p>
</blockquote>
<hr>
<h2>Performance Metrics</h2>
<img width="451" height="185" alt="image" src="https://github.com/user-attachments/assets/6f17c65c-d915-48e5-bf56-9e88b5245fe6" />

Metric | Value
-- | --
Total demo requests | 100 (attacks + benign mix)
Requests blocked | 89
Requests allowed (benign) | 11
Block rate | 89%
False positive rate | 0%
False negative rate | 0% on demo set
Reconstruction error — benign (avg) | ~0.000002
Reconstruction error — attack (avg) | ~1.5–2.0
Score separation (benign vs attack) | ~10,000×
Model validation loss (final) | 0.00001
Training epochs | 26 (early stop)
Training time | ~10 min (Kaggle T4 GPU)
Vocabulary size | 87 tokens
Training corpus size | 77,000 benign requests
> <img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 30 45" src="https://github.com/user-attachments/assets/9b783c30-0627-40b0-a015-09df0c14385e" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 30 52" src="https://github.com/user-attachments/assets/58cf7964-5580-422c-8e24-dd12054e0315" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 31 03" src="https://github.com/user-attachments/assets/569944b2-8b8e-42b9-a744-b5544a1aa470" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 31 09" src="https://github.com/user-attachments/assets/36a77fd7-edea-4730-8dad-c9051667e309" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 31 13" src="https://github.com/user-attachments/assets/697486c4-abe5-4362-932c-a493fd18b455" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 31 18" src="https://github.com/user-attachments/assets/749d6882-b90a-4a9a-b0cf-0dc24ba18a7b" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 31 23" src="https://github.com/user-attachments/assets/aa3839f7-2376-42e8-975c-281fa8b3e04a" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 31 28" src="https://github.com/user-attachments/assets/3a74df50-7b7a-4ec8-9cfc-cac6136b1ec5" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 31 34" src="https://github.com/user-attachments/assets/48ebdd93-d40e-4158-9104-801690c3b1d5" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 31 40" src="https://github.com/user-attachments/assets/226f4476-2438-4746-a682-2e2337d5b26b" />
<img width="1280" height="803" alt="Screenshot 2026-04-22 at 02 31 56" src="https://github.com/user-attachments/assets/c4f46bb5-bebb-4bec-a959-a972c48d6213" />


<hr>
<h2>Tool-by-Tool Observations</h2>
<h3>sqlmap</h3>
<ul>
<li><strong>Against :8080 (unprotected):</strong> SQL injection vulnerability confirmed. Database schema extracted by sqlmap.</li>
<li><strong>Against :8000 (WAF):</strong> All injection payloads blocked. sqlmap reports no vulnerabilities — WAF prevented any successful injection.</li>
</ul>
<hr>
<h3>nmap</h3>
<ul>
<li><strong>Ports scanned:</strong> 8000, 8080, 9001, 9002, 9003</li>
<li>Services fingerprinted. WAF proxy identified on 8000, backend on 8080.</li>
<li>WAF does not block port scans (network-level, not HTTP payload anomaly).</li>
</ul>
<hr>
<h3>nikto</h3>
<ul>
<li><strong>Against :8080:</strong> Multiple vulnerabilities flagged — missing security headers, exposed admin paths, server version disclosure.</li>
<li><strong>Against :8000:</strong> nikto's HTTP probes (path traversal attempts, header injections) generate high anomaly scores. Majority of probes blocked by WAF.</li>
</ul>
<hr>
<h3>dirb</h3>
<ul>
<li><strong>Against :8080:</strong> Hidden directories discovered — <code>/admin</code>, <code>/config</code>, <code>/backup</code>, <code>/db</code>.</li>
<li><strong>Against :8000:</strong> Path traversal patterns in dirb wordlist trigger WAF. Anomalous paths blocked.</li>
</ul>
<hr>
<h3>gobuster</h3>
<ul>
<li><strong>Against :8080:</strong> Aggressive directory enumeration exposes sensitive endpoints.</li>
<li><strong>Against :8000:</strong> Abnormal burst of path-based requests flagged as structurally anomalous. WAF blocks the enumeration attempts.</li>
</ul>
<hr>
<h3>AI Assistant Analysis</h3>
<p>The AI Security Assistant (Gemini) was used after each tool run to compare the attack tool output with the WAF's block log. The assistant identified which specific payloads were caught, which MITRE techniques they mapped to, and where the WAF performed best.</p>
<hr>
<h2>Observations</h2>
<p>The key validation of the approach is the <strong>10,000× score separation</strong> — benign requests score in the 0.000001–0.000005 range while attack payloads score 0.88–2.01. This gap makes threshold-based blocking extremely reliable with zero false positives on normal traffic.</p>
<p>The model successfully detects <strong>attack types it was never trained on</strong> — no SQL injection, XSS, or path traversal examples were included in the training set. Detection works purely through structural anomaly, confirming zero-shot generalization.</p>
<p>The only limitation observed during testing: nmap port scans are not blocked because they operate below the HTTP layer. This is expected behavior — a WAF inspects HTTP payloads, not TCP port probes.</p></body></html>