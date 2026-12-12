# Phase 4: Attack and Detect

**Goal:** Stand up monitoring (Wazuh), then run controlled attacks from Kali against my own lab and show the monitoring catches them. Each attack is a detection test: I record what I ran, which alert fired, how fast, and what I would improve. Every attack is against my own VMs on an isolated virtual network.

**Security+ (SY0-701) objectives practiced:** 2.2 (threat vectors and attack surfaces), 2.4 (indicators of malicious activity), 4.4 (alerting and monitoring), 4.9 (log data and other data sources for investigations), 3.2 (network infrastructure and firewall placement)

## Progress

- [x] OPNsense snapshot taken before firewall changes (`phase4-start`)
- [x] Wazuh server VM built and installed (all-in-one, 4.14.11)
- [x] Firewall rules added so the web server can reach Wazuh (OPT1, 1514/1515)
- [x] Agent installed and reporting on ubuntu-web (**Active**)
- [x] Agent installed and reporting on winserver (**Active**)
- [x] Log sources confirmed (auth, Apache, auditd, file integrity, Windows Security — verified as attacks fired)
- [x] Attack 1: port scan from Kali (detected at firewall)
- [x] Attack 2: SSH brute force (detected; fail2ban banned the attacker)
- [x] Attack 3: SQL injection against DVWA (detected)
- [x] Attack 4: failed Windows logons and account lockout (detected)
- [x] Attack 5: tampering on the web server (new user, changed file) (detected)
- [x] Attack 6: XSS against DVWA (stored exploited; reflected detected)
- [x] Attack 7: Nikto web scan (detected)
- [x] Detection results recorded and gaps listed
- [x] Temporary accounts, rules and settings removed and checked

**Order of work:** sections 1 to 4 (build the monitoring), then the attacks in section 5, then sections 6 and 7.

## Lab inventory

| VM | OS | Zone | IP | Role in Phase 4 |
|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | Firewall, one new rule for the agents, firewall logs |
| wazuh | Ubuntu Server 26.04 | LAN | 10.0.10.251 (static, outside the DHCP pool) | **New:** Wazuh manager, indexer and dashboard (all-in-one, 4.14.11) |
| winserver | Windows Server 2025 | LAN | 10.0.10.250 | Wazuh agent, and the admin workstation for the dashboard |
| ubuntu-web | Ubuntu Server 26.04.1 LTS | DMZ | 10.0.20.10 | Wazuh agent, main attack target (Apache + DVWA) |
| kali-attacker | Kali Linux 2026.3 | Attacker | 10.0.30.10 | Source of all attacks |

## Network layout

![Network diagram](../screenshots/Network-diagram.png)

## Decisions

- **Wazuh in the LAN, on its own VM.** The monitoring server belongs on the protected side, so nothing in the DMZ or attacker zone can reach it. The cost is memory, so I shut down VMs I do not need while it installs.
- **One narrow firewall rule for the agents.** The DMZ is blocked from the LAN, and I do not want to weaken that. The only exception is the web server to the Wazuh server on TCP 1514 and 1515, and nothing else.
- **Attacks only test what the firewall already allows.** Kali can reach the web server on 80 and 443 only, so the web attacks come in through the front door the DMZ is meant to expose. That is realistic: the exposed service is where a real attacker would start.
- **Each weakening is temporary and logged.** The brute-force test needs a throwaway account with a weak password. I create it, run the test, delete it, and verify it is gone. The same for any temporary firewall rule.
- **Scope:** only my own lab VMs, only from kali-attacker, on a private virtual network with no route to the internet from the attacker zone except through the firewall.

## 1. Preparation and backups

- Shut down winserver and copy its disk (`winserver-phase3-done.qcow2`), then start it again.
- ubuntu-web: copy the disk at the end of Phase 3 (`ubuntu-web-phase3-done.qcow2`), so Phase 5 has a known-good state to restore from.
- Take an OPNsense snapshot (`phase4-start`) before adding rules.

## 2. Build the Wazuh server

**VM:** Ubuntu Server 26.04, on the `lan` network, named `wazuh`. Final sizing **8 GB RAM, 4 vCPU, 40 GB disk** (see Problems and fixes: 4 GB was not enough for the all-in-one dashboard install). To free resources during the install I shut down winserver, ubuntu-web and kali, leaving only OPNsense (for internet) and wazuh running.

**Network:** set a static address during the Ubuntu install — 10.0.10.251/24, gateway 10.0.10.1, DNS 10.0.10.1 — which is outside the DHCP pool (10.0.10.41 to 10.0.10.245). Installed OpenSSH server so the box can be managed from winserver.

**Install** (all-in-one: manager + indexer + dashboard on one host), from the Wazuh quickstart. The current stable URL is version-pinned — the generic `4.x` path now returns Access Denied:
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a -i
```
The `-i` skips the hardware check (Ubuntu 26.04 is newer than Wazuh's listed support, and the RAM check reads a hair under 4 GB). The installer prints the dashboard admin password **once** at the end (also retrievable with `sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt`). It goes in a password manager, never the repo or a pushed screenshot.

Opened the dashboard from winserver at `https://10.0.10.251` (accept the self-signed warning) and logged in as `admin`.

![Wazuh dashboard](../screenshots/phase4-wazuh-dashboard.png)
*Wazuh dashboard reachable from winserver.*

## 3. Connect the agents

**Firewall rules (OPT1, the DMZ):** add them above the "DMZ to LAN blocked" rule, one port per rule, with a clear description:

| # | Action | Protocol | Source | Destination | Port | Description |
|---|---|---|---|---|---|---|
| 1 | Pass | TCP | 10.0.20.10 | 10.0.10.251 | 1514 | Web server agent to Wazuh (events) |
| 2 | Pass | TCP | 10.0.20.10 | 10.0.10.251 | 1515 | Web server agent to Wazuh (enrollment) |

Use typed addresses rather than aliases, as in Phase 2. Take a snapshot first, then apply.

**Rule order matters.** The OPT1 allow rules must sit **above** the "DMZ to LAN blocked" rule. On the first attempt they were below it, so the block matched first and the agent could not enroll (see Problems and fixes).

**ubuntu-web agent (done):** from the dashboard's "Deploy new agent" page, generated the Linux (DEB, amd64) commands with manager `10.0.10.251` and agent name `ubuntu-web`, ran them over SSH from winserver, and started the service. After fixing the rule order, it enrolled and shows **Active**.

**winserver agent (to do):** from the same page, generate the Windows command or MSI, set the manager to 10.0.10.251, install, and start the service. Same subnet as the manager, so no firewall rule is needed.

![Agents active](../screenshots/phase4-agents-active.png)
*The ubuntu-web agent reporting as Active in the dashboard.*

## 4. Check the log sources

An agent only reports what it is told to read, so I confirm the sources before attacking:

| Source | Host | What it catches | Checked |
|---|---|---|---|
| Authentication log (`/var/log/auth.log`) | ubuntu-web | Logins, failed logins, `sudo` | [x] (saw `sudo`, `pam`, auth success) |
| Apache access and error logs | ubuntu-web | Web requests, injection attempts, errors | [ ] to confirm in web attacks |
| auditd (Phase 2 rules) | ubuntu-web | Changes to account and SSH files | [x] (fired in Attack 5) |
| File integrity monitoring (syscheck) | ubuntu-web | Changes to watched files and folders | [x] running (12h scan; add realtime for `/var/www/html`) |
| Windows Security event log | winserver | Logon failures (4625), lockouts (4740), account changes | [x] (fired in Attack 4) |

To add a log to the Linux agent, edit `/var/ossec/etc/ossec.conf` on ubuntu-web, add a `<localfile>` block for the log, and restart with `sudo systemctl restart wazuh-agent`. For file integrity monitoring, make sure `syscheck` watches `/etc`, `/var/www/html`, and `/root` and `/home` for new files. Record any change in Problems and fixes.

## 5. Attacks and detection

Each attack is a single, deliberate action from Kali (10.0.30.10) against my own VM. I run it, then find it in the Wazuh dashboard and note the rule and how long it took. All tools below are pre-installed on Kali.

### Attack 1: port scan — DONE

**Tests:** can the firewall (and the SIEM) see reconnaissance?

From Kali:
```bash
nmap -sV -p- 10.0.20.10
```

**Result (detected at the firewall):** nmap reported **65,533 ports filtered, only 80 and 443 open**. The OPNsense Live View filled with blocked rows from `10.0.30.10` to `10.0.20.10` on every other port, labelled "Default deny / state violation rule" — the attacker zone can only reach the two web ports, everything else falls through to the default deny.

Two write-up points:
- The **firewall is the detector for recon.** Almost nothing reaches the host, so the Wazuh agent on ubuntu-web barely sees the scan — the firewall log is the evidence. (If I forwarded OPNsense syslog to Wazuh, the SIEM would see it too; I did not set that up.)
- nmap's version detection returned only "Apache httpd" with **no version number** — the Phase 2 `ServerTokens Prod` hardening holding even against active fingerprinting.

**Evidence:**

![nmap port scan from Kali](../screenshots/phase4-attack1-portscan.png)
*From Kali: 65,533 ports filtered, only 80 and 443 open, and "Apache httpd" with no version.*

![Firewall blocking the scan](../screenshots/phase4-attack1-firewall.png)
*OPNsense Live View: the scan's probes to every other port blocked by the default deny.*

### Attack 2: SSH brute force on a throwaway account — DONE

**Tests:** fail2ban (Phase 2) and Wazuh's SSH brute-force rules.

**Setup (temporary, reversed in section 7).** On ubuntu-web, created a disposable account with a weak password and allowed password login for just that account (SSH is otherwise key-only):
```bash
sudo useradd -m -s /bin/bash labtest
echo 'labtest:Password123' | sudo chpasswd
printf '\nMatch User labtest\n    PasswordAuthentication yes\n' | sudo tee -a /etc/ssh/sshd_config.d/00-hardening.conf
sudo systemctl restart ssh
```
Then ran hydra from Kali against a short wordlist:
```bash
printf 'wrong1\nwrong2\nletmein\nadmin\nPassword123\n' > /tmp/pw.txt
hydra -l labtest -P /tmp/pw.txt ssh://10.0.20.10 -t 4
```

**Defense in depth got in the way first (a good finding).** Reaching SSH from the attacker zone meant getting through **two** firewalls, not one:
- the perimeter (OPNsense OPT2) needed a temporary rule to allow `10.0.30.10 → 10.0.20.10:22`, and
- the **host firewall (UFW)** on ubuntu-web only allowed SSH from the LAN subnet (Phase 2), so it dropped Kali even after OPNsense passed the traffic.

Until both were opened, hydra just timed out — the host never saw a single attempt (`fail2ban-client` showed 0 failures), which is exactly how I confirmed the traffic was being dropped before sshd, not by fail2ban. After adding a temporary UFW allow for `10.0.30.10` to port 22, the attempts landed.

**Result (detected):** hydra's failures reached sshd, and **fail2ban banned Kali (`10.0.30.10`) after the first several** — `fail2ban-client status sshd` showed **9 total failed, 1 banned**, and hydra finished with "0 valid password found" because the ban cut it off before it reached the real password. Wazuh logged **9 authentication failures** on the ubuntu-web agent (`sshd: authentication failed` / `sshd: Attempt to login using a non-existent user`, plus the brute-force correlation rule ~5712).

**Evidence:**

![hydra brute force from Kali](../screenshots/phase4-attack2-hydra.png)
*From Kali: hydra runs out with "0 valid password found" — fail2ban cut it off.*

![fail2ban ban](../screenshots/phase4-attack2-fail2ban.png)
*On ubuntu-web: fail2ban shows 9 total failed and 10.0.30.10 banned.*

![Wazuh authentication failures](../screenshots/phase4-attack2-wazuh.png)
*In Wazuh: 9 authentication failures on the ubuntu-web agent.*

**Cleanup:** removed `labtest`, the `Match User labtest` block, the temporary UFW allow, and the temporary OPT2 rule (section 7).

### Attack 3: SQL injection against DVWA — DONE

**Tests:** whether the Apache logs and Wazuh web rules show web-application attacks. DVWA from Phase 2, at security level **low**.

**Manual injection (what actually proved it).** In the DVWA SQL Injection page, User ID box:
```
1' OR '1'='1
```
returned **all five users** instead of one, and:
```
1' UNION SELECT user, password FROM users -- -
```
dumped every username and its **MD5 password hash** straight into the page — a full credential compromise.

**sqlmap note:** I also tried `sqlmap` from the command line, but it reported "not injectable." The cause was the session cookie — sqlmap was getting the same (login) page for every payload, so it saw no true/false difference. The manual injection is better evidence anyway: it is the actual vulnerability being exploited, and it hits the same Apache access log Wazuh reads.

**Result (detected):** both injections went through the URL query string (GET), which the Apache access log records, so Wazuh flagged them. The dashboard showed **"SQL injection attempt" fired 213 times** (the `sql_injection` / `web` / `attack` groups), with PCI DSS **6.5.1** (injection) mapping. The high count includes the sqlmap payload barrage from the failed run — so the SIEM caught the automated tool too, even though it did not "succeed."

**Evidence:**

![SQL injection returning all users](../screenshots/phase4-attack3-sqli.png)
*In DVWA: `1' OR '1'='1` returns all five users instead of one.*

![SQL injection dumping password hashes](../screenshots/phase4-attack3-dump.png)
*The UNION injection dumps every username and MD5 password hash.*

![Wazuh SQL injection alerts](../screenshots/phase4-attack3-wazuh.png)
*In Wazuh: "SQL injection attempt" fired 213 times, mapped to PCI DSS 6.5.1.*

### Attack 4: failed Windows logons and lockout — DONE

**Tests:** the Windows agent and the account lockout policy set in Phase 2 (5 attempts).

On winserver, created a throwaway local account and generated failed logons with the wrong password:
```powershell
net user labtest P@ssw0rdReal1 /add
# 6 failed network logons with the wrong password -> event 4625, trips the 5-attempt lockout
1..6 | ForEach-Object { net use \\127.0.0.1\IPC$ /user:labtest WrongPass123 2>$null }
```

**Result (detected):** the Windows agent forwarded the Security log and Wazuh raised **rule 60122, "Logon Failure – Unknown user or bad password," Level 5** (groups `authentication_failed`, `windows_security`), matching Windows Event ID 4625. The dashboard showed **2 Authentication failures**, plus `adduser` / `account_changed` alerts from creating the account. The rule view also shows its compliance mappings (PCI DSS 10.2.4/10.2.5, NIST 800-53 AU.14/AC.7, GDPR, HIPAA) and MITRE technique — useful for the Phase 6 control mapping.

**Note / tuning finding:** only 2 failures registered before the account lockout and connection limits stopped the rest, so the higher-level "multiple authentication failures" correlation rule (Level 12+) did not fire. A production tuning step would be a correlation rule for N failed logons in a short window.

**Evidence:**

![Wazuh Windows authentication failures](../screenshots/phase4-attack4-wazuh.png)
*In Wazuh: the Authentication-failure tile and the Windows alert groups.*

![Rule 60122 with compliance mapping](../screenshots/phase4-attack4-events.png)
*Rule 60122 "Logon Failure," Level 5, matching Event 4625, with its PCI DSS / NIST 800-53 / MITRE mappings.*

**Cleanup:** `net user labtest /delete`.

### Attack 5: tampering on the web server — DONE

**Tests:** auditd (Phase 2 rules) and file integrity monitoring.

On ubuntu-web, simulated post-foothold tampering: added an account and created a file under a watched path.
```bash
sudo useradd -M eviltest                          # modifies /etc/passwd -> auditd watch fires
echo "backdoor" | sudo tee /etc/tamper-test.conf  # new file in /etc
sudo systemctl restart wazuh-agent                # force a FIM scan now (syscheck runs every 12h otherwise)
```

**Result (detected):** Wazuh raised **rule 5902, "New user added to the system," Level 8** and **rule 5901, "New group added to the system," Level 8**, plus **rule 5402, "Successful sudo to ROOT,"** and repeated **rule 80730, "Auditd: SELinux permission check"** — the Phase 2 audit rules firing on the `/etc` activity. All near real-time. The dashboard also showed the PCI DSS compliance mappings (10.2.x) for these alerts.

**Note:** the file-integrity (`syscheck`) module did not raise a separate "file added" alert for `/etc/tamper-test.conf`, because the file was created before the agent restart, so the restart's scan folded it into the new baseline instead of flagging it as a change. auditd caught the activity regardless. Finding: FIM alerts on changes made *after* a baseline exists and otherwise scans every 12 hours; adding realtime monitoring for `/var/www/html` would catch web-root tampering immediately.

**Evidence:**

![Wazuh tampering alerts](../screenshots/phase4-attack5-wazuh.png)
*In Wazuh: the auditd / adduser / sudo groups fired, with the PCI DSS panel.*

![New user added, Level 8](../screenshots/phase4-attack5-events.png)
*Events: rule 5902 "New user added to the system" (Level 8) and the auditd 80730 entries.*

**Cleanup:** `sudo userdel eviltest && sudo rm /etc/tamper-test.conf`.

### Attack 6: XSS against DVWA — DONE

**Tests:** whether the Apache logs and Wazuh web rules catch cross-site scripting — and where log-based detection has a blind spot.

**Stored XSS (exploited, but a detection gap).** In DVWA → **XSS (Stored)**, submitted `<script>alert(document.cookie)</script>` in the message box. It saved and the alert fired on every page load (the persistence point). **But Wazuh did not alert on it** — the payload went in the **POST body**, and Apache's access log only records the request line (method + URL), not the body. So log-based detection on the access log never sees a stored-XSS payload.

**Reflected XSS (detected).** DVWA → **XSS (Reflected)**, same payload in the Name box. This is a GET, so the `<script>` lands in the URL query string, gets written to the access log, and Wazuh flagged it as **XSS (Cross Site Scripting)** right away.

**Finding (a strong one):** log-based detection catches injection in URLs (GET) but misses payloads in POST bodies, like stored XSS. Full coverage needs request-body inspection or a WAF (ModSecurity) — which Phase 2 deliberately left off so DVWA stays attackable.

**Evidence:**

![Stored XSS popup firing](../screenshots/phase4-attack6-xss.png)
*The stored-XSS payload executes in the browser (fires on every page view).*

![Wazuh reflected-XSS alert](../screenshots/phase4-attack6-wazuh.png)
*In Wazuh: the reflected XSS (GET, in the URL) flagged as a cross-site-scripting alert — the stored one in the POST body produced no alert.*

### Attack 7: Nikto web scan — DONE

**Tests:** detection of an automated web vulnerability scanner, which is loud by design.

From Kali:
```bash
nikto -h http://10.0.20.10
```

**Result (detected):** Nikto sent **8,216 requests in 7 seconds** but reported only **4 minor findings** (missing security headers, allowed HTTP methods). Two points: it saw "Server: Apache" with **no version** (Phase 2 hardening again), and a hardened server gives a loud scanner almost nothing. The burst lit up Wazuh on the ubuntu-web agent — the detection overview showed **13,211 alerts** with the `web_scan` and `recon` groups, plus **4 Level-12+ (high-severity) alerts** and the full web-attack picture (XSS, SQL injection, common web attack) mapped to PCI DSS 6.5.1 / 6.5.7 / 11.4.

The contrast is the lesson: a noisy scanner is trivially easy to detect, even when the hardening means it finds little.

**Evidence:**

![Nikto scan from Kali](../screenshots/phase4-attack7-nikto.png)
*From Kali: 8,216 requests in 7 seconds, only 4 findings, "Server: Apache" with no version.*

![Wazuh detection overview](../screenshots/phase4-attack7-wazuh.png)
*In Wazuh: the full detection overview — web_scan / recon groups, 4 Level-12+ alerts, and the web-attack picture mapped to PCI DSS.*

## 6. Detection results and gaps

Fill this in from the attacks above:

| Attack | Blocked, logged, or both | Alert (rule and level) | Time to alert | Notes |
|---|---|---|---|---|
| Port scan (nmap) | Blocked at firewall | OPNsense "Default deny / state violation" on all ports but 80/443 | Real-time (firewall log) | Host barely sees it; firewall is the detector. No OPNsense→Wazuh syslog forwarding set up |
| SSH brute force (hydra) | Blocked + logged | fail2ban banned `10.0.30.10` (9 failed, 1 banned); Wazuh 9 auth-failure alerts + brute-force rule ~5712 | Real-time | Needed to open both OPNsense OPT2 and host UFW to even reach SSH — defense in depth |
| SQL injection (manual + sqlmap) | Logged | "SQL injection attempt" ×213 (group `sql_injection`), PCI DSS 6.5.1 | Real-time | Dumped all users + password hashes; SIEM also caught the sqlmap barrage |
| Windows failed logons / lockout | Logged | rule 60122 "Logon Failure – bad password", Level 5 (auth failure); plus `adduser`/`account_changed` | Near real-time | Only 2 failures registered before lockout/connection limits, so the Level 12+ "multiple failures" correlation rule did not fire |
| File tampering / new user | Logged | auditd groups `audit`/`adduser`/`sudo` caught the `/etc/passwd` change | Near real-time | File-integrity (`syscheck`) did not raise a separate "file added" alert — the new file was created before the agent restart, so it folded into the new baseline; auditd caught it anyway |
| Stored XSS | **Not detected** | — (none) | — | Payload in the POST body; Apache access log records only the request line, so log-based detection misses it |
| Reflected XSS | Logged | "XSS (Cross Site Scripting)" web-attack rule | Real-time | GET payload in the URL, so the access log captured it |
| Nikto web scan | Logged | `web_scan` / `recon` groups, multiple 400/404 rules, 4 Level-12+ alerts | Real-time | 8,216 requests in 7s; loud scanners are easy to detect |

**Missed or weak detections:**
- **Stored XSS was not detected** — the payload was in the POST body, which the Apache access log does not record. Log-based detection only sees GET payloads in the URL. Fix: add request-body inspection / a WAF (ModSecurity).
- **Port scan is invisible to the SIEM** — the firewall blocks it before it reaches the host, so only the firewall log has it. Fix: forward OPNsense syslog to Wazuh so network-level events show in one place.
- **File-integrity "file added" did not fire** for the tampering test — the file predated the agent restart's baseline, and syscheck otherwise scans every 12h. Fix: enable realtime FIM on `/var/www/html` and `/etc`.
- **Brute-force / lockout correlation did not reach Level 12+** in the Windows test because only a few failures registered before lockout. Fix: a correlation rule tuned to this environment's thresholds.

**Noise:** the SQL-injection count (213) and Nikto (thousands of alerts) are high because automated tools fire many requests; useful for detection, but in production these would be grouped/rate-limited to avoid alert fatigue.

**Tuning change made:** [optional — e.g. raise the stored-XSS coverage by adding `/var/www/html` to realtime FIM, or add a custom rule. Record the before/after if done.]

**Active response (decided in Phase 5):** Wazuh can auto-ban a source. fail2ban already does this for SSH; whether to extend active response to web attacks is decided in the incident-response phase.

## 7. Clean up and verify

Returned the lab to its hardened state after the attacks.

```bash
# on ubuntu-web
sudo deluser --remove-home labtest
sudo userdel eviltest; sudo rm -f /etc/tamper-test.conf
sudo sed -i '/Match User labtest/,/PasswordAuthentication yes/d' /etc/ssh/sshd_config.d/00-hardening.conf
sudo systemctl restart ssh
sudo ufw delete allow from 10.0.30.10 to any port 22 proto tcp
sudo systemctl disable --now serial-getty@ttyS0.service
```
```powershell
# on winserver
net user labtest /delete
```
In OPNsense, deleted the temporary OPT2 "TEMP brute-force test" rule (port 22) and applied.

**Verify:** key-only SSH is back (password login off), the attacker zone can no longer reach port 22, UFW no longer allows `10.0.30.10`, the serial console is disabled again, and no temporary accounts remain.

![Cleanup verified](../screenshots/phase4-cleanup-verified.png)
*Temporary accounts and rules removed, firewall back to the intended set.*

## Backups

| Item | Method | Status |
|---|---|---|
| winserver (before Phase 4) | Shut down, copy qcow2 (`winserver-phase3-done.qcow2`) | [ ] |
| ubuntu-web (before Phase 4) | Shut down, copy qcow2 (`ubuntu-web-phase3-done.qcow2`) | [ ] |
| opnsense | libvirt snapshot `phase4-start` | Done |
| wazuh (after setup) | Shut down, copy qcow2 (`wazuh-phase4-done.qcow2`) | [ ] |

## Problems and fixes

**Wazuh install URL returned Access Denied**
- **Symptom:** `curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh` returned an S3 `AccessDenied` XML page instead of the script.
- **Diagnosis:** The generic `4.x` path is no longer served; the install script lives under a version-pinned path.
- **Fix:** Used the current stable path, `https://packages.wazuh.com/4.14/wazuh-install.sh`. (Also: the flag is a capital `-O` to save to a file; a lowercase `-o`/`-0` dumps to the screen or picks the wrong option.)

**Dashboard install failed — disk full**
- **Symptom:** The indexer and manager installed, then the dashboard step failed with `cannot copy extracted data ... a disk full error`, and the installer rolled everything back. Bumping RAM did not help.
- **Diagnosis:** The VM had a 40 GB virtual disk, but Ubuntu's guided LVM install only allocated ~18.5 GB to the root volume and left the rest of the volume group unused. The dashboard's files did not fit.
- **Fix:** Extended the root logical volume to use the whole disk, then re-ran the installer:
  ```bash
  sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
  sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
  sudo bash ./wazuh-install.sh -a -i -o
  ```
  **Lesson:** check actual free space (`df -h /`), not just the virtual disk size — a "disk full" error is not always a memory problem.

**Dashboard install also needed more RAM**
- **Symptom:** At 4 GB RAM the all-in-one install was unstable at the dashboard step (indexer + manager + dashboard all running at once).
- **Fix:** Shut the VM down and raised it to 8 GB RAM / 4 vCPU in virt-manager, which is Wazuh's recommended size for this deployment.

**Agent could not enroll (firewall rule order)**
- **Symptom:** The ubuntu-web agent installed and started, but the dashboard showed no agents. Its log repeated `ERROR: (1208): Unable to connect to enrollment service at '[10.0.10.251]:1515'`.
- **Diagnosis:** The firewall Live View showed the agent's 1515 traffic hitting the "DMZ to LAN blocked" rule. The OPT1 allow rules for 1514/1515 were below that block rule, and OPNsense matches top-down, first match wins.
- **Fix:** Moved the two allow rules above the "DMZ to LAN blocked" rule and applied. The agent (retrying every few seconds) enrolled within a minute and showed **Active**. Same lesson as Phase 2: allow before deny, and read the log label.

**Could not paste into the Windows VM**
- **Symptom:** Needed the long random admin password in winserver's browser, but host-to-VM paste did not work (no SPICE guest tools installed).
- **Fix:** Clipboard works *within* the VM, so I SSH'd from winserver to the Wazuh box, printed the password there, and copied it inside winserver to paste into the browser.

**SSH brute force could not reach the host (two firewalls, plus a typo)**
- **Symptom:** hydra timed out with no connection, and `fail2ban-client` showed 0 failures — nothing reached sshd.
- **Diagnosis:** two layers blocked it. OPNsense OPT2 needed a rule to allow the attacker to port 22, and the **host UFW** only allowed SSH from the LAN subnet. On top of that, my first UFW command had a typo — I allowed `10.0.20.10` (the server itself) instead of `10.0.30.10` (Kali).
- **Fix:** opened OPT2 for `10.0.30.10 → :22`, fixed the UFW rule to the right source, and hydra's attempts then landed (and fail2ban banned Kali). **Lesson:** "0 failures" in fail2ban means the traffic never reached sshd — look upstream at the firewalls, and read your own rules carefully.

**sqlmap reported "not injectable" on a page that is**
- **Symptom:** `sqlmap` said all parameters were not injectable, even with a fresh cookie.
- **Diagnosis:** the session cookie it was using returned the same (login) page for every payload, so sqlmap saw no true/false difference.
- **Fix:** confirmed the vulnerability manually (`1' OR '1'='1` returned all users), which is the better evidence anyway, and used the manual UNION injection to dump the password hashes.

**Stored XSS exploited but not alerted**
- **Symptom:** the stored-XSS payload fired in the browser, but no Wazuh alert appeared.
- **Diagnosis:** the payload was submitted in the POST body, and the Apache access log (what the agent reads) records only the request line, not the body.
- **Fix:** used reflected XSS (GET, payload in the URL) to get a logged, detected event, and recorded the POST-body blind spot as a gap requiring body inspection / a WAF.

## Result and takeaway

I ran seven controlled attacks from Kali and the defenses caught six of them, each with rule-level evidence:

- **Port scan** — blocked at the firewall (only 80/443 reachable); the firewall log is the detector, and the server leaked no version even under nmap fingerprinting.
- **SSH brute force** — reaching SSH took getting through two firewalls; once it landed, fail2ban banned the attacker after a handful of failures and Wazuh logged all nine.
- **SQL injection** — exploited manually to dump every user's password hash; Wazuh flagged 213 injection attempts and caught the sqlmap barrage too.
- **Reflected XSS** — detected in the access log; **stored XSS** was exploited but **not** detected (POST body), the one real gap.
- **Windows failed logons** and **file tampering** — both detected in real time via the Windows Security log and the Phase 2 auditd rules.
- **Nikto** — 8,216 requests in 7 seconds lit up the SIEM (`web_scan`/`recon`, high-severity alerts) while finding almost nothing, because the box is hardened.

The main lessons: defense in depth is real — the perimeter and the host firewall each stopped the attacker independently; log-based detection sees GET payloads but misses POST bodies, which is why a WAF matters; and the hardening from Phase 2 held up under live attack, turning loud tools into little more than noise for the SIEM to catch. The highest-value tuning would be forwarding firewall logs to Wazuh, enabling realtime file-integrity monitoring on the web root, and adding request-body inspection.

## Limitations

- Everything runs on one laptop, so timing and volume are not like a real network.
- The attacks are single, deliberate, noisy actions. Real attackers are quieter and slower, and would try to evade these same detections.
- Wazuh's default rules were used with little tuning, so some alerts are noisy and some real activity may be missed.
- A missed alert in the lab is a finding, not a failure, and I record it as one.
- The attacks only cover the exposed web service and local accounts. There is no domain, phishing, or lateral movement in scope.

## Next: Phase 5, Incident Response

Pick one attack from this phase (the SSH brute force is a good one) and handle it end to end: confirm it, preserve the evidence, contain it at the firewall, recover from backup, and write the report.
