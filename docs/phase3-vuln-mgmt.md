# Phase 3: Vulnerability Management

**Goal:** Find the weaknesses in the lab the way a security team would: scan, analyze the results, fix the highest-risk findings, rescan to prove the fixes worked, and document what I chose not to fix and why.

**Security+ (SY0-701) objectives practiced:** 2.3 (types of vulnerabilities), 2.5 (mitigation techniques), 4.3 (vulnerability management: scanning, analysis, prioritization, remediation, validation, reporting), 5.2 (risk management: mitigate, accept, compensating controls)

## Progress

- [ ] Scope and rules of engagement written down
- [ ] Backups taken before installing the scanner
- [ ] Scanner installed and activated on winserver-dc
- [ ] Scan 1: web server, no credentials (what an outsider can see)
- [ ] Scan 2: web server, with SSH credentials (what is really on the machine)
- [ ] Scan 3: winserver-dc, with credentials
- [ ] Results triaged: false positives removed, findings ranked
- [ ] Top findings fixed
- [ ] Rescan completed and compared with the first scan
- [ ] Accepted risks documented

**Order of work:** sections 1 to 3 first, then 4 to 7. Section 5 is optional if time runs short.

## Lab inventory

| VM | OS | Zone | IP | Role in Phase 3 |
|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | Filters scan traffic, logs what it blocks |
| winserver-dc | Windows Server 2025 | LAN | 10.0.10.250 | **Runs the scanner**, and is also a scan target |
| ubuntu-web | Ubuntu Server 26.04.1 LTS | DMZ | 10.0.20.10 | Main scan target (hardened Apache, plus DVWA) |
| kali-attacker | Kali Linux 2026.3 | Attacker | 10.0.30.10 | Optional outside view with nmap scripts |

## Network layout

```mermaid
flowchart TB
    FW[OPNsense firewall]
    FW --- LAN[LAN 10.0.10.0/24<br/>winserver-dc: Nessus scanner]
    FW --- DMZ[DMZ 10.0.20.0/24<br/>ubuntu-web: scan target]
    FW --- ATK[Attacker 10.0.30.0/24<br/>kali-attacker]
    LAN -- scan: 80, 443, 22 only --> DMZ
    ATK -. optional nmap scripts, 80 and 443 only .-> DMZ
```

![Network diagram](network-diagram.png)

## Decisions

- **Scanner: Nessus Essentials.** It is free for up to 16 addresses, widely used in industry, supports credentialed scans and exports reports. The alternative, OpenVAS (Greenbone), needs much more memory and a long feed download, which would slow down a laptop that already lags.
- **Scanner location: winserver-dc (LAN).** It already has internet access through the firewall for the activation and plugin downloads, and it is the only host allowed to SSH into the web server (rule 6 in Phase 2). Kali sits in the attacker zone, where the firewall only allows ports 80 and 443 to the web server, so a credentialed scan would be impossible from there.
- **Credentialed and non-credentialed scans:** a scan without credentials shows what an outsider sees. A scan with credentials logs in and checks installed package versions and settings, which finds far more. Doing both shows the difference.
- **The firewall affects the results.** The scanner in the LAN can only reach ports 80, 443 and 22 on the web server, because everything else hits the "LAN default block" rule. That is a vulnerability management point too: ports the firewall blocks are not exposed.

## 1. Scope and preparation

Written scope, so the scan stays authorized and predictable:

| Item | Value |
|---|---|
| Targets | 10.0.20.10 (ubuntu-web), 10.0.10.250 (winserver-dc) |
| Not scanned | The firewall, kali-attacker, anything outside the lab |
| Authorization | My own lab VMs, on a private virtual network |
| Method | Nessus Essentials from winserver-dc, plus optional nmap scripts from Kali |

**Before installing anything:**
- Shut down kali-attacker to free memory for the scanner (`virsh shutdown kali-attacker`), and start it again only for the optional outside view.
- Shut down winserver-dc and make a disk copy (`winserver-phase2-done.qcow2`), then start it again. If the scanner installation misbehaves I can go back to a clean state.
- ubuntu-web already has `ubuntu-web-phase2-done.qcow2` from the end of Phase 2.

## 2. Install the scanner

On winserver-dc:

1. Open Edge, go to the Tenable Nessus download page, and download the Windows installer for Nessus.
2. Request a free **Nessus Essentials** activation code on the Tenable site (it is emailed to me).
3. Run the installer and accept the defaults.
4. Open `https://localhost:8834`, accept the certificate warning, choose **Nessus Essentials**, enter the activation code, and create an admin account.
5. Wait for the plugins to download and compile. This can take 15 to 30 minutes on a small VM, so it runs while I do other things.

![Nessus ready](../screenshots/phase3-nessus-ready.png)
*Nessus Essentials running on winserver-dc, plugins loaded.*

## 3. Scan 1: web server without credentials

This is the outsider view: what a scanner finds with no login.

- New scan, **Basic Network Scan**, name `ubuntu-web no creds`, target `10.0.20.10`.
- Run it and wait for it to finish.
- Export the results as CSV (and a PDF report) so I can compare later.
- Note the severity counts (critical, high, medium, low, info) and which ports it found.

**Expect:** only ports 80, 443 and 22 respond. In the firewall Live View, the scanner's other probes show up as blocked by the "LAN default block" rule, which is useful evidence.

![Scan 1 summary](../screenshots/phase3-scan1-nocreds-summary.png)
*Scan results with no credentials.*

![Scan 1 firewall log](../screenshots/phase3-scan1-firewall-blocks.png)
*Firewall log showing the scanner's other probes blocked by the LAN default block.*

## 4. Scan 2: web server with SSH credentials

A credentialed scan logs in and reads the real package versions and settings, so it finds more and produces fewer guesses.

- Copy the scan, name it `ubuntu-web credentialed`, and add an **SSH** credential:
  - Authentication method: public key, user `tree`, with the private key generated on winserver-dc in Phase 2 (password login is disabled on the server).
  - Privilege escalation: `sudo`, using the `tree` password.
- Run it, export CSV and PDF.

**Watch for problems I created in Phase 2:**
- fail2ban might ban 10.0.10.250 if the scanner's logins fail. Check with `sudo fail2ban-client status sshd` and unban if needed.
- `MaxSessions 2` and `MaxAuthTries 3` in my SSH hardening may limit the scanner. If the credentialed scan reports an authentication or session failure, note it as a problem and choose between raising the limit temporarily or accepting a smaller scan.

![Scan 2 summary](../screenshots/phase3-scan2-creds-summary.png)
*Credentialed scan results, and the credentials check showing a successful login.*

## 5. Scan 3: winserver-dc with credentials

- New scan, `winserver credentialed`, target `10.0.10.250`, with the local Administrator credentials.
- Export CSV and PDF.
- This one is optional if time runs short. The web server is the main target.

![Scan 3 summary](../screenshots/phase3-scan3-windows-summary.png)
*Credentialed scan of winserver-dc.*

**Optional outside view from Kali** (start kali-attacker first). This is cheap and shows what an attacker in the attacker zone could learn:
```bash
nmap -sV --script vuln -p 80,443 10.0.20.10
```
Save the output as `phase3-kali-nmap-vuln.png`.

## 6. Analyze and prioritize

A raw scan report is not a to-do list. For every finding at medium or above I record:

| Finding | Severity (CVSS) | Host | Real or false positive? | Reachable from the attacker zone? | Decision |
|---|---|---|---|---|---|
| [fill in] | | | | | Fix, accept, or compensating control |

How I decide:
- **Confirm first.** Check that the finding is real (the package version, the setting) before acting on it. Note any false positives and why.
- **Rank by risk, not just score.** A finding on the DMZ web server, which the attacker zone can reach on 80 and 443, ranks higher than the same score on a service the firewall blocks.
- **Pick the top findings** that I can fix in the time I have, usually the highest severity items that are real and reachable.
- Everything else gets a decision: fix, accept (with a reason), or cover with a compensating control (for example "the firewall blocks it").

## 7. Fix and rescan

**Remediation.** Fix the chosen findings, one at a time, noting the command and why. Typical fixes for this lab are patching packages, turning off information disclosure (for example PHP's `X-Powered-By` header), tightening web server or SSH settings, and requiring SMB signing on Windows. I will pick the actual list from the scan results, not guess it in advance.

**Rescan.** Run the **same scans** with the same settings, export CSV, and compare:

| Measurement | Before | After |
|---|---|---|
| Critical findings | [fill in] | |
| High findings | | |
| Medium findings | | |
| Low findings | | |
| Findings I fixed | | |
| Findings I accepted | | |

![Rescan summary](../screenshots/phase3-rescan-summary.png)
*Rescan after remediation, same settings as the first scan.*

A fix counts only when the rescan shows the finding is gone. If it is still there, I record why.

## Accepted risks

Not every finding gets fixed. These are decisions, not oversights.

| Finding | Why I am not fixing it | Compensating control |
|---|---|---|
| DVWA's built-in flaws | It is the deliberate target for Phase 4 | Contained in the DMZ: the attacker zone reaches only 80 and 443, and the DMZ cannot reach the LAN |
| Self-signed certificate | Lab only, no public CA needed | Traffic stays inside the lab network |
| [fill in] | | |

## Backups

| Item | Method | Status |
|---|---|---|
| ubuntu-web (end of Phase 2) | `ubuntu-web-phase2-done.qcow2` | Done |
| winserver-dc (before installing the scanner) | Shut down, copy qcow2 (`winserver-phase2-done.qcow2`) | [ ] |
| ubuntu-web (after fixes) | Shut down, copy qcow2 (`ubuntu-web-phase3-done.qcow2`) | [ ] |

## Problems and fixes

*Filled in as problems come up during the phase.*

## Result and takeaway

*(Write after the rescan: how many findings were found, how many fixed, how many accepted and why, and what the scans showed about the firewall.)*

## Limitations

- Nessus Essentials is limited to 16 addresses and has fewer web application checks than the paid version, so it will not find every DVWA flaw. Phase 4 tests those by attacking them directly.
- The scanner sits on the same laptop as the targets, so scan timing says nothing about real networks.
- Vulnerability scanners produce false positives and miss things. A clean rescan does not mean the system is secure.
- The domain controller work is still not done, so there is no Active Directory to scan.

## Next: Phase 4, Attack and Detect

Install Wazuh on a monitoring host, enroll the web server and the Windows server as agents, run controlled attacks from Kali (SSH brute force, a port scan and SQL injection against DVWA), and show that the alerts appear.
