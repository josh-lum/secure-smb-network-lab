# Securing a Small Business Network: A Hands-On Security Lab

A segmented small-business network, built on one laptop, that I took through the full security lifecycle: build, harden, scan, attack and detect, respond to an incident, and govern. I built it to practice both sides of security and to apply what I'm studying for the CompTIA Security+ (SY0-701) exam.

**Status:** All six phases complete.

![Network diagram after Phase 5](screenshots/Network-diagram-phase5.png)

*The lab after the incident response in Phase 5. The [earlier diagram](screenshots/Network-diagram.png) shows it through Phase 4.*

## Overview

**Scenario:** a ~20-person company with a public-facing web server, internal Windows systems, and no dedicated security team. The job: build the network, secure it, prove the security works, handle an incident when it doesn't, and turn the results into decisions the owner can make, documenting every step with before/after evidence.

The lab is split into three isolated zones behind one firewall, so an attacker who reaches the public server still can't reach the internal network:

- **LAN** (10.0.10.0/24): internal systems and monitoring
- **DMZ** (10.0.20.0/24): the public web server (screened subnet)
- **Attacker** (10.0.30.0/24): an isolated zone for offensive testing

**Host:** Framework 16 laptop, Ubuntu, KVM / virt-manager. All zones are isolated from my real network.

## Lab environment

| Component | Role | Zone | Address | OS |
|---|---|---|---|---|
| opnsense | Routes and filters between all zones | All | 10.0.10.1 / 10.0.20.1 / 10.0.30.1 | OPNsense 26.7 |
| winserver-dc | LAN admin workstation, Nessus scanner | LAN | 10.0.10.250 | Windows Server 2025 |
| wazuh | SIEM: log collection, detection, alerting | LAN | 10.0.10.251 | Ubuntu Server 26.04, Wazuh 4.14 |
| ubuntu-web | Public web server (hardened Apache + DVWA) | DMZ | 10.0.20.10 | Ubuntu Server 26.04 |
| kali-attacker | Offensive testing | Attacker | 10.0.30.10 | Kali Linux 2026.3 |

## Project phases

- [x] **Phase 1: Build.** Zones, segmentation, firewall rules, first attack and block tests ([write-up](docs/phase1-build.md))
- [x] **Phase 2: Harden.** Baselines, host and firewall hardening, before/after measurements ([write-up](docs/phase2-harden.md))
- [x] **Phase 3: Vulnerability management.** Credentialed scans, remediation, rescan ([write-up](docs/phase3-vuln-mgmt.md))
- [x] **Phase 4: Attack and detect.** Seven controlled attacks from Kali, detection in Wazuh ([write-up](docs/phase4-attack-detect.md))
- [x] **Phase 5: Incident response.** The Phase 4 attacks handled as one incident, end to end, using the NIST lifecycle ([write-up](docs/phase5-incident-response.md))
- [x] **Phase 6: Governance and risk.** Risk register, policies, mapping to NIST CSF 2.0 and CIS Controls v8.1, owner's report ([write-up](docs/phase6-governance.md), [policies](docs/policies/))

## Results at a glance

| Measure | Before | After |
|---|---|---|
| Web server hardening index (Lynis) | 56 | **75**, zero warnings |
| Web server pending updates | 198 | **0** |
| LAN firewall policy | Allow everything | **Explicit rules, logged default deny** |
| Ports reachable from the attacker zone | All | **80 and 443 only** (then none, after containment) |
| Windows password policy | 0-character minimum, lockout after 10 | **12-character minimum, lockout after 5** |
| Credentialed vulnerability scan | 1 finding (self-signed certificate) | **Fixed** with an internal CA; no missing patches |
| Phase 4 attacks detected | n/a | **6 of 7** (13,023 alerts on the campaign) |
| Web server recovery time (RTO) | Not measured | **About 32 seconds** |
| Web server recovery point (RPO) during the incident | n/a | **3 days**, against a 24-hour target (the main governance finding) |

## Key findings

### Build and harden (Phases 1–2)
- **Proof is a log entry, not a failed connection.** Every block is shown in the firewall log under my own rule's description, and reading the log is how I found a port my plan had missed.
- **Hardening is measurable.** Lynis rose from 56 to 75 and pending updates went from 198 to 0. The web server's banner went from `Apache 2.4.66 (Ubuntu)` to just `Apache`, and it held up even under nmap and Nikto fingerprinting.
- **Stronger authentication.** SSH moved to key-only login with root disabled and only one named user allowed. The Windows password policy went from no minimum to 12 characters, with lockout after 5 attempts.

### Vulnerability management (Phase 3)
- **A clean credentialed scan is evidence the hardening held:** no missing patches and no vulnerable packages, only a self-signed certificate.
- **"Fixed" depends on whose trust you mean.** I fixed the certificate by running an internal CA, and the browser trusted it. The scanner still flagged it, because trust is set per validator, and a private CA only helps devices that carry its root.

### Attack and detect (Phase 4)
- **Defense in depth is real.** Reaching SSH meant getting through two firewalls, OPNsense and the host's UFW, and each one stopped the attacker on its own.
- **Loud tools are easy to catch.** SQL injection raised 213 alerts. Nikto's 8,216 requests in 7 seconds lit up the SIEM while finding almost nothing.
- **Log-based detection is blind to request bodies.** Reflected XSS (in the URL) was detected; stored XSS (in a POST body) was exploited with no alert at all.
- **The firewall is the detector for reconnaissance.** Port scans never reach the host, so they only show in the firewall log, not in the SIEM.

### Incident response (Phase 5)
- **One attacker, five stages, about 35 minutes:** port scan, SSH brute force, SQL injection, stored XSS and a Nikto scan, all from 10.0.30.10. Severity High: SQL injection dumped the app's password hashes, and stored XSS left malicious content on the site. The brute force failed (0 successful logins from the attacker), and the operating system was never compromised.
- **Evidence first.** Logs and the stored payload were copied and SHA-256 hashed before anything changed, with a chain-of-custody record and a timeline in UTC.
- **One firewall rule contained everything**, verified from both the firewall log and the attacker's side.
- **The investigation found something the scans missed:** the server's `.git` folder and a config backup with database credentials were downloadable. Fixed with an Apache rule that blocks the whole class of files.
- **The backup the plan relied on was 3 days old.** Restoring it would have brought back the old certificate and quietly removed the Wazuh agent, leaving the server unmonitored. I cleaned the system in place instead, took a fresh verified backup, and measured the restore at about 32 seconds.
- **Detection gaps found on a second look:** fail2ban banned the brute force within 2 seconds, before Wazuh's brute-force rule had enough failures to fire, so the SIEM only ever saw low-level alerts. Successful SSH logins appear only in the systemd journal, which the agent doesn't read.

### Governance and risk (Phase 6)
- **15 risks scored and assigned an owner.** The three High risks are the deliberately vulnerable web app (accepted because this is a lab), backups, and people. Two of the three are about process and behavior, not technology.
- **25 lab controls mapped** to NIST CSF 2.0 (all six functions) and CIS Controls v8.1 Safeguards. The strongest function is Protect; the weakest is Recover, which was tested only once and failed its recovery-point target.
- **Recovery time is easy; recovery point is the hard part.** The 32-second restore beat a 4-hour target, but the 3-day-old backup missed the 24-hour one.
- **Seven one-page policies,** each built from what the lab actually does: acceptable use, passwords and access, patching, backup and recovery, incident response, change management, and a staff security-awareness guide.

## Skills demonstrated

Network segmentation, firewall configuration, system hardening (CIS-aligned), vulnerability management, SIEM deployment and alert triage, controlled attack simulation, incident response (evidence handling, containment, eradication, recovery), backup and recovery testing, risk assessment, policy writing, and framework mapping (NIST CSF 2.0, CIS Controls v8.1).

**CompTIA Security+ (SY0-701) objectives practiced:** 1.1, 1.2, 2.2, 2.4, 2.5, 3.2, 3.4, 4.1, 4.3, 4.4, 4.5, 4.6, 4.8, 4.9, 5.1, 5.2, 5.4, 5.5, 5.6

## Tools used

KVM / virt-manager, OPNsense, Windows Server, Ubuntu Server, Kali Linux, Nmap, Nessus Essentials, Lynis, UFW, fail2ban, auditd, OpenSSL (internal CA), Wazuh, DVWA, Hydra, sqlmap, Nikto, MariaDB.

## Repository structure

```
docs/            Per-phase write-ups (build, harden, scan, attack/detect, IR, governance)
docs/policies/   One-page policies and the staff security-awareness guide
screenshots/     Evidence for each step, named by phase
```

## Disclaimer

All testing was performed in an isolated lab, against systems I built and own. No real credentials, public IP addresses, or personal data appear in this repository.
