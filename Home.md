<html><head></head><body><h1>404AnomalyNotFound</h1>
<blockquote>
<p><strong>Transformer-based Unsupervised Web Application Firewall</strong>
SIH Problem ID: 25172 · ATLAS SkillTech University</p>
</blockquote>


| Name | App ID | GitHub |
|------|--------|--------|
| Rishit Laddha | 2309575 | [@RishitLaddha](https://github.com/RishitLaddha) |



> **Transformer-based Unsupervised Web Application Firewall**
> SIH Problem ID: 25172 · ATLAS SkillTech University
---

## 🧑‍🏫 Guide / Faculty

**Faculty Guide:** Yogesh Haridas Jadhav
**Institution:** ATLAS SkillTech University — uGDX School of Technology

---

## 🗂️ Project Domain

**Cybersecurity · Machine Learning · Web Security**

---

## 📝 Short Description

404AnomalyNotFound is a **Transformer-based, unsupervised Web Application Firewall (WAF)** that detects anomalous HTTP traffic without requiring labeled attack data. By training exclusively on benign traffic, the model learns the structural "grammar" of normal requests and flags deviations — enabling zero-shot detection of unseen attack patterns like SQL injection, XSS, path traversal, and command injection.

The system runs as a real-time reverse proxy, integrates MITRE ATT&CK technique tagging, and ships with a live React dashboard (link in Quick Links below).

---

## ❗ Problem Statement

Traditional rule-based WAFs (e.g., ModSecurity) require constant manual rule updates and are easily bypassed by novel attack variants. Supervised ML-based WAFs need labeled attack datasets that are expensive to obtain and fail to generalize to zero-day attacks. There is no widely deployed, unsupervised WAF capable of detecting **structurally anomalous** HTTP requests without prior exposure to specific attack signatures.

**SIH Problem ID 25172** asks for an intelligent WAF solution that can protect web applications from evolving, previously unseen threats.

---

## 🎯 Objectives

- Design and train an unsupervised Transformer autoencoder on benign HTTP traffic only
- Implement real-time anomaly scoring via reconstruction error
- Build a reverse-proxy WAF that blocks requests exceeding a calibrated anomaly threshold
- Integrate MITRE ATT&CK technique classification for blocked requests
- Provide a live monitoring dashboard with attack visualizations
- Achieve zero false positives on normal traffic with high detection rate on attack traffic

---

## ✨ Key Features

- **Zero-shot attack detection** — detects unseen attack patterns never seen during training
- **Unsupervised learning** — no labeled attack data required
- **10,000× score separation** between benign and malicious traffic
- **Real-time reverse proxy** — sits between client and server, blocking live threats
- **MITRE ATT&CK tagging** — maps blocked requests to known attack techniques
- **Live React dashboard** — deployed on Vercel with attack logs, stats, and visualizations
- **AI Security Assistant** — Gemini-powered chat for WAF queries and analysis
- **89% block rate**, 0% false positives on demo attack set

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| 🌐 Live Demo | [404-anomaly-not-found.vercel.app](https://404-anomaly-not-found.vercel.app/)
| 📦 Repository | [github.com/RishitLaddha/404AnomalyNotFound](https://github.com/RishitLaddha/404AnomalyNotFound) |