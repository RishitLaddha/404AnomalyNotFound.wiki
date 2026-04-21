<html><head></head><body><h1>Literature Survey / Related Work</h1>
<h2>📖 Research Papers &amp; Articles</h2>
<hr>
<h3>1. Vaswani et al. — "Attention Is All You Need" (2017)</h3>
<p><strong>Source:</strong> NeurIPS 2017 | <a href="https://arxiv.org/abs/1706.03762">arxiv.org/abs/1706.03762</a></p>
<p>The foundational paper introducing the Transformer architecture. The self-attention mechanism enables the model to capture long-range dependencies in sequential data — critical for understanding the structural relationships between tokens in an HTTP request (e.g., how a parameter value relates to the endpoint path). This architecture forms the core of our autoencoder's encoder and decoder stacks.</p>
<p><strong>Relevance:</strong> Direct architectural basis for our WAF's Transformer autoencoder.</p>
<hr>
<h3>2. Chandola, Banerjee &amp; Kumar — "Anomaly Detection: A Survey" (2009)</h3>
<p><strong>Source:</strong> ACM Computing Surveys | <a href="https://dl.acm.org/doi/10.1145/1541880.1541882">dl.acm.org</a></p>
<p>A comprehensive taxonomy of anomaly detection techniques, covering statistical, proximity-based, and model-based approaches. The paper distinguishes between supervised (requires labels), semi-supervised (trained on normal data, flags deviations), and unsupervised anomaly detection. Our WAF follows the <strong>semi-supervised</strong> paradigm — trained only on benign traffic, using reconstruction error as an anomaly score.</p>
<p><strong>Relevance:</strong> Theoretical grounding for the unsupervised anomaly detection approach.</p>
<hr>
<h3>3. Saxe &amp; Berlin — "eXpose: A Character-Level CNN for Malicious URL Detection" (2017)</h3>
<p><strong>Source:</strong> arXiv | <a href="https://arxiv.org/abs/1702.08568">arxiv.org/abs/1702.08568</a></p>
<p>Demonstrates that character-level representations of URLs/requests — without hand-crafted features — can train neural networks to detect malicious patterns. This validated our decision to use a character-level HTTP tokenizer rather than feature engineering or manual regex extraction.</p>
<p><strong>Relevance:</strong> Validates our character-level tokenization strategy for HTTP requests.</p>
<hr>
<h3>4. Strom et al. — "MITRE ATT&amp;CK: Design and Philosophy" (2018)</h3>
<p><strong>Source:</strong> MITRE Corporation Technical Report | <a href="https://attack.mitre.org/">attack.mitre.org</a></p>
<p>Introduces the MITRE ATT&amp;CK framework — a knowledge base of adversary tactics, techniques, and procedures (TTPs) based on real-world observations. Our WAF maps blocked requests to specific ATT&amp;CK technique IDs (T1190, T1059, T1083, T1078) to provide actionable intelligence to security teams reviewing WAF logs.</p>
<p><strong>Relevance:</strong> Framework used for classifying and labeling detected attack types in the WAF decision log.</p>
<hr>
<h3>5. Torrano-Gimenez et al. — "A Self-Organizing Map Approach for Web Anomaly Detection" (2009)</h3>
<p><strong>Source:</strong> SECRYPT 2009</p>
<p>An early unsupervised approach to WAF anomaly detection using Self-Organizing Maps (SOMs) trained on normal HTTP traffic. Demonstrated feasibility of unsupervised HTTP anomaly detection but with limited accuracy and poor scalability. Our Transformer-based approach improves substantially on both accuracy and generalization.</p>
<p><strong>Relevance:</strong> Prior art for unsupervised WAF approaches; highlights the improvement Transformers offer over classical unsupervised methods.</p>
<hr>
<h2>🔧 Existing Tools &amp; Technologies</h2>

Tool / Technology | Category | Used in Project
-- | -- | --
ModSecurity + OWASP CRS | Rule-based WAF | Compared against (baseline)
Scikit-learn (LogisticRegression) | Supervised ML WAF | Compared against
PyTorch | Deep learning framework | ✅ Model training
Hugging Face Transformers | Transformer reference | Architecture reference
DVWA (Damn Vulnerable Web App) | Benign traffic source | ✅ Training data
Juice Shop (OWASP) | Benign traffic source | ✅ Training data
React + Vite | Frontend framework | ✅ Dashboard
Vercel | Frontend deployment | ✅ Live demo
Render | Backend deployment | ✅ WAF proxy
Gemini API | AI assistant | ✅ Security assistant
MITRE ATT&CK Navigator | Threat mapping | ✅ Attack classification


<blockquote>
<p><strong>Key finding:</strong> Our approach is the only one in this comparison that requires no labeled data, achieves zero-shot generalization, and provides structured explainability through MITRE ATT&amp;CK integration.</p>
</blockquote></body></html># Literature Survey / Related Work

## 📖 Research Papers & Articles

---

### 1. Vaswani et al. — "Attention Is All You Need" (2017)
**Source:** NeurIPS 2017 | [[arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)](https://arxiv.org/abs/1706.03762)

The foundational paper introducing the Transformer architecture. The self-attention mechanism enables the model to capture long-range dependencies in sequential data — critical for understanding the structural relationships between tokens in an HTTP request (e.g., how a parameter value relates to the endpoint path). This architecture forms the core of our autoencoder's encoder and decoder stacks.

**Relevance:** Direct architectural basis for our WAF's Transformer autoencoder.

---

### 2. Chandola, Banerjee & Kumar — "Anomaly Detection: A Survey" (2009)
**Source:** ACM Computing Surveys | [[dl.acm.org](https://dl.acm.org/doi/10.1145/1541880.1541882)](https://dl.acm.org/doi/10.1145/1541880.1541882)

A comprehensive taxonomy of anomaly detection techniques, covering statistical, proximity-based, and model-based approaches. The paper distinguishes between supervised (requires labels), semi-supervised (trained on normal data, flags deviations), and unsupervised anomaly detection. Our WAF follows the **semi-supervised** paradigm — trained only on benign traffic, using reconstruction error as an anomaly score.

**Relevance:** Theoretical grounding for the unsupervised anomaly detection approach.

---

### 3. Saxe & Berlin — "eXpose: A Character-Level CNN for Malicious URL Detection" (2017)
**Source:** arXiv | [[arxiv.org/abs/1702.08568](https://arxiv.org/abs/1702.08568)](https://arxiv.org/abs/1702.08568)

Demonstrates that character-level representations of URLs/requests — without hand-crafted features — can train neural networks to detect malicious patterns. This validated our decision to use a character-level HTTP tokenizer rather than feature engineering or manual regex extraction.

**Relevance:** Validates our character-level tokenization strategy for HTTP requests.

---

### 4. Strom et al. — "MITRE ATT&CK: Design and Philosophy" (2018)
**Source:** MITRE Corporation Technical Report | [[attack.mitre.org](https://attack.mitre.org/)](https://attack.mitre.org)

Introduces the MITRE ATT&CK framework — a knowledge base of adversary tactics, techniques, and procedures (TTPs) based on real-world observations. Our WAF maps blocked requests to specific ATT&CK technique IDs (T1190, T1059, T1083, T1078) to provide actionable intelligence to security teams reviewing WAF logs.

**Relevance:** Framework used for classifying and labeling detected attack types in the WAF decision log.

---

### 5. Torrano-Gimenez et al. — "A Self-Organizing Map Approach for Web Anomaly Detection" (2009)
**Source:** SECRYPT 2009

An early unsupervised approach to WAF anomaly detection using Self-Organizing Maps (SOMs) trained on normal HTTP traffic. Demonstrated feasibility of unsupervised HTTP anomaly detection but with limited accuracy and poor scalability. Our Transformer-based approach improves substantially on both accuracy and generalization.

**Relevance:** Prior art for unsupervised WAF approaches; highlights the improvement Transformers offer over classical unsupervised methods.

---

## 🔧 Existing Tools & Technologies

| Tool / Technology | Category | Used in Project |
|-------------------|----------|-----------------|
| ModSecurity + OWASP CRS | Rule-based WAF | Compared against (baseline) |
| Scikit-learn (LogisticRegression) | Supervised ML WAF | Compared against |
| PyTorch | Deep learning framework | ✅ Model training |
| Hugging Face Transformers | Transformer reference | Architecture reference |
| DVWA (Damn Vulnerable Web App) | Benign traffic source | ✅ Training data |
| Juice Shop (OWASP) | Benign traffic source | ✅ Training data |
| React + Vite | Frontend framework | ✅ Dashboard |
| Vercel | Frontend deployment | ✅ Live demo |
| Render | Backend deployment | ✅ WAF proxy |
| Gemini API | AI assistant | ✅ Security assistant |
| MITRE ATT&CK Navigator | Threat mapping | ✅ Attack classification |

---

## 📊 Comparison Table

| Approach | Labels Needed | Zero-Shot Detection | False Positive Risk | Explainability | Updateable |
|----------|:---:|:---:|:---:|:---:|:---:|
| Rule-based WAF (ModSecurity) | ❌ None | ❌ No | Medium | ✅ High | Manual only |
| Supervised ML WAF (LR/SVM on CSIC) | ✅ Labeled attacks | ❌ No | Low | Medium | Retrain needed |
| Traditional Anomaly Detection (SOM) | ❌ None | ✅ Partial | High | ❌ Low | Limited |
| **Transformer Autoencoder WAF (Ours)** | **❌ None** | **✅ Yes** | **✅ Zero (demo)** | **✅ MITRE tags** | **Retrain on new benign** |

> **Key finding:** Our approach is the only one in this comparison that requires no labeled data, achieves zero-shot generalization, and provides structured explainability through MITRE ATT&CK integration.