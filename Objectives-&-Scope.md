<html><head></head><body><h1>Objectives &amp; Scope</h1>
<h2>🎯 Project Objectives</h2>
<ul>
<li><strong>Design an unsupervised Transformer autoencoder</strong> trained exclusively on benign HTTP traffic, eliminating any dependency on labeled attack datasets.</li>
<li><strong>Implement a character-level tokenizer</strong> for HTTP requests, producing a compact 87-token vocabulary that captures structural patterns in paths, methods, headers, and query parameters.</li>
<li><strong>Develop a real-time WAF reverse proxy</strong> (<code>waf_proxy.py</code>) capable of scoring each incoming HTTP request and blocking anomalies below configurable latency thresholds.</li>
<li><strong>Achieve a 10,000× or greater separation</strong> in reconstruction error between benign and malicious traffic, enabling reliable threshold-based blocking.</li>
<li><strong>Integrate MITRE ATT&amp;CK technique tagging</strong> to classify and explain blocked requests (e.g., T1190 for SQL injection, T1059 for XSS, T1083 for path traversal).</li>
<li><strong>Deploy a production-grade React dashboard</strong> on Vercel providing live attack logs, statistics, visualizations, and an AI security assistant powered by the Gemini API.</li>
<li><strong>Validate the system against a simulated attack environment</strong> using diverse attack types: SQL injection, XSS, command injection, path traversal, and authentication bypass.</li>
<li><strong>Maintain zero false positives</strong> on normal application traffic while achieving high detection rates on adversarial inputs.</li>
</ul>
<hr>
<h2>🗺️ Scope of the Project</h2>
<h3>In Scope</h3>
<ul>
<li>HTTP/HTTPS reverse-proxy WAF operating at the application layer (Layer 7)</li>
<li>Unsupervised anomaly detection using Transformer autoencoder architecture</li>
<li>Training on publicly available benign HTTP traffic datasets (DVWA, Juice Shop, WebGoat sessions)</li>
<li>Real-time scoring and decision-making (allow / block) per request</li>
<li>MITRE ATT&amp;CK integration for blocked request classification</li>
<li>React + Vite frontend dashboard deployed on Vercel</li>
<li>AI assistant (Gemini API) for WAF log analysis and security queries</li>
<li>Prototype/PoC-level evaluation suitable for academic and hackathon submission</li>
</ul>
<h3>Out of Scope</h3>
<ul>
<li>Production-scale deployment handling millions of requests per day (requires larger training corpus)</li>
<li>HTTPS/TLS termination and certificate management</li>
<li>User authentication and multi-tenant WAF management</li>
<li>Integration with commercial SIEM platforms</li>
<li>Mobile application security or API gateway functionality</li>
</ul>
<hr>
<h2>🛠️ Applications / Use Cases</h2>
<p><strong>SME Web Application Protection</strong>
Small and medium businesses that cannot afford enterprise WAF subscriptions can self-host this WAF to protect their web apps from common attacks.</p>
<p><strong>Zero-Day Attack Mitigation</strong>
Because the model learns the structure of normality rather than specific attack signatures, it can flag structurally novel attacks that no rule-based or supervised system has seen before.</p>
<p><strong>Security Research &amp; Benchmarking</strong>
Researchers can use the WAF as a baseline for comparing unsupervised anomaly detection approaches against supervised and rule-based alternatives.</p>
<p><strong>Security Operations (SecOps) Dashboards</strong>
The live dashboard and AI assistant enable security teams to monitor traffic patterns, review blocked requests with MITRE ATT&amp;CK context, and query the WAF's decision history in natural language.</p>
<p><strong>Academic / Hackathon Demonstrator</strong>
A fully deployed, end-to-end working prototype suitable for demonstrating ML-for-security concepts at competitions like SIH.</p>
<hr>

## 📊 Expected Outcomes
 
| Metric | Target | Achieved |
|--------|--------|---------|
| Reconstruction error separation (benign vs. attack) | ≥ 1000× | ✅ ~10,000× |
| False positive rate on normal traffic | 0% | ✅ 0% |
| Block rate on demo attack set | ≥ 80% | ✅ 89% |
| Training time (GPU) | < 30 min | ✅ ~10 min (T4) |
| Model validation loss | < 0.001 | ✅ 0.00001 |
| Live dashboard deployment | Vercel | ✅ Deployed |
| AI assistant integration | Gemini API | ✅ Integrated |
 


</body></html>