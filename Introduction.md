<html><head></head><body><h1>Introduction</h1>
<h2>📚 Background</h2>
<p>Web Application Firewalls (WAFs) are the first line of defence for modern web applications. They inspect incoming HTTP/HTTPS traffic and block malicious requests before they reach the application layer. As web attacks have grown in volume and sophistication — from simple SQL injections to advanced zero-day exploits — conventional WAFs have struggled to keep pace.</p>
<p>Rule-based WAFs like ModSecurity operate on hand-crafted signatures and regular expressions. While they are interpretable and fast, they require continuous, manual rule updates and are routinely bypassed by minor obfuscations (e.g., <code>SeLeCt</code> instead of <code>SELECT</code>). The cybersecurity community has increasingly turned to machine learning, but most ML-based WAFs still rely on supervised learning, requiring expensive, curated datasets of labeled attacks.</p>
<hr>
<h2>💡 Motivation</h2>
<p><strong>Smart India Hackathon (SIH) Problem ID 25172</strong> motivated this project. The challenge: build an intelligent WAF capable of defending web applications against evolving, previously unseen attack types — without depending on signature databases or labeled malicious traffic.</p>
<p>We observed that legitimate HTTP requests follow a consistent structural "grammar" — predictable paths, headers, parameter formats. Attacks, by contrast, inject structural anomalies: nested SQL keywords, script tags in URL parameters, path traversal sequences (<code>../</code>), or shell metacharacters. An unsupervised model trained only on benign traffic should learn this grammar and flag deviations. This insight led us to a <strong>Transformer autoencoder</strong> approach — the same attention-based architecture that revolutionized NLP, now applied to HTTP request tokenization and reconstruction-error-based anomaly detection.</p>
<hr>
<h2>🔍 Existing Systems</h2>

System | Approach | Limitation
-- | -- | --
ModSecurity (OWASP CRS) | Rule-based regex matching | Bypassable, needs constant updates
AWS WAF | Managed rule groups | Expensive, black-box, rule-bound
Cloudflare WAF | ML + Rules hybrid | Proprietary, no zero-shot capability
Supervised ML WAFs (e.g., LogisticRegression on CSIC) | Labeled attack classification | Fails on unseen attack variants
Anomaly-based IDS (Snort, Suricata) | Signature + stats | Network-level, not HTTP-aware


<hr>
<h2>⚠️ Limitations of Existing Systems</h2>
<ul>
<li><strong>Signature dependency:</strong> Any novel attack variant that doesn't match a known signature passes through rule-based WAFs undetected.</li>
<li><strong>Label requirement:</strong> Supervised ML WAFs need large, balanced, labeled datasets of attacks — prohibitively expensive to maintain as attack landscapes shift.</li>
<li><strong>No structural understanding:</strong> Regex rules treat HTTP as a string, not as a structured protocol with semantic meaning.</li>
<li><strong>High false-positive rates:</strong> Overly aggressive rules block legitimate users, degrading application availability.</li>
<li><strong>No explainability:</strong> Commercial WAFs rarely expose why a request was blocked, making security auditing difficult.</li>
</ul>
<hr>
<h2>🚀 Proposed Solution</h2>
<p><strong>404AnomalyNotFound</strong> proposes an unsupervised Transformer autoencoder WAF:</p>
<ol>
<li><strong>Tokenization</strong> — HTTP requests are converted to a compact, character-level vocabulary of 87 tokens capturing paths, methods, headers, and parameters.</li>
<li><strong>Training on benign traffic only</strong> — The autoencoder learns to reconstruct normal requests with near-zero error. No attack data is needed.</li>
<li><strong>Anomaly scoring</strong> — At inference time, reconstruction error serves as an anomaly score. Benign traffic scores near 0; attacks score orders of magnitude higher.</li>
<li><strong>Calibrated thresholding</strong> — Statistical analysis of validation reconstruction errors sets an adaptive threshold. Requests above the threshold are blocked.</li>
<li><strong>Real-time reverse proxy</strong> — <code>waf_proxy.py</code> intercepts all traffic, scores each request, logs decisions with MITRE ATT&amp;CK tags, and forwards or blocks accordingly.</li>
<li><strong>Live dashboard</strong> — A React + Vite frontend deployed on Vercel visualizes WAF decisions, attack stats, logs, and provides an AI assistant for security queries.</li>
</ol></body></html>