# Penetration Testing Lab — Simulated E‑Commerce

## 📌 Overview
This lab documents reconnaissance, vulnerability assessment, exploitation, and remediation on a **simulated e‑commerce application** in an isolated environment.

> **Legal & Ethical Notice:** Perform testing **only** in labs you own or have explicit permission to test. This repo is strictly for educational and portfolio use.

## 🛠 Tools & Stack
- Kali Linux, Burp Suite, OWASP ZAP, Nmap, Metasploit, Nikto, Dirb/Gobuster, Wireshark
- Target: Self‑hosted DVWA/WAVSEP/OWASP Juice Shop (choose any)

## 🚀 Methodology (PTES-lite)
1. **Recon & Mapping** → Nmap, directory brute‑force, tech fingerprinting
2. **Vuln Discovery** → ZAP/Burp scans, manual testing (auth, sessions, inputs)
3. **Exploitation (Demo)** → Parameter tampering, SQLi, XSS, IDOR (in lab)
4. **Post‑Exploitation (Lab)** → Proof‑of‑concept only, no real data
5. **Reporting & Remediation** → CVSS scoring, prioritized fixes

## 📁 Repository Structure
```
Penetration-Testing-Lab/
├── reports/
│   ├── findings_template.md
│   └── remediation_checklist.md
├── scans/                  # nmap/*.xml, zap/*.html (exported)
├── screenshots/            # evidence images (PNG)
├── scripts/                # helper scripts (e.g., parameter fuzzers)
└── README.md
```

## 🧪 Targets to Demonstrate
- **SQL Injection:** login or search parameter
- **Stored/Reflected XSS:** comment/review fields
- **Broken Auth/Session:** weak session handling
- **IDOR:** object access without proper checks

## ✅ Deliverables
- Triage table (ID, vuln, severity, evidence, fix)
- Repro steps with screenshots
- Fix recommendations: input validation, prepared statements, WAF rules, least privilege
