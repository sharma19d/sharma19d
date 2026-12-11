# Vinay Sharma

**I find security flaws and build software that prevents them.**

Final-year Computer Science student at Pimpri Chinchwad University. I work on web and API security, and I build production web and mobile software at Fiinny.

[Portfolio](https://sharmavinay.me) · [LinkedIn](https://linkedin.com/in/vinay19d/) · [Writing](https://medium.com/@Charon19d) · [Email](mailto:vinayyssharma17@gmail.com)

## Security disclosure ledger

Public records of vulnerabilities I reported and changes maintainers made.

| Record | What changed |
| :-- | :-- |
| **01 · EduplusCampus** · [CVE-2025-61148](https://nvd.nist.gov/vuln/detail/CVE-2025-61148) | Documented an access-control flaw involving student payment records. The finding is recorded in the public CVE database. |
| **02 · Postiz** · [CVE-2026-141297](https://www.cve.org/CVERecord?id=CVE-2026-141297) | Credited as reporter for an AI image usage-limit flaw, fixed in Postiz v2.26.1. |
| **03 · Postiz** · [PSA-2026-2YC50K](https://gadvisory.org/advisories/PSA-2026-2YC50K) | Credited as one of the reporters for a notification security flaw, fixed in Postiz v2.25.2. |
| **04 · Icinga 2** · [GHSA-9w4q-6jhp-jx83](https://github.com/Icinga/icinga2/security/advisories/GHSA-9w4q-6jhp-jx83) | Independently reported that the API disclosed information about objects a user wasn’t allowed to view. The published advisory credits me as a reporter. |
| **05 · Kimai** · [Release 2.70.0](https://github.com/kimai/kimai/releases/tag/2.70.0) | Maintainers credited me for two fixes: protecting internal account preferences and enforcing required password changes for remembered sessions. |
| **06 · Stalwart** · [Release v1.2.4](https://github.com/stalwartlabs/stalwart/releases/tag/v1.2.4) | Credited for reporting a security issue in the live mail delivery test, fixed in v1.2.4. |

Also credited: [OpenMAIC security advisory](https://github.com/THU-MAIC/OpenMAIC/security/advisories/GHSA-6c52-8h4v-5xvg) · [InvoicePlane security fixes](https://github.com/InvoicePlane/InvoicePlane/blob/develop/.github/CHANGELOG.md)

**Public recognition:** [Arçelik Global 2026 Vulnerability Disclosure Hall of Fame](https://www.arcelikglobal.com/en/vulnerability-disclosure-hall-of-fame/2026-vulnerability-disclosure-hall-of-fame/) · [Utrecht University Responsible Disclosure Hall of Fame](https://www.uu.nl/organisatie/it/hall-of-fame-verantwoorde-openbaarmaking)

## Featured projects

| Project | What I built |
| :-- | :-- |
| **[SENTINEL](https://github.com/sharma19d/SENTINAL)** | Local IoT monitoring with device discovery, anomaly detection, and a live dashboard. [See the evaluation](https://github.com/sharma19d/SENTINAL#research--evaluation). |
| **[Destroyer](https://github.com/sharma19d/DESTROYER3)** | Cross-platform secure erasure with an asynchronous engine, CLI, REST API, and verifiable PDF reports. |
| **[DDoS Classification](https://github.com/sharma19d/DDos_Classification_2024)** | Compared models for detecting low- and high-rate DDoS traffic. |

Selected recognition: NASA, WHO, Harvard University, NFL, Mercedes-Benz, LG, Adidas, University of Leiden, and Eduplus.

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

**Hardware Resilience Study** (Apr to May 2024)
Explored how IoT devices respond to electrical and radio-frequency interference in a lab setting.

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
