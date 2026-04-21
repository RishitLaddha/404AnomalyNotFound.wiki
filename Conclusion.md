## 📋 Summary of Work

404AnomalyNotFound is a fully functional, end-to-end prototype of an unsupervised Transformer-based Web Application Firewall, built for Smart India Hackathon Problem ID 25172 at ATLAS SkillTech University.

The project spans the full ML engineering lifecycle: dataset collection and filtering from three simulated web applications (DVWA, Juice Shop, WebGoat), design and implementation of a custom character-level HTTP tokenizer with an 87-token vocabulary, training of a Transformer autoencoder on 77,000 benign HTTP requests using a T4 GPU on Google Colab, calibration of a statistical anomaly threshold, and deployment of a real-time reverse-proxy WAF backed by a React dashboard on Vercel and Render.

The core insight driving the project — that benign HTTP traffic has a learnable structural grammar, and that attacks systematically violate that grammar — was validated experimentally. The trained model achieves a reconstruction error separation of approximately 10,000× between benign and malicious traffic, enabling clean threshold-based blocking with zero false positives on normal application routes and an 89% block rate against a diverse set of simulated attacks.

---

## 🎓 Key Learnings

**Unsupervised anomaly detection is viable for WAFs.** The absence of labeled attack data is not a limitation but an advantage — the model generalizes to attack types it has never seen because it learns what "normal" looks like rather than memorizing what "attacks" look like.

**Data quality matters more than data quantity.** The most time-consuming part of this project was not model architecture or training but cleaning the benign training corpus — filtering out HTTP failures, de-duplicating structurally identical requests, and ensuring sufficient diversity across application types.

**Threshold calibration is the critical engineering challenge.** In unsupervised anomaly detection, there is no ground truth to optimize against. Thoughtful statistical calibration (mean + k·σ on held-out benign validation data) is essential for achieving the right precision-recall tradeoff.

**Full-stack deployment is as hard as the ML.** Building the model was straightforward compared to resolving CORS issues, Vercel/Render environment configuration, React routing bugs, and API integration failures. Real-world ML systems require as much software engineering effort as machine learning research.

**MITRE ATT&CK adds operational value.** Mapping blocked requests to standardized technique IDs transforms raw WAF logs from opaque binary decisions into actionable security intelligence — a significant usability improvement for security teams.

---

## ✅ Final Outcome

The project successfully delivers a working prototype that:

- Requires **no labeled attack data** to train
- Detects **zero-day, unseen attack patterns** through structural anomaly detection
- Operates as a **real-time HTTP reverse proxy** with sub-second inference latency
- Provides a **live, deployed dashboard** at [[404-anomaly-not-found.vercel.app](https://404-anomaly-not-found.vercel.app/)](https://404-anomaly-not-found.vercel.app/)
- Integrates an **AI security assistant** for natural-language WAF analysis
- Tags blocked requests with **MITRE ATT&CK technique identifiers**
- Achieves **0% false positives** and **89% block rate** on the demo attack set

This prototype demonstrates that the Transformer architecture, originally designed for natural language, can be effectively repurposed for HTTP request anomaly detection — opening a promising direction for the next generation of intelligent, label-free web application security systems.