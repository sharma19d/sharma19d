<h1 align="center">Vinay Sharma</h1>
<p align="center"><b>Security Researcher | Engineer</b><br/>Application Security &middot; Vulnerability Research &middot; AI-Driven Defence</p>

<p align="center">
  <a href="https://sharmavinay.me"><img src="https://img.shields.io/badge/Portfolio-sharmavinay.me-111111?style=flat-square" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/vinay19d/"><img src="https://img.shields.io/badge/LinkedIn-vinay19d-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://medium.com/@Charon19d"><img src="https://img.shields.io/badge/Medium-Charon19d-000000?style=flat-square&logo=medium&logoColor=white" alt="Medium"/></a>
  <a href="https://tryhackme.com/p/CHARON19D"><img src="https://img.shields.io/badge/TryHackMe-CHARON19D-212C42?style=flat-square&logo=tryhackme&logoColor=white" alt="TryHackMe"/></a>
  <a href="mailto:vinayyssharma17@gmail.com"><img src="https://img.shields.io/badge/Email-vinayyssharma17%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

Computer Science engineering student (B.Tech, Pimpri Chinchwad University, CGPA 9.0+) and security researcher. I find vulnerabilities in real production systems, disclose them responsibly, and build AI-powered tools that detect attacks before they finish.

- **2 assigned CVEs** affecting **150+ colleges and universities**
- **Hall of Fame / acknowledgements** from NASA, WHO, Harvard University, NFL, Mercedes-Benz, LG, Adidas, University of Leiden and Eduplus
- **Top 5% CTF player on TryHackMe** and **top 1% on Hackviser**
- **Winner of 3 hackathons**
- Hands-on across web, API, network and IoT security, grounded in OWASP Top 10 and the secure SDLC

## Featured projects

| Project | What it demonstrates |
|---|---|
| [SENTINEL](https://github.com/sharma19d/SENTINAL) | Built a local IoT monitoring system with a FastAPI backend, a live React dashboard, and a documented evaluation. |
| [Destroyer](https://github.com/sharma19d/DESTROYER3) | Built an asynchronous data-erasure tool with a CLI, REST API, and verifiable PDF reports. |
| [DDoS Classification](https://github.com/sharma19d/DDos_Classification_2024) | Evaluated and compared models for detecting low- and high-rate DDoS traffic. |

## Vulnerability Research

| CVE | Target | Class | Impact |
|---|---|---|---|
| [**CVE-2025-61148**](https://github.com/sharma19d/CVE-2025-61148) | EduplusCampus Student Payment API (`/student/get-receipt`) | IDOR | Any student could pull any other student's payment receipts by changing `rec_no`. Critical; 150+ institutions affected. |
| [**CVE-2026-35678**](https://github.com/sharma19d/CVE-2026-35678) | Eduplus Student ERP learner portal (exam form endpoint) | Universal IDOR | Any authenticated student could retrieve other students' personal and financial data by manipulating form identifiers. |

Both were reported through coordinated disclosure with the vendor.

## Projects

**[SENTINEL Foresight](https://github.com/sharma19d/sentinel-foresight)** &mdash; World model for predictive cyber defence (SIH 2026, PS 26153)
Instead of classifying each flow in isolation, it learns the network's state-transition dynamics and rolls them forward to forecast attacker progression before the kill chain completes. Transformer/LSTM world model trained on 4M flows from CIC-IDS-2018 with temporal hold-out validation; **24.7% lower next-state error than a persistence baseline** and **AUC 0.876** on infiltration detection. Includes integrated-gradients explainability, PCAP ingest, an out-of-distribution guard and a Streamlit demo.
`Python` `PyTorch` `Transformers` `LSTM` `Streamlit` `Scapy`

**[SENTINEL](https://github.com/sharma19d/SENTINAL)** &mdash; Multi-agent AI IoT security appliance (Jan 2026 &ndash; present)
A 7-layer, multi-agent security appliance for smart-home networks that runs fully on a Raspberry Pi 5 with no cloud dependency. Packet inspection, device fingerprinting and LSTM behavioural analysis detect recon, brute-force, botnet and infiltration activity; a local LLM (Gemma) classifies threats against MITRE ATT&CK, Cowrie/OpenCanary honeypots deceive attackers, and eBPF/nftables quarantine compromised devices automatically.
`Python` `LangGraph` `Gemma` `FastAPI` `React` `Vite` `nftables` `Docker` `Redis`

**[Destroyer](https://github.com/sharma19d/DESTROYER3)** &mdash; Secure data wiping for IT asset recycling (Aug 2025 &ndash; Jan 2026)
Cross-platform data-destruction tool with a REST API, interactive CLI and asynchronous wipe engine supporting multiple erasure standards on Windows and Linux. Generates auditable PDF certificates with QR codes and embedded SHA-256 log hashes for tamper-proof verification.
`Python` `Flask` `ReportLab`

**DDoS Detection & Network Security Tool** &mdash; Deep learning + explainable AI (Jun &ndash; Oct 2024)
Hybrid framework (Logistic Regression, Random Forest, Neural Networks, Genetic Algorithms) detecting low- and high-rate DDoS attacks in Software-Defined Networks. **99.35% real-time accuracy** on the LR-HR DDoS 2024 dataset, validated with precision, recall, F1 and ROC-AUC.
`Deep Learning` `Explainable AI` `SDN`

**Hybrid EMP-Cyber Warfare** &mdash; Hardware + RF attack research (Apr &ndash; May 2024)
Built a 100kV Marx generator with a helical coil for EMP induction testing on IoT devices, combined with a cyber layer of deauth attacks, rogue access points and WPA2 cracking.
`Hardware Design` `RF Attacks` `Hashcat`

## Experience

**Full Stack Developer Intern** &mdash; Fiinny (Remote) &middot; May 2026 &ndash; present
Built REST APIs, backend services and frontend features for a production platform with OWASP Top 10 mitigations; hardened deployments, fixed cross-stack issues, and shipped Flutter apps with encrypted storage alongside the founding team.

**Penetration Testing Intern** &mdash; Shadowfox Security (Remote) &middot; Mar &ndash; Apr 2024
Web application penetration testing and Wi-Fi security assessments; exploited and documented SQL injection and XSS findings.

## Skills

| Area | |
|---|---|
| **Application Security** | OWASP Top 10, secure code review, SAST/DAST, threat modeling (STRIDE), CVSS scoring, API security, responsible disclosure |
| **Offensive** | Web/API/network/IoT pentesting, VAPT, bug bounty, Wi-Fi and RF attacks |
| **Tools** | Burp Suite, OWASP ZAP, Nmap, Metasploit, Wireshark, Nessus, Kali Linux, Postman |
| **Infrastructure & DevSecOps** | Linux, Windows, Docker, Redis, SQLite, CI/CD security, eBPF/nftables, MITRE ATT&CK |
| **AI for Security** | Agentic AI workflows (LangGraph), local LLMs, LSTM/Transformer models, explainable AI |
| **Languages & Frameworks** | Python, Bash, JavaScript, SQL, C/C++, FastAPI, Flask, Next.js, Flutter |

## Certifications

- APIsec Certified Practitioner &mdash; APIsec University
- Certified Network Security Practitioner (CNSP) &mdash; The SecOps Group
- Certified Web Security Expert &mdash; Hackviser
- Certified Associate Penetration Tester &mdash; Hackviser
- Offensive Penetration Testing &mdash; Cybrary
- Google Cybersecurity Specialization &mdash; Coursera
- Master Cybersecurity Management &mdash; LinkedIn Learning

## CTF & Hands-on Practice

- **TryHackMe** &mdash; Top 5% globally ([CHARON19D](https://tryhackme.com/p/CHARON19D))
- **Hackviser** &mdash; Top 1% globally

<p>
  <a href="https://tryhackme.com/p/CHARON19D"><img src="https://tryhackme-badges.s3.amazonaws.com/CHARON19D.png" alt="TryHackMe badge"/></a>
</p>

## Write-ups

Bug bounty and security write-ups on [Medium](https://medium.com/@Charon19d):

- [New Web Feature Gone Wrong: SQL Injection](https://medium.com/@Charon19d/new-web-feature-gone-wrong-sql-injection-3fcd07ff65f2) &middot; Dec 2025
- [NASA Hall of Fame: How I Got It](https://medium.com/@Charon19d/nasa-hof-how-did-i-got-this-6bec416a51da) &middot; Dec 2025
- [Have You Ever Hacked a Library System?](https://medium.com/@Charon19d/have-you-ever-hacked-library-system-610b34cd3797) &middot; Oct 2025
- [How I Hacked All Universities in My City](https://medium.com/@Charon19d/how-i-hacked-all-universities-in-my-city-d6b8e320455c) &middot; Sep 2025
- [You Should Know About This Bug: XMLRPC in WordPress](https://medium.com/@Charon19d/you-should-know-about-this-bug-xmlrpc-wordpress-4604e29a8908) &middot; May 2025
- [Balancing Cybersecurity Studies with College Life](https://medium.com/@Charon19d/balancing-cybersecurity-studies-with-college-life-2f4c0065f24a) &middot; Jan 2025
- [How I Am Starting My Bug Hunting](https://medium.com/@Charon19d/how-i-am-starting-my-bug-hunting-7a727e3dfb74) &middot; Jan 2025

Also: YouTube videos on Android application pentesting (ADB, static and dynamic analysis), and [Charon_notes](https://github.com/sharma19d/Charon_notes), notes for security students.
