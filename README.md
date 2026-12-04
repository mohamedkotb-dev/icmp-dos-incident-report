# 🛡️ ICMP Flood (DoS) Incident Report — NIST CSF Analysis

> **A scenario-based incident response case study.** A two-hour network outage, one misconfigured firewall, and a five-step plan to make sure it never happens again.

![Type](https://img.shields.io/badge/Attack-ICMP%20Ping%20Flood%20(DoS)-red)
![Framework](https://img.shields.io/badge/Framework-NIST%20CSF-blue)
![Role](https://img.shields.io/badge/Role-Cybersecurity%20Analyst-green)
![Type](https://img.shields.io/badge/Case%20Study-Scenario--based-lightgrey)

> 📌 **Note:** This is a training scenario from the Google Cybersecurity Certificate (Course 3: *Connect and Protect: Networks and Network Security*). The company and the incident are fictional. The analysis, the NIST CSF mapping and the recommendations are my own work.

---

## 📖 The Story

**9:00 AM.** A small multimedia company — web design, graphic design and social media marketing for small businesses — starts a normal workday. Designers are uploading files, account managers are on client calls, everything runs on the internal network.

**Then it all stops.**

Shared drives stop opening. Internal tools freeze. Nobody can reach any network resource. Nothing is "broken" on any single machine — the **network itself** has stopped answering.

Behind the scenes, an attacker had found a door left open: a **firewall with no strict rules**. Through it, they sent a flood of **ICMP ping requests** — thousands of tiny "are you there?" messages every second. The network kept trying to answer every one of them, until it had no capacity left for real work.

That's a **Denial of Service (DoS)** attack. No data stolen, no malware — just a business that cannot work.

⏱️ **Impact: ~2 hours of full internal network downtime.**

---

## 🧠 The Problem in One Picture

```mermaid
flowchart LR
    A[👤 Attacker] -- "ICMP ping flood<br/>(possibly spoofed IPs)" --> B[🔥 Firewall<br/>no strict rules]
    B --> C[🌐 Internal Network]
    C -. "overwhelmed" .-> D[💻 Workstations]
    C -. "overwhelmed" .-> E[🗂️ Shared resources]
    C -. "overwhelmed" .-> F[📡 Network services]
    style B fill:#ffcccc,stroke:#cc0000
    style C fill:#fff3cd,stroke:#cc9900
```

**Root cause:** the firewall wasn't configured to limit or verify incoming ICMP traffic, so the attacker could consume all available network capacity.

---

## 🚨 The Response — How We Got the Network Back

| Step | Action | Why |
|------|--------|-----|
| 1 | **Blocked incoming ICMP packets** | Stop the flood at the door |
| 2 | **Took non-critical services offline** | Free up capacity for what matters |
| 3 | **Restored critical services first** | Get the business working again |
| 4 | **Investigated firewall logs and traffic** | Find out *how* it got in |
| 5 | **Found the root cause** | Unconfigured firewall → open to ICMP flood |

The immediate fire was out. But a good analyst doesn't stop there — the real question is: **how do we make sure this never happens again?**

---

## 🔧 The Fix — Four Security Controls

| Control | What it does |
|---------|--------------|
| 🔥 **ICMP rate-limiting rule** (firewall) | Caps how many ICMP packets can enter per second — a flood can no longer saturate the network |
| 🔍 **Source IP address verification** (firewall) | Checks incoming packets for spoofed source addresses and drops fake ones |
| 📊 **Network monitoring software** | Watches traffic continuously and flags abnormal patterns, like sudden ICMP spikes |
| 🚧 **IDS/IPS system** | Detects and filters ICMP traffic with suspicious characteristics |

---

## 🧭 Full Analysis with the NIST Cybersecurity Framework

The core of this project: turning one incident into a **long-term security plan** using the five NIST CSF functions.

| Function | Focus | Key points from my analysis |
|----------|-------|-----------------------------|
| **Identify** | What happened? | ICMP ping flood (DoS), entry via unconfigured firewall, ~2 hours of full network disruption |
| **Protect** | Prevent a repeat | ICMP rate-limiting, source IP verification, firewall hardening, updated policies and procedures |
| **Detect** | Catch it faster | Network monitoring, IDS/IPS alerts and log review for excessive simultaneous pings |
| **Respond** | Contain and learn | Block malicious sources, take non-essential services offline, analyze logs, keep leadership informed, update the incident response plan |
| **Recover** | Back to normal | Restore critical services first, bring the rest back after verifying stability, rely on periodic backups, apply lessons learned |

📄 **Read the full report:** [`ICMP-DoS-Incident-Report.pdf`](./ICMP-DoS-Incident-Report.pdf) (also available as [`.docx`](./ICMP-DoS-Incident-Report.docx))

---

## 💡 Key Lessons

1. **A firewall that isn't configured is barely a firewall.** The whole incident started with one missing rule.
2. **Availability is part of security.** The CIA triad isn't only about secrets — a network nobody can use has failed too.
3. **Response and prevention are different jobs.** Blocking ICMP stopped the attack; rate limiting, verification and monitoring stop the *next* one.
4. **Prioritize recovery.** Bringing critical services back first keeps the business alive while the rest is verified.

---

## 🛠️ Skills Demonstrated

- Incident analysis and report writing
- Applying the **NIST Cybersecurity Framework** (Identify, Protect, Detect, Respond, Recover)
- Understanding of **ICMP**, **DoS attacks** and **IP spoofing**
- Firewall rules, **IDS/IPS** and network monitoring concepts
- Clear communication of technical incidents to non-technical stakeholders

---

## 📂 Repository Contents

```
📁 icmp-dos-incident-report
├── README.md                          ← you are here
├── ICMP-DoS-Incident-Report.pdf       ← full report (preview on GitHub)
└── ICMP-DoS-Incident-Report.docx      ← editable version
```

---

## 👤 Author

**Mohamed Kotb** — aspiring IT Support / Cybersecurity professional
🔗 [LinkedIn](https://linkedin.com/in/mohamed-kotb-a13607444) · 💻 [GitHub](https://github.com/mohamedkotb-dev)

*Built as part of the Google Cybersecurity Certificate.*
