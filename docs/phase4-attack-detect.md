# Phase 4: Attack and Detect

**Goal:** Stand up monitoring (Wazuh), then run controlled attacks from Kali against my own lab and show the monitoring catches them. Each attack is a detection test: I record what I ran, which alert fired, how fast, and what I would improve. Every attack is against my own VMs on an isolated virtual network.

**Security+ (SY0-701) objectives practiced:** 2.2 (threat vectors and attack surfaces), 2.4 (indicators of malicious activity), 4.4 (alerting and monitoring), 4.9 (log data and other data sources for investigations), 3.2 (network infrastructure and firewall placement)

## Progress

- [ ] Backups taken (disk states from the end of Phase 3)
- [ ] Wazuh server VM built and installed
- [ ] Firewall rule added so the web server can reach Wazuh
- [ ] Agent installed and reporting on ubuntu-web
- [ ] Agent installed and reporting on winserver
- [ ] Log sources checked (auth logs, Apache logs, file integrity monitoring, Windows Security log)
- [ ] Attack 1: port scan from Kali
- [ ] Attack 2: SSH brute force on a weak test account
- [ ] Attack 3: SQL injection against DVWA
- [ ] Attack 4: failed Windows logons and account lockout
- [ ] Attack 5: tampering on the web server (new user, changed file)
- [ ] Attack 6: stored XSS against DVWA
- [ ] Attack 7: Nikto web scan
- [ ] Detection results recorded and gaps listed
- [ ] Temporary accounts, rules and settings removed and checked

**Order of work:** sections 1 to 4 (build the monitoring), then the attacks in section 5, then sections 6 and 7.

## Lab inventory

| VM | OS | Zone | IP | Role in Phase 4 |
|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | Firewall, one new rule for the agents, firewall logs |
| wazuh | Ubuntu Server | LAN | 10.0.10.251 (static, outside the DHCP pool) | **New:** Wazuh manager, indexer and dashboard |
| winserver | Windows Server 2025 | LAN | 10.0.10.250 | Wazuh agent, and the admin workstation for the dashboard |
| ubuntu-web | Ubuntu Server 26.04.1 LTS | DMZ | 10.0.20.10 | Wazuh agent, main attack target (Apache + DVWA) |
| kali-attacker | Kali Linux 2026.3 | Attacker | 10.0.30.10 | Source of all attacks |

## Network layout

```mermaid
flowchart TB
    FW[OPNsense firewall]
    FW --- LAN[LAN 10.0.10.0/24<br/>winserver + wazuh]
    FW --- DMZ[DMZ 10.0.20.0/24<br/>ubuntu-web + agent]
    FW --- ATK[Attacker 10.0.30.0/24<br/>kali-attacker]
    ATK -- attacks: 80, 443 only --> DMZ
    DMZ -. agent traffic: TCP 1514, 1515 only .-> LAN
    LAN -- admin: dashboard on 443 --> LAN
```

![Network diagram](network-diagram.png)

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

**VM:** Ubuntu Server (same ISO as ubuntu-web), 2 vCPU, 4 GB RAM, 40 GB thin disk, on the `lan` network, named `wazuh`.

**Network:** static address 10.0.10.251/24, gateway 10.0.10.1, DNS 10.0.10.1. It is outside the DHCP pool (10.0.10.41 to 10.0.10.245).

**Install** with the all-in-one installer from the official Wazuh quickstart documentation. The VM reaches the internet through the LAN outbound web rules. Follow the current version of that page rather than copying a command from here, since the version number changes.
- The installer prints the dashboard admin password **once** at the end. It goes into a password manager, never the repo or a screenshot.
- Open the dashboard from winserver at `https://10.0.10.251` and accept the certificate warning.

**Host firewall on the Wazuh VM (UFW):** default deny incoming, allow 22 from 10.0.10.250 only, allow 443 from the LAN, allow 1514 and 1515 (TCP) from 10.0.10.250 and 10.0.20.10.

![Wazuh dashboard](../screenshots/phase4-wazuh-dashboard.png)
*Wazuh dashboard reachable from winserver.*

## 3. Connect the agents

**Firewall rules (OPT1, the DMZ):** add them above the "DMZ to LAN blocked" rule, one port per rule, with a clear description:

| # | Action | Protocol | Source | Destination | Port | Description |
|---|---|---|---|---|---|---|
| 1 | Pass | TCP | 10.0.20.10 | 10.0.10.251 | 1514 | Web server agent to Wazuh (events) |
| 2 | Pass | TCP | 10.0.20.10 | 10.0.10.251 | 1515 | Web server agent to Wazuh (enrollment) |

Use typed addresses rather than aliases, as in Phase 2. Take a snapshot first, then apply.

**ubuntu-web agent:** from the dashboard's "Deploy new agent" page, generate the install commands for Linux (DEB, amd64) with the manager address 10.0.10.251, run them on ubuntu-web, start the agent, and check it appears as **Active**.

**winserver agent:** from the same page, generate the Windows command or download the MSI, set the manager to 10.0.10.251, install, and start the service. Same subnet, so no firewall rule is needed.

![Agents active](../screenshots/phase4-agents-active.png)
*Both agents showing as Active in the dashboard.*

## 4. Check the log sources

An agent only reports what it is told to read, so I confirm the sources before attacking:

| Source | Host | What it catches | Checked |
|---|---|---|---|
| Authentication log (`/var/log/auth.log`) | ubuntu-web | Logins, failed logins, `sudo` | [ ] |
| Apache access and error logs | ubuntu-web | Web requests, injection attempts, errors | [ ] |
| auditd (Phase 2 rules) | ubuntu-web | Changes to account and SSH files | [ ] |
| File integrity monitoring (syscheck) | ubuntu-web | Changes to watched files and folders | [ ] |
| Windows Security event log | winserver | Logon failures (4625), lockouts (4740), account changes | [ ] |

To add a log to the Linux agent, edit `/var/ossec/etc/ossec.conf` on ubuntu-web, add a `<localfile>` block for the log, and restart with `sudo systemctl restart wazuh-agent`. For file integrity monitoring, make sure `syscheck` watches `/etc`, `/var/www/html`, and `/root` and `/home` for new files. Record any change in Problems and fixes.

## 5. Attacks and detection

Each attack is a single, deliberate action from Kali (10.0.30.10) against my own VM. I run it, then find it in the Wazuh dashboard and note the rule and how long it took. All tools below are pre-installed on Kali.

### Attack 1: port scan

**Tests:** can the monitoring (and the firewall log) see reconnaissance?

From Kali:
```bash
# full service scan of the web server (only 80 and 443 are allowed through)
nmap -sV -p- 10.0.20.10

# a louder scan that also hits closed/filtered ports, to generate firewall drops
nmap -sS -T4 -p 1-1000 10.0.20.10
```

**Expect:** the firewall Live View shows most ports hitting the DMZ rules, and the web server's agent may raise a connection-rate alert. The main evidence here is the firewall log, since the scan mostly never reaches the host. Note which ports answered (80, 443) versus were filtered.

**Evidence:** `phase4-attack1-portscan.png` (Kali output), `phase4-attack1-firewall.png` (firewall log).

### Attack 2: SSH brute force on a throwaway account

**Tests:** fail2ban (Phase 2) and Wazuh's SSH brute-force rules.

**Setup (temporary, reversed in section 7).** On ubuntu-web, create a disposable account with a weak password and allow it to log in, so the test has something to hammer. SSH is key-only, so temporarily permit password login for this one account:
```bash
sudo useradd -m -s /bin/bash labtest
echo 'labtest:Password123' | sudo chpasswd
# allow password auth for just this user, at the end of the sshd config
printf '\nMatch User labtest\n    PasswordAuthentication yes\n' | sudo tee -a /etc/ssh/sshd_config.d/00-hardening.conf
sudo systemctl restart ssh
```
Also add a temporary firewall rule so Kali (attacker zone) can reach the web server on 22 for the duration (OPT2 → 10.0.20.10 port 22), and remove it after. Note the time you add it.

From Kali, run the brute force with a small wordlist so it stays quick:
```bash
# make a short list that ends on the real password so you see a success too
printf 'wrong1\nwrong2\nletmein\nPassword123\n' > /tmp/wl.txt
hydra -l labtest -P /tmp/wl.txt ssh://10.0.20.10 -t 4
```

**Expect:** fail2ban bans Kali's address after the configured number of failures, and Wazuh raises a rule in the SSH brute-force group (several level-10 alerts, then a "multiple authentication failures" rule). Check the ban with `sudo fail2ban-client status sshd`.

**Evidence:** `phase4-attack2-hydra.png`, `phase4-attack2-wazuh.png`, `phase4-attack2-fail2ban.png`.

**Cleanup:** `sudo deluser --remove-home labtest`, remove the `Match User labtest` block, restart ssh, unban Kali (`sudo fail2ban-client set sshd unbanip 10.0.30.10`), and remove the temporary port 22 firewall rule. Verify password login is off again.

### Attack 3: SQL injection against DVWA

**Tests:** whether the Apache logs and Wazuh web rules show web-application attacks. DVWA is the deliberately vulnerable app from Phase 2, running at security level **low**.

From Kali, in a browser or with `curl`, against the SQL Injection page. Classic test inputs in the `id` field:
```
1' OR '1'='1
1' UNION SELECT user, password FROM users-- -
```
Or drive it from the command line with the session cookie from a logged-in DVWA session:
```bash
sqlmap -u "http://10.0.20.10/dvwa/vulnerabilities/sqli/?id=1&Submit=Submit" \
  --cookie="PHPSESSID=<your session>; security=low" --batch --dbs
```

**Expect:** the Apache access log fills with requests carrying SQL in the query string, and Wazuh's web rules flag "SQL injection attempt" or "common web attack". sqlmap also generates a burst of requests that may trigger a request-rate rule.

**Evidence:** `phase4-attack3-sqli.png` (the injection working in DVWA), `phase4-attack3-wazuh.png` (the web-attack alerts).

### Attack 4: failed Windows logons and lockout

**Tests:** the Windows agent and the account lockout policy you set in Phase 2 (5 attempts).

On winserver, create a throwaway local user for the test, then fail its logins from the console or with `runas`:
```powershell
net user labtest Password123 /add
# fail the password five times to trigger the lockout
1..5 | ForEach-Object { runas /user:labtest cmd 2>$null }   # type a wrong password each time
```
(Doing it by hand at the login screen works too and is clearer for a screenshot.)

**Expect:** Windows Security events 4625 (failed logon) and 4740 (account locked), and matching Wazuh alerts. Confirm the lockout with `net user labtest`.

**Evidence:** `phase4-attack4-eventlog.png`, `phase4-attack4-wazuh.png`.

**Cleanup:** `net user labtest /delete`.

### Attack 5: tampering on the web server

**Tests:** auditd (Phase 2 rules) and file integrity monitoring.

On ubuntu-web, simulate what an attacker does after a foothold: add an account and change a watched file.
```bash
sudo useradd -M evil
echo '# added by test' | sudo tee -a /etc/passwd    # or touch a file under /var/www/html
```

**Expect:** auditd records the change to `/etc/passwd` (one of your Phase 2 watch rules), and Wazuh raises a syscheck "file modified" alert and an alert for the new user.

**Evidence:** `phase4-attack5-wazuh.png`.

**Cleanup:** `sudo userdel evil`, undo the file change, confirm syscheck shows it reverted.

### Attack 6: stored XSS against DVWA

**Tests:** whether the Apache logs and Wazuh web rules catch cross-site scripting. Stored XSS is the strongest version, because DVWA saves the payload to the database, so it runs for every later visitor, not just the attacker.

In DVWA at security level **low**, open **XSS (Stored)** (the guestbook-style form) and submit a script payload in the message field:
```
<script>alert(document.cookie)</script>
```
Reload the page, and the script runs on each view. For a reflected version, the **XSS (Reflected)** page takes the payload in the `name` query string, which also shows plainly in the Apache access log.

**Expect:** the Apache access and error logs show the request carrying the `<script>` payload, and Wazuh's web rules flag a cross-site scripting or common-web-attack alert. Note that the stored payload fires again whenever the page is viewed, which is the persistence point.

**Evidence:** `phase4-attack6-xss.png` (the alert box firing in DVWA), `phase4-attack6-wazuh.png` (the web-attack alert).

### Attack 7: Nikto web scan

**Tests:** detection of an automated web vulnerability scanner, which is loud by design.

From Kali:
```bash
nikto -h http://10.0.20.10
```

**Expect:** Nikto sends hundreds of requests probing for known files, old software and misconfigurations, so the Apache access log fills quickly and Wazuh raises web-scan or repeated-error rules (many 404s in a short window). This is a good contrast with the quiet single requests of the XSS and SQLi tests: a scanner is easy to detect precisely because it is noisy.

**Evidence:** `phase4-attack7-nikto.png` (Kali output), `phase4-attack7-wazuh.png` (the alerts).

## 6. Detection results and gaps

Fill this in from the attacks above:

| Attack | Blocked, logged, or both | Alert (rule and level) | Time to alert | Notes |
|---|---|---|---|---|
| Port scan | | | | |
| SSH brute force | | | | |
| SQL injection | | | | |
| Windows failed logons / lockout | | | | |
| File tampering / new user | | | | |
| Stored XSS | | | | |
| Nikto web scan | | | | |

Then:
- **Missed or late detections:** list each and the likely reason (log not monitored, rule does not match this format, delay).
- **Noise:** alerts that fired but did not matter.
- **One tuning change:** adjust one rule or add one custom rule (for example, raise the level of the DVWA SQLi alert, or add a rule for the `evil` user), and show the before and after.
- **Active response (optional, decided in Phase 5):** Wazuh can block a source automatically. I note whether to turn it on.

## 7. Clean up and verify

- Remove every temporary account (`labtest`, `evil`), temporary firewall rule, and the temporary SSH password setting.
- Re-run the Phase 2 segmentation checks to confirm the DMZ still cannot reach the LAN except for the two agent rules, and that SSH from the attacker zone is blocked again.
- Confirm the hardened settings on ubuntu-web are back (UFW rules, key-only SSH), and that fail2ban has no stale bans.

![Cleanup verified](../screenshots/phase4-cleanup-verified.png)
*Temporary accounts and rules removed, firewall back to the intended set.*

## Backups

| Item | Method | Status |
|---|---|---|
| winserver (before Phase 4) | Shut down, copy qcow2 (`winserver-phase3-done.qcow2`) | [ ] |
| ubuntu-web (before Phase 4) | Shut down, copy qcow2 (`ubuntu-web-phase3-done.qcow2`) | [ ] |
| opnsense | libvirt snapshot `phase4-start` | [ ] |
| wazuh (after setup) | Shut down, copy qcow2 (`wazuh-phase4-done.qcow2`) | [ ] |

## Problems and fixes

*Filled in as problems come up during the phase.*

## Result and takeaway

*(Write at the end: what Wazuh detected, how fast, what it missed, what I tuned, and what the firewall caught on its own.)*

## Limitations

- Everything runs on one laptop, so timing and volume are not like a real network.
- The attacks are single, deliberate, noisy actions. Real attackers are quieter and slower, and would try to evade these same detections.
- Wazuh's default rules were used with little tuning, so some alerts are noisy and some real activity may be missed.
- A missed alert in the lab is a finding, not a failure, and I record it as one.
- The attacks only cover the exposed web service and local accounts. There is no domain, phishing, or lateral movement in scope.

## Next: Phase 5, Incident Response

Pick one attack from this phase (the SSH brute force is a good one) and handle it end to end: confirm it, preserve the evidence, contain it at the firewall, recover from backup, and write the report.
