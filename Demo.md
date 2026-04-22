## 🎥 Full Project Demo Video

> _Add your demo video link here_

| Resource | Link |
|----------|------|
| 📹 Full Demo Video | [Watch on Google Drive](https://drive.google.com/file/d/1OdOjyq1AMvfC-mlNQgACC1I2fkFxOEyu/view?usp=sharing) |
| 🌐 Live Dashboard | [404-anomaly-not-found.vercel.app](https://404-anomaly-not-found.vercel.app/) |
| 📦 Repository | [github.com/RishitLaddha/404AnomalyNotFound](https://github.com/RishitLaddha/404AnomalyNotFound) |

---

## 🎓 Mid-Semester Evaluation Demos

These were submitted as part of the mid-semester evaluation — demonstrating the AI assistant in live offensive security scenarios before the full WAF pipeline was complete.

| Exercise | Link |
|----------|------|
| 🚩 Web CTF — RamadanCTF challenge | [Watch on Google Drive](https://drive.google.com/file/d/1LhToW1X4DoJMRezhrJa-c-8nH_E6W-g/view?usp=share_link) |
| 💻 HackTheBox — Machine "Code" | [Watch on Google Drive](https://drive.google.com/file/d/1pJ0JHCokHbTdfUpVGRwUVV6panFhQ7MO/view?usp=share_link) |


---

## 🧪 What the Demo Shows

**1. Live WAF in action**
Three terminals running simultaneously — `target_app.py` on port 8080, `waf_proxy.py` on port 8000, and the ngrok tunnel for the AI assistant. Attack tools fired from Kali Linux Docker.

**2. sqlmap — zero vulns through WAF**
sqlmap extracts the database schema from port 8080 in seconds. Against port 8000, every injection payload is blocked — sqlmap reports no vulnerabilities found.

**3. nikto — timed out**
nikto completes its scan against port 8080 in 64 seconds, finding 9 vulnerabilities and leaking server version. Against port 8000, it times out — WAF blocks the probes and obfuscates server identity.

**4. dirb + gobuster — path traversal blocked**
Directory brute-force tools discover hidden endpoints on port 8080. Against port 8000, the abnormal path patterns trigger high reconstruction error and get blocked.

**5. AI Security Assistant**
Natural language commands in the dashboard chat trigger real attack tools via ngrok → Kali Docker. The assistant then compares tool output against WAF logs and explains WAF performance in plain English.

**6. 10,000× score separation**
Benign requests score ~0.000002. Attack payloads score ~1.5–2.0. The gap is what makes zero false positives possible.