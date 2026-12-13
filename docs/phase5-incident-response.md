# Phase 5: Incident Response

**Goal:** Handle the alerts from Phase 4 as a real incident: confirm what happened, contain it, clean up, recover, and write the report a manager would need. The point is a repeatable process, not just a fix.

**Security+ (SY0-701) objectives practiced:** 2.4 (indicators of malicious activity), 4.4 (alerting and monitoring), 4.8 (incident response: process, root cause analysis, lessons learned), 4.9 (log data and other data sources for investigations), 3.4 (resilience and recovery, backups)

## Progress

- [x] Incident response plan written (roles, severity levels, steps)
- [x] Alerts from Phase 4 triaged and treated as one incident
- [x] Evidence preserved with checksums
- [x] Timeline built from the logs (UTC)
- [x] Containment carried out and verified
- [x] Eradication carried out and checked
- [x] Clean backup taken, recovery time measured, recovery verified
- [x] Incident report written
- [x] Lessons learned turned into changes (done or listed)

**Order of work:** the plan first (section 1), then the incident steps in order (sections 2 to 6), then the report.

## Lab inventory

| VM | OS | Zone | IP | Role in Phase 5 |
|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | Containment point, firewall logs as evidence |
| wazuh | Ubuntu Server 26.04 | LAN | 10.0.10.251 | Alerts and log source |
| winserver-dc | Windows Server 2025 | LAN | 10.0.10.250 | Admin workstation for the response |
| ubuntu-web | Ubuntu Server 26.04.1 LTS | DMZ | 10.0.20.10 | Affected system |
| kali-attacker | Kali Linux 2026.3 | Attacker | 10.0.30.10 | Source of the activity being investigated |

## Network layout

![Network diagram](../screenshots/Network-diagram.png)

## Decisions

- **Use NIST's four phases** (preparation, detection and analysis, containment/eradication/recovery, post-incident activity) as the structure, because they are the standard reference and map to the Security+ objectives.
- **Treat the Phase 4 activity from 10.0.30.10 as one multi-stage campaign** (recon, SSH brute force, SQL injection, XSS, web scan) rather than five separate alerts. A real attacker works in stages, and correlating them by source address is part of the analysis. The Windows lockout and file-tampering tests were run locally on the LAN and DMZ hosts, not from Kali, so they are out of scope for this incident.
- **Preserve evidence before changing anything.** Logs are copied and hashed first, then the system is changed.
- **Eradicate in place instead of restoring from backup.** The only existing backup of ubuntu-web was from Phase 2 (see the recovery-point finding in section 5). Restoring it would have undone Phase 3 and Phase 4 work, so I cleaned the live system, then took a fresh known-good backup and measured how long a restore would take.
- **All timestamps in UTC.** ubuntu-web logs in UTC, while the Wazuh dashboard and Kali show Pacific time (UTC-8). Mixing them makes a timeline wrong by eight hours.

## 1. Preparation: the incident response plan

A one-page plan, written before handling the incident:

| Item | My lab's answer |
|---|---|
| Who responds | Me (all roles in the lab), with the role names kept so the plan scales: incident lead, analyst, system owner |
| Severity levels | Low: alert only. Medium: confirmed hostile activity, no impact. High: confirmed compromise or data exposure |
| Where evidence lives | Wazuh alerts, `/var/log` and the systemd journal on the affected host, OPNsense firewall log |
| Contain by | Block the source at the firewall (top of the rule list), then isolate the VM from the network if the host itself is compromised |
| Recover from | Disk backups in `/var/lib/libvirt/images/` (check one exists and is recent before relying on it) |
| Who gets told | In a business: the owner and IT contact. In the lab: noted in this report |

## 2. Detection and analysis

**What happened:** a single host in the attacker zone, **10.0.30.10**, ran a staged attack on the DMZ web server **ubuntu-web (10.0.20.10)**: a port scan, an SSH brute force, SQL injection and cross-site scripting against DVWA, then a Nikto scan. Wazuh raised **13,023 alerts** from this source on the ubuntu-web agent. **1,375** of them were above level 5 once Nikto's repeated "multiple 400 errors" rule (31151) was filtered out.

**Did it succeed?**

| Stage | Outcome |
|---|---|
| Port scan | Blocked: only 80 and 443 reachable |
| SSH brute force | **Failed.** fail2ban banned the source; the systemd journal shows **0** accepted logins from 10.0.30.10. Every successful login came from the admin workstation (10.0.10.250) with a public key |
| SQL injection | **Succeeded.** Dumped every DVWA username and MD5 password hash |
| Stored XSS | **Succeeded.** Two copies of `<script>alert(document.cookie)</script>` saved in the guestbook, running for every visitor |
| Nikto | Ran, found 4 minor issues |

**Second source:** the Wazuh alerts were confirmed in the host's own logs (Apache access log: 17,256 requests from 10.0.30.10; auth log: 42 failed or invalid SSH logins) and in the DVWA database, where the stored XSS payload was still sitting.

**Severity: High.** The plan defines High as confirmed compromise or data exposure. The SQL injection exposed the application's credential store, and the stored XSS left persistent malicious content on the site. The operating system itself was not compromised (no shell, no new accounts, no persistence; see section 5).

**Indicators of compromise:**

| Type | Value |
|---|---|
| Source address | 10.0.30.10 |
| Target | 10.0.20.10, TCP 22, 80, 443 |
| Targeted account | `labtest` (SSH, Phase 4 throwaway) |
| Targeted URLs | `/dvwa/vulnerabilities/sqli/`, `/dvwa/vulnerabilities/xss_s/`, `/dvwa/vulnerabilities/xss_r/` |
| Payloads | `1' OR '1'='1`, `1' UNION SELECT user, password FROM users -- -`, `<script>alert(document.cookie)</script>` |
| Tools | nmap, hydra, sqlmap, Nikto |
| Wazuh rules | 5718 / 5710 sshd denied or non-existent user, 31103 / 31171 SQL injection attempt, 31105 XSS attempt, 31154 multiple XSS attempts, 31151 multiple 400 errors |

![Alert triage](../screenshots/phase5-alert-triage.png)
*Wazuh events from 10.0.30.10 above level 5, oldest first. The first meaningful alert is SQL injection.*

## 3. Preserve the evidence

Before changing the affected system, I copied the relevant logs and hashed them so I can show they were not altered. I also dumped the guestbook table, because the stored payload itself is evidence and the eradication step would delete it.

```bash
mkdir -p ~/incident-evidence
sudo cp /var/log/auth.log /var/log/apache2/access.log ~/incident-evidence/
sudo chown $USER:$USER ~/incident-evidence/*
sha256sum ~/incident-evidence/* | tee ~/incident-evidence/SHA256SUMS
sudo mysqldump dvwa guestbook > ~/incident-evidence/guestbook-pre-eradication.sql
sha256sum ~/incident-evidence/guestbook-pre-eradication.sql >> ~/incident-evidence/SHA256SUMS
sha256sum -c ~/incident-evidence/SHA256SUMS
```

**Chain of custody** (collected by me, on ubuntu-web, over SSH from winserver):

| Item | Collected from | When (UTC) | SHA-256 |
|---|---|---|---|
| `access.log` | `/var/log/apache2/access.log` | Dec 13, 06:35:37 | `240d5917b59c674ae982689fd9aa232e113b491b49f9ebd124a7cec97338ef27` |
| `auth.log` | `/var/log/auth.log` | Dec 13, 06:35:37 | `72550af71bc7503c7da0b1a06fa95383de472df50f0093dfb61b21c3695d09d4` |
| `guestbook-pre-eradication.sql` | DVWA database, `guestbook` table | Dec 13, 06:58:49 | `8ef260f596442899b339150aa9dc8fb168c7def983a52586e6363b21a2bdd212` |
| `SHA256SUMS` manifest | All three hashes, verified with `sha256sum -c` | Dec 13, 07:04:35 | n/a |
| Wazuh alerts | Wazuh indexer (left in place, screenshots) | Dec 13, ~08:10 | n/a |
| Firewall log | OPNsense Live View (screenshot) | Dec 13, 06:50 | n/a |

![Evidence hashes](../screenshots/phase5-evidence-hashes.png)
*Logs copied and hashed before any change.*

![Evidence verified](../screenshots/phase5-evidence-verify.png)
*The guestbook dump added to the manifest, and all three files still matching their hashes.*

![Stored XSS payload](../screenshots/phase5-xss-before.png)
*The two stored XSS payloads (rows 2 and 3) in the DVWA database, captured before eradication.*

## 4. Timeline

All times UTC. Phase 4 attack times come from Wazuh (dashboard shows Pacific, so add 8 hours).

| Time (UTC) | Source | Event | Meaning |
|---|---|---|---|
| Dec 12, before 07:13 | OPNsense log | Port scan from 10.0.30.10, all ports except 80/443 blocked (firewall only, no SIEM alert) | Reconnaissance |
| Dec 12, 07:13:27 – 07:13:29 | Wazuh 5718 / 5710, auth.log | 10 SSH failures in 2 seconds ("denied user", "non-existent user"), then fail2ban ban | Brute force, failed |
| Dec 12, 07:28:17 – ~07:33 | Wazuh 31103 / 31171, access.log | SQL injection alerts from the manual injection and sqlmap (220 SQLi alerts in total, including Nikto's later probes) | Credential store dumped |
| Dec 12, 07:38:36 and 07:39:07 | access.log, DVWA DB | Two POSTs to `/dvwa/vulnerabilities/xss_s/` from 10.0.30.10 store the payload (POST body, no alert) | Persistent malicious content |
| Dec 12, 07:42:35 | access.log | Reflected XSS: `<script>` in the URL of `/dvwa/vulnerabilities/xss_r/` | XSS confirmed in a second form |
| Dec 12, 07:47:17 – 07:48:29 | Wazuh 31151 / 31105 / 31154 / 31103, access.log | Nikto: 8,216 requests; 847 "multiple 400 errors", 500 XSS and some SQLi alerts | Automated web scan |
| Dec 13, 06:35:37 | ubuntu-web | `access.log` and `auth.log` copied and hashed | Evidence preserved |
| Dec 13, before 06:47 | OPNsense | "IR containment – block attacker" rule added at top of OPT2, snapshot `ir-containment` | Containment |
| Dec 13, 06:47 | Kali | nmap shows 80 and 443 `filtered` | Containment verified from attacker side |
| Dec 13, 06:49 – 06:50 | OPNsense Live View | All traffic from 10.0.30.10 blocked by the IR rule | Containment verified at firewall |
| Dec 13, 06:58:49 | ubuntu-web | Guestbook table (stored XSS payload) dumped | Evidence preserved |
| Dec 13, 07:04:35 | ubuntu-web | Guestbook hash added; all three hashes verified | Evidence integrity checked |
| Dec 13, ~07:16 – 07:29 | ubuntu-web | Persistence sweep: clean. `.git` and `config.inc.php.bak` found exposed | Eradication scoping |
| Dec 13, 07:39 | winserver | Apache block rule applied, both now 404 / 403 | Exposure fixed |
| Dec 13, ~07:43 | ubuntu-web | DVWA database reset, guestbook clean | Eradication complete |
| Dec 13, ~07:45 | Host | ubuntu-web shut down, clean backup taken (6.4 s) | Recovery point |
| Dec 13, ~07:49 | winserver | ubuntu-web back on 443, under 25 s after start | Recovery |
| Dec 13, 07:51 | winserver | 80/443 up, key-only SSH, services and agent active | Recovery verified |

**Time to detect:** Wazuh alerted on the web attacks and SSH failures in real time (Phase 4 recorded each alert appearing as the attack ran). Nikto's first alert came at 07:47:17 and its first XSS alert 3 seconds later. Nikto's own run took about 7 seconds, but its alerts kept arriving until 07:48:29, likely because the agent works through a burst that large at a limited rate. The port scan was only visible in the firewall log.

**The whole campaign took about 35 minutes** (07:13 to 07:48 UTC), and Wazuh raised 13,023 alerts on it.

**Time to contain:** about a day from the first attack to the block rule. In a real incident this would be minutes, but here the attacks were run in Phase 4 and the response started in Phase 5. The number that matters is detection, which was immediate.

## 5. Containment, eradication and recovery

### Containment

**Short-term containment:** added a block rule at the **top** of the OPT2 (attacker zone) rules, source `10.0.30.10`, any destination, labelled **"IR containment – block attacker"**. OPNsense matches top-down, so it has to sit above every allow rule. Took the OPNsense snapshot `ir-containment` first.

**Verified from both sides:** the firewall log shows every packet from 10.0.30.10 blocked by that rule (including the attacker's DNS lookups to its own gateway), and nmap from Kali now shows 80 and 443 as `filtered`.

**Host isolation: not needed.** The persistence sweep (below) found no sign the operating system was compromised, so the web server stayed on the network. The `virsh domif-setlink ubuntu-web <interface> down` step stays in the plan for the case where the host itself is compromised.

![Containment rule](../screenshots/phase5-containment-rule.png)
*The containment rule at the top of the OPT2 rules.*

![Containment verified in the firewall log](../screenshots/phase5-containment-verified.png)
*OPNsense Live View: every packet from 10.0.30.10 blocked by "IR containment – block attacker".*

![Containment verified from Kali](../screenshots/phase5-containment-kali.png)
*From Kali: 80 and 443 now `filtered`.*

### Eradication

**1. Persistence sweep.** Before cleaning, I checked whether the attacker left anything behind:

```bash
ls -la /var/www/html/dvwa/hackable/uploads/
sudo find /var/www -type f -newermt "2026-12-10 00:56" -ls
cut -c1-60 ~/.ssh/authorized_keys
awk -F: '$3>=1000 {print $1}' /etc/passwd
crontab -l; sudo crontab -l
sudo journalctl -u ssh --since "2026-12-10" --no-pager | grep "Accepted" | tail -n 5
sudo journalctl -u ssh --since "2026-12-10" --no-pager | grep -c "Accepted.*10.0.30.10"
```

| Check | Result |
|---|---|
| Upload folder | Only DVWA's stock `dvwa_email.png`: no webshell |
| Web files changed since the DVWA install | Only `config/config.inc.php.bak` (my own leftover from setup) |
| SSH keys | One key, the admin workstation's |
| Local users | `tree` and `nobody` only: no attacker or leftover test accounts |
| Cron | None for any user |
| Successful SSH logins | Only `publickey for tree from 10.0.10.250`; **0** from 10.0.30.10 |
| Database exposure | MariaDB listens on `127.0.0.1:3306` only |

![Persistence check](../screenshots/phase5-persistence-check.png)
*No webshell, no new users, no cron, no successful logins from the attacker.*

**2. A pre-existing exposure found during the sweep.** Two files in the web root could be downloaded by anyone:

- `/dvwa/.git/config`: the web server was serving its source repository.
- `/dvwa/config/config.inc.php.bak`: a backup of the DVWA config, including the database credentials, returned **200**.

This was not something the attacker did; it was a weakness the investigation uncovered. Severity is **Low** here because MariaDB only listens on localhost, so the leaked credentials cannot be used from another machine. On a real server it would be serious.

**Fix:** blocked the whole class of files in Apache, not just these two, and deleted the backup file:

```apache
# /etc/apache2/conf-available/block-files.conf
RedirectMatch 404 /\.git
<FilesMatch "\.(bak|old|swp|sql|dist)$">
Require all denied
</FilesMatch>
```
```bash
sudo a2enconf block-files
sudo apache2ctl configtest   # Syntax OK
sudo systemctl reload apache2
sudo rm /var/www/html/dvwa/config/config.inc.php.bak
```

Re-tested from winserver: `.git/config` returns **404**, the `.bak` returns **403**, and `login.php` still returns **200**.

![Exposure found](../screenshots/phase5-exposure-found.png)
*Before: `.git/config` readable and the config backup returning 200.*

![Exposure fix applied](../screenshots/phase5-exposure-fix-applied.png)
*The Apache rule written, enabled and syntax-checked.*

![Exposure fixed](../screenshots/phase5-exposure-fixed.png)
*After: 404 and 403 for the sensitive files, 200 for the site.*

**3. Remove the stored XSS.** DVWA's **Setup → Create / Reset Database**, from winserver. This deletes the stored payloads and puts the DVWA accounts back to their defaults, then I set DVWA security back to **low** for the lab. The guestbook now holds only the stock test comment.

In a real business the equivalent would be deleting the malicious records and forcing a password reset for every account whose hash was dumped by the SQL injection.

![DVWA reset](../screenshots/phase5-dvwa-reset.png)
*DVWA database reset.*

![XSS eradicated](../screenshots/phase5-xss-eradicated.png)
*After: only the stock comment remains. Compare with the before shot in section 3.*

### Recovery

**Recovery-point finding.** The plan said to recover from a disk backup, but when I went to use one, the newest backup of ubuntu-web was `ubuntu-web-phase2-done.qcow2` from **Dec 9**. The Phase 3 and Phase 4 backups listed in the Phase 4 doc were never taken. Restoring the Dec 9 copy would have:

- brought back the self-signed certificate, so the Phase 3 Nessus finding would return, and
- removed the Wazuh agent enrollment, leaving the web server **unmonitored** without any alert saying so.

That is a recovery point of about three days, plus a silent loss of detection. It is the most useful finding of this phase: a backup that exists is not the same as a backup that is current.

**Clean backup and recovery time.** After eradication I shut ubuntu-web down and took a new known-good copy, timed it, and hashed it:

```bash
virsh shutdown ubuntu-web
virsh domstate ubuntu-web        # wait for "shut off"
sudo -v                          # unlock sudo first, so the password prompt is not timed
time sudo cp --sparse=always /var/lib/libvirt/images/ubuntu-web.qcow2 \
  /var/lib/libvirt/images/ubuntu-web-phase5-clean.qcow2
sudo sha256sum /var/lib/libvirt/images/ubuntu-web-phase5-clean.qcow2
```

Then measured how long the server takes to answer on 443 after starting. On winserver, this loop runs until the port answers, started just before `virsh start ubuntu-web` on the host:

```powershell
$s=Get-Date; while(!(Test-NetConnection 10.0.20.10 -Port 443).TcpTestSucceeded){}; (Get-Date)-$s
```

| Part | Time |
|---|---|
| Disk copy (a restore is the same copy in reverse) | **6.4 s** |
| Start to web server answering on 443 | **under 25 s** (one failed check, each check takes about 20 s, so this is an upper bound) |
| **Recovery time (RTO)** | **about 32 s** |

Two runs of the copy produced the same hash (`612e7a01cb7d8a9b35c88821a992defb53fb8eb7ea4a28b3ec538d7e0659fe32`), so the backup is consistent.

![Backup and RTO](../screenshots/phase5-backup-rto.png)
*The timed copy with no password prompt inside the timing, and the backup's hash.*

![Boot to service](../screenshots/phase5-boot-to-service.png)
*Time from `virsh start` to the web server answering on 443.*

**Recovery verified** from winserver after the restart:

| Check | Result |
|---|---|
| `Test-NetConnection 10.0.20.10 -Port 80` / `443` | Both `True` |
| `ssh -o PubkeyAuthentication=no tree@10.0.20.10` | `Permission denied (publickey)` |
| `ssh tree@10.0.20.10` | Logs in with the key |
| `systemctl is-active apache2 wazuh-agent` | `active`, `active` |
| `ufw status` | `active` |
| Wazuh Agents page | ubuntu-web **Active** |
| Containment rule | Still in place (kept until the post-incident review is closed) |

![Recovery verified](../screenshots/phase5-recovery-verified-1.png)
*Ports 80 and 443 reachable, password login refused, key login working.*

![Services verified](../screenshots/phase5-recovery-verified-2.png)
*Apache, the Wazuh agent and UFW all active.*

![Agent active](../screenshots/phase5-agents-active.png)
*The ubuntu-web agent reporting again after the restart.*

## 6. Post-incident review

- **Root cause:** the web application (DVWA, deliberately set to low security) does not validate input, so SQL injection and stored XSS worked. The network design limited the damage: the attacker could only reach the two web ports, and could not reach SSH without temporary rules.
- **What worked:**
  - Wazuh alerted on the SQL injection, Nikto and SSH failures in real time.
  - fail2ban and key-only SSH stopped the brute force, and the journal proves no login succeeded.
  - Network segmentation meant one firewall rule was enough to contain the attacker completely.
  - Hashing the evidence before touching the system kept the investigation clean.
- **What did not:**
  - The stored XSS was never alerted (payload in the POST body, which the access log does not record).
  - The port scan only shows in the firewall log, not in the SIEM.
  - The SSH brute force raised only ten level-5 alerts. fail2ban banned the source within two seconds, before Wazuh's brute-force correlation rule had enough failures to fire, so the SIEM never labelled it as a brute force.
  - The backup the plan relied on did not exist.
  - Successful SSH logins appear in the systemd journal but not in `auth.log`, which is the file the Wazuh agent reads. A successful attacker login might not reach the SIEM.
  - The investigation found two sensitive files exposed on the web server that no scan had flagged.

| Lesson | Change | Status |
|---|---|---|
| Backups were three days stale and the plan did not check | New clean backup `ubuntu-web-phase5-clean.qcow2`; take a backup after every phase; check backups exist as part of preparation | Backup done; schedule in Phase 6 |
| `.git` and `.bak` files served from the web root | Apache rule blocking `.git` and backup file types; leftover file deleted | Done |
| Stored XSS (POST body) not detected | Request-body inspection or a WAF (ModSecurity) in front of production web apps; left off DVWA on purpose | Listed (Phase 6) |
| Port scan invisible to the SIEM | Forward OPNsense syslog to Wazuh | Listed (Phase 6) |
| SSH brute force never reached a high-severity alert | Alert on fail2ban bans (its log as a Wazuh source), so a ban itself is the high-severity signal | Listed (Phase 6) |
| Successful SSH logins only in the journal | Add the systemd journal as a log source for the ubuntu-web agent, then test that a login raises an alert | Listed (Phase 6) |
| 3 pending updates found at recovery | Make patching a step in the recovery checklist | Listed |
| Logs in UTC, dashboard in Pacific | Timeline written in UTC; time zone noted on every source | Done |
| Containment is by IP address only | An attacker can change address; in production, pair the block with alerts on new sources hitting the same URLs | Listed |

## Backups

| Item | Method | Status |
|---|---|---|
| ubuntu-web (known-good, after eradication) | Shut down, copy qcow2 (`ubuntu-web-phase5-clean.qcow2`), SHA-256 recorded | Done |
| ubuntu-web (older) | `ubuntu-web-phase2-done.qcow2`, Dec 9 | Exists, but stale (see recovery-point finding) |
| Evidence folder | Hashed logs and DB dump in `~/incident-evidence/` with `SHA256SUMS` | Done |
| OPNsense snapshot | `ir-containment`, before the containment rule | Done |

## Problems and fixes

**`last` command missing**
- **Symptom:** `last` returned "command not found" on Ubuntu 26.04.
- **Fix:** read logins from the systemd journal instead: `journalctl -u ssh | grep Accepted`. That also showed that successful logins are not in `auth.log` (now a lesson learned).

**Recovery time included my password typing**
- **Symptom:** the first timed copy reported 10.8 s, but the `sudo` password prompt appeared inside the timing.
- **Fix:** ran `sudo -v` first so sudo was already unlocked, then re-timed: 6.4 s. The matching hash confirmed it was the same copy.

**Boot timing is coarse**
- **Symptom:** `Test-NetConnection` takes about 20 seconds to give up on each failed attempt, so the boot-to-service time can only be measured to within about 20 seconds.
- **Fix:** recorded it as "under 25 s" rather than an exact number.

**Wrong path tested on the first re-check**
- **Symptom:** after the Apache fix, the `.bak` check returned 404, but I had typed `/dvwa/.git/config.inc.php.bak`, which would return 404 either way.
- **Fix:** re-tested the real path, `/dvwa/config/config.inc.php.bak`: 403. Lesson: a passing test only counts if it tests the right thing.

**Interrupted Wazuh agent reinstall after recovery**
- **Symptom:** a Wazuh agent install command from my shell history ran on ubuntu-web after recovery (Dec 13, 07:55 UTC). I stopped it with Ctrl+C during setup, and dpkg reported `old wazuh-agent package postinst maintainer script subprocess was interrupted`, leaving the package half-configured.
- **Fix:** finished the interrupted setup and restarted the agent, then checked the package state and the dashboard:
  ```bash
  sudo dpkg --configure -a
  sudo systemctl restart wazuh-agent
  dpkg -l wazuh-agent | tail -1      # should start with "ii"
  systemctl is-active wazuh-agent
  ```
  The clean backup was taken at 07:45, before this, so it is not affected. **Lesson:** check before re-running a command from history on a production box.

**Could not paste into the VMs**
- **Symptom:** no clipboard between the host and the VMs.
- **Fix:** typed short commands, and used `vim` to write the Apache config instead of a long `tee` command.

## Result and takeaway

One attacker address, 10.0.30.10, ran a five-stage attack on the DMZ web server. Wazuh detected the web attacks and SSH failures in real time. The SQL injection exposed the application's password hashes and the stored XSS left malicious content on the site, but the brute force failed and the operating system was never compromised.

I preserved and hashed the evidence, then contained the attacker with one firewall rule, verified from both the firewall and the attacker's side. Eradication removed the stored payloads, confirmed there was no persistence, and fixed two exposed sensitive files the investigation turned up. A clean backup now exists, and the measured recovery time for the web server is **about 32 seconds**.

The most important finding was not about the attack: the backup the plan depended on was three days old, and restoring it would have quietly switched off monitoring on the web server. Recovery planning only works if the backups are checked, and that feeds directly into Phase 6.

## Limitations

- A lab incident is staged, so timing and pressure are not realistic. The response started about a day after the attacks.
- A single analyst plays every role, so there is no real escalation or communication practice.
- The restore uses a full disk copy, which is slower and cruder than what a business would use, and the copy was measured with the file likely in the host's cache, so a cold restore would be slower.
- Eradication meant resetting a deliberately vulnerable app. A real application would need the vulnerable code fixed, not just the data cleaned.

## Next: Phase 6, Governance and Risk

Turn what the lab showed into a risk register, short policies and a final report that a small business owner could read. The recovery-point finding, the monitoring gaps and the RTO from this phase are the main inputs.
