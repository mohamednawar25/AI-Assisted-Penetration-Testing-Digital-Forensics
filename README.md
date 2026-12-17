# AI-Assisted Penetration Testing & Digital Forensics (WhiteHats)

An end-to-end cybersecurity lab simulating a phased AI-driven attack against a Debian 13 server, followed by full **SIEM log analysis**, **disk forensics**, and **memory forensics**.  
*Course Project: Digital Forensics and Incident Response (CCS2201) — Arab Academy for Science and Technology and Maritime Transport (AAST)*[cite: 1]

---

## Project Architecture & Workflow

The lab runs inside an isolated virtual network with three machines:
1. **Attacker:** Kali Linux VM running **Claude Desktop** connected to a Dockerized **Zebbern-MCP** server (`kali-tools`)[cite: 2, 3, 10, 11, 12].
2. **Target:** Debian 13 Server running an Apache web server, SSH, a Flask/Werkzeug API (port `5000`), and **Splunk Universal Forwarder**[cite: 4, 13, 15, 22].
3. **Analysis Host:** Windows 10 VM hosting **Splunk Enterprise**, **QEMU**, **Autopsy**, and **Volatility 3**[cite: 3, 14, 18, 19, 36].

### Four Phases
* **Phase 1 — Lab Setup:** Configured virtual machines, Dockerized MCP server on Kali, Claude Desktop integration, and log forwarding (`auth.log`, `syslog`, Apache access/error logs) to Splunk Enterprise[cite: 2, 10, 11, 17].
* **Phase 2 — AI-Driven Attack Simulation:** Executed structured reconnaissance, vulnerability scanning, API parameter fuzzing (`POST /api/exec`), tunneling/pivoting (Chisel SOCKS5, SSH tunneling, ProxyChains/Socat), and privilege escalation to root[cite: 21, 24, 25, 26, 28, 29].
* **Phase 3 — SIEM Log Analysis (Splunk):** Queried 480K+ ingested events using SPL and regex field extraction to expose attacker IPs, detect port scanning, brute-force SSH attempts, API fuzzing, SQL keyword probing, and unauthorized root SSH login via an injected `authorized_keys` backdoor[cite: 30, 32, 33, 34, 35].
* **Phase 4 — Disk & Memory Forensics:** Converted VMware snapshots (`.vmdk` → `.raw`) with `qemu-img`, verified SHA-256 integrity, analyzed suspicious artifacts in **Autopsy**, and extracted process/network/bash/malware artifacts (`pslist`, `pstree`, `sockstat`, `bash`, `malfind`) using **Volatility 3**[cite: 36, 37, 38, 41].

---

## Tools & Technologies
* **Offensive & AI Integration:** Kali Linux, Claude Desktop, Docker, Zebbern-MCP, Nmap, Gobuster, ffuf, Chisel, NetExec, ProxyChains/Socat[cite: 10, 11, 21, 26, 27]
* **Blue Team / SIEM:** Splunk Enterprise, Splunk Universal Forwarder, SPL[cite: 14, 15, 30]
* **Digital Forensics:** VMware Workstation, QEMU (`qemu-img`), Autopsy, Volatility 3[cite: 3, 36, 37, 40]

---

## Key Findings (Summary)
* **Critical:** Unauthenticated Remote Code Execution (RCE) on `POST /api/exec` and `POST /api/command`[cite: 29].
* **Critical:** `NOPASSWD: ALL` sudo misconfiguration allowing instant root escalation[cite: 29].
* **High:** Persistent SSH backdoor installed via writable `/root/.ssh/authorized_keys`[cite: 29].

---

## Team & Roles
* **Mohamed Nawar** — Splunk & SIEM Log Analysis[cite: 2]
* **Nadeem Hany** — Virtual Environment Setup[cite: 2]
* **Omar Tarek** — Attack Execution via Claude on Kali Linux[cite: 2]
* **Ahmed Mohamed Galal** — Disk & Memory Forensics[cite: 2]
* **Youssef Ahmed** — Documentation & Phase Coordination[cite: 2]

> **Disclaimer:** All testing was performed strictly inside an isolated, authorized virtual lab environment for educational purposes[cite: 21].
