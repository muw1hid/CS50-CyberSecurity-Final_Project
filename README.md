# Cisco Expressway (`CVE-2026-76466`): "WOMBAT" Attack

> **CS50 Cybersecurity Final Project** by **Solyman** (`muw1hid`) — Technical analysis of the WOMBAT intrusion chain against clustered Cisco Expressway deployments (`CVE-2026-76466`), forensic investigation, and network segmentation.

[![Watch the presentation walkthrough](https://img.youtube.com/vi/[YOUR_VIDEO_ID]/hqdefault.jpg)](https://youtu.be/[YOUR_VIDEO_ID])

[▶ Watch the full presentation on YouTube](https://youtu.be/[YOUR_VIDEO_ID])

---

## Video Chapters (Slide-by-Slide)

* `00:00` — **Slide 1 (Title):** Introduces presenter (`Solyman`, `muw1hid`), date, and CS50 Cybersecurity final project.
* `[MM:SS]` — **Slide 2 (Architecture):** Explains Expressway remote access without VPN and Edge (DMZ) vs. Core (LAN) across firewalls.
* `[MM:SS]` — **Slide 3 (Timeline):** Covers key dates—Oct 21 (patch/disclosure), Nov 5 (public GitHub PoC), and Nov 18 (first in-the-wild attack).
* `[MM:SS]` — **Slide 4 (Overview):** Highlights `CVE-2026-76466` (CVSS 9.8 critical), `CWE-798`, TLS/auth gaps, and unauthenticated root RCE.
* `[MM:SS]` — **Slide 5 (Digital Chain):** Outlines the analytical chain from definitions and causes to forensics, impact, and mitigations.
* `[MM:SS]` — **Slide 6 (RCE & Chain):** Defines RCE and summarizes the WOMBAT intrusion chain (CS50 Week 3 tie-in).
* `[MM:SS]` — **Slide 7 (Causes & Vulns):** Covers `CWE-798` (`wombat` cookie), weak client TLS checks on `TCP/4371–4372`, exposure, and unpatched releases (`X15.5.3`, `X14` or earlier).
* `[MM:SS]` — **Slide 8 (Attack Flow):** Shows `TCP/4371–4372`, `wombat@127.0.0.1`, root RPC, and Edge-to-Core lateral movement.
* `[MM:SS]` — **Slide 9 (Damages):** Details `/mnt/harddisk` Python scripts (`{0-9}{4}[a-zA-Z]?/*.py`) targeting SMB, SQL Server, WinRM, and GitLab.
* `[MM:SS]` — **Slide 10 (Forensics):** Covers NetFlow/firewall (`TCP/4371–4372`, `18.130.47[.]116`, `66.179.31[.]32`), `erlang.log`, and `/mnt/harddisk` artifacts.
* `[MM:SS]` — **Slide 11 (Mitigations):** Lists host isolation, credential rotation, blocking pivot paths/IPs, `TCP/4371–4372` hardening, patching, and node rebuilds.
* `[MM:SS]` — **Slide 12 (Advice):** Covers access/privilege audits, DMZ/LAN/server segmentation, patching (`X15.5.20+` / migrating off `X14`), and zero-trust vigilance.
* `[MM:SS]` — **Slide 13 (Sources):** Wraps up with references (Cisco advisory, MITRE/NVD, The Hacker News, CS50).

---

## Technical Summary

### 1. Root Cause & Intrusion Chain
* **Vulnerabilities:** Hardcoded Erlang cluster cookie (`"wombat"`, `CWE-798`) combined with insufficient TLS client certificate validation on cluster ports `TCP/4371–4372`.
* **Attack Path:** Unauthenticated remote attackers reach exposed Expressway-Edge (DMZ) cluster ports, authenticate via `wombat@127.0.0.1`, execute root RPC commands, and pivot laterally to Expressway-Core (internal LAN) and internal servers.
* **Post-Exploitation Impact:** Staged Python scripts under `/mnt/harddisk/{0-9}{4}[a-zA-Z]?/*.py` probe and exfiltrate data/credentials from **SMB**, **SQL Server**, **WinRM**, and **GitLab**.

### 2. Forensic Indicators (IoCs)
* **Network / NetFlow:** Unexpected inbound traffic on `TCP/4371–4372` from suspicious external IPs (`18.130.47[.]116`, `66.179.31[.]32`).
* **Host & Erlang Logs:** Rogue node registration events (`node@host`, `wombat@127.0.0.1`) in `erlang.log` and unauthorized Python scripts in `/mnt/harddisk/`.

### 3. Containment, Segmentation & Remediation
* **Immediate Containment:** Isolate breached nodes, revoke/rotate exposed tokens and credentials (GitLab, SQL Server, AD/Windows, cluster secrets), and block east-west pivot paths.
* **Network Segmentation:** Strictly isolate DMZ (Expressway-Edge), internal LAN (Expressway-Core), and internal servers via firewall rules and VLANs; restrict `TCP/4371–4372` to authorized cluster peers only.
* **Patching & Recovery:** Upgrade Expressway `X15.5.3` or earlier to **`X15.5.20+`**, migrate off **`X14` or earlier**, and reimage compromised appliances from trusted builds.

---

## References
* Cisco Security Advisory — *Cisco Expressway Series Erlang Cookie Remote Code Execution Vulnerability (`CVE-2026-76466`)*
* MITRE & NVD — *`CWE-798` (Use of Hard-coded Credentials) & CVSS v3.1 Severity Assessment*
* The Hacker News (`thehackernews.com`) — *Wombat Campaign Analysis & Forensic IoCs*
* Harvard CS50 — *CS50's Introduction to Cybersecurity*
* Others,..etc.
