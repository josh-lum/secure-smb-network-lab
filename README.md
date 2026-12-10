# Securing a Small Business Network: A Hands-On Security Lab

A segmented small-business network, built on one laptop, that I harden, scan, attack, and monitor end to end. I use it to practice both sides of security and to apply what I'm studying for the CompTIA Security+ (SY0-701) exam.

**Status:** Phases 1–2 complete, Phase 3 in progress.

![Network diagram](screenshots/Network-diagram.png)

## Overview

**Scenario:** a ~20-person company with a public-facing web server, internal Windows systems, and no dedicated security team. The job: build the network, secure it, prove the security works, and document every step with before/after evidence.

The lab is split into three isolated zones behind one firewall, so an attacker who reaches the public server still can't reach the internal network:

- **LAN** (10.0.10.0/24) — internal systems and monitoring
- **DMZ** (10.0.20.0/24) — the public web server (screened subnet)
- **Attacker** (10.0.30.0/24) — an isolated zone for offensive testing

**Host:** Framework 16 laptop, Ubuntu, KVM / virt-manager. All zones are isolated from my real network.

## Lab environment

| Component | Role | Zone | OS |
|---|---|---|---|
| Firewall | Routes and filters between all zones | — | OPNsense 26.7 |
| winserver | Windows server / LAN admin workstation (Active Directory planned) | LAN | Windows Server 2025 |
| wazuh | SIEM: log collection, detection, alerting | LAN | Ubuntu Server |
| ubuntu-web | Public web server (Apache + DVWA) | DMZ | Ubuntu Server 26.04 |
| kali-attacker | Offensive testing | Attacker | Kali Linux 2026.3 |

## Project phases

- [x] **Phase 1 — Build.** Zones, segmentation, firewall rules, first attack/block tests ([write-up](docs/phase1-build.md))
- [x] **Phase 2 — Harden.** Baselines, host and firewall hardening, before/after measurements ([write-up](docs/phase2-harden.md))
- [ ] **Phase 3 — Vulnerability management.** Scan, prioritize, remediate, rescan ([write-up](docs/phase3-vuln-mgmt.md))
- [ ] **Phase 4 — Attack and detect.** Controlled attacks from Kali, detection in Wazuh ([write-up](docs/phase4-attack-detect.md))
- [ ] **Phase 5 — Incident response.** One incident handled end to end, full report ([write-up](docs/phase5-incident-response.md))
- [ ] **Phase 6 — Governance and risk.** Risk register, policies, control mapping ([write-up](docs/phase6-governance.md))

## Key findings so far

- **Hardening is measurable.** The web server's Lynis hardening index rose from **56 to 75** with zero warnings, and its pending updates went from 198 to 0.
- **Segmentation holds.** The LAN's original allow-all rule was replaced with explicit rules and a logged default deny. A retest from the attacker zone shows only ports 80 and 443 open on the web server, with the internal network fully filtered.
- **Less information leaked.** The web server's banner went from `Apache 2.4.66 (Ubuntu)` (exact version and OS) to just `Apache`, so a scanner learns less.
- **Stronger authentication.** SSH moved to key-only login with root disabled; password logins are refused. The Windows password policy went from a 0-character minimum to 12, with account lockout after 5 attempts.

*(Phases 3–6 findings added as each phase completes.)*

## Skills demonstrated

Network segmentation, firewall configuration, system hardening (CIS-aligned), vulnerability management, SIEM monitoring and alerting, attack detection, incident response, and risk assessment.

**CompTIA Security+ (SY0-701) objectives practiced:** 1.2, 2.4, 2.5, 3.2, 4.1, 4.3, 4.4, 4.5, 4.6, 4.8, 4.9, 5.1, 5.2

## Tools used

KVM / virt-manager, OPNsense, Windows Server, Ubuntu Server, Kali Linux, Nmap, Nessus Essentials, Lynis, fail2ban, auditd, Wazuh, DVWA.

## Repository structure

```
docs/          Per-phase write-ups (build, harden, scan, attack/detect, IR, governance)
screenshots/   Evidence for each step
```

## Disclaimer

All testing was performed in an isolated lab, against systems I built and own. No real credentials, public IP addresses, or personal data appear in this repository.
