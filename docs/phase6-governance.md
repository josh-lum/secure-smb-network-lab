# Phase 6: Governance, Risk and Compliance

**Goal:** Turn the technical work into what a business actually needs: a list of assets and risks, a few short policies, a mapping of the controls I built to standard frameworks, recovery targets checked against real numbers, and a final report a non-technical owner can read.

**Security+ (SY0-701) objectives practiced:** 1.1 (categories and types of security controls), 3.4 (resilience and recovery: backups, recovery time), 5.1 (security governance: policies), 5.2 (risk management), 5.4 (security compliance), 5.5 (audits and assessments), 5.6 (security awareness)

## Progress

- [x] Asset inventory with data classification
- [x] Risk assessment and risk register
- [x] Policies written (`docs/policies/`)
- [x] Controls mapped to NIST CSF 2.0 and CIS Controls v8.1
- [x] Business impact and recovery numbers recorded
- [x] Security awareness guide written
- [x] Final report for the business owner
- [ ] Repository cleaned up and documentation checked (section 8)

**Order of work:** sections 1 and 2 first, since the policies and the mapping depend on them. Sections 3 to 7 can be done in any order. Section 8 last.

## Lab inventory

This phase is documentation, so the lab itself does not change. The assets are the lab's:

| Asset | Type | Zone | Role in the business |
|---|---|---|---|
| opnsense | Firewall | All zones | Controls all traffic between zones |
| wazuh | Monitoring server (SIEM) | LAN | Collects security logs and raises alerts |
| winserver-dc | Windows server | LAN | Admin workstation, vulnerability scanner (Nessus) |
| ubuntu-web | Web server | DMZ | Public website, the only system exposed to outsiders |
| kali-attacker | Test machine | Attacker | Stands in for an outside attacker |

## Network layout

![Network diagram after Phase 5](../screenshots/Network-diagram-phase5.png)

*The lab as it stands after Phase 5: the attacker zone is contained, and the web server has been cleaned and backed up. The earlier state is in [Network-diagram.png](../screenshots/Network-diagram.png).*

## Decisions

- **Two frameworks, two jobs.** **NIST Cybersecurity Framework (CSF) 2.0** is the backbone: its six functions (Govern, Identify, Protect, Detect, Respond, Recover) organize this phase and show the big picture. **CIS Controls v8.1** is the detailed mapping: each lab control gets a specific CIS Safeguard number, because the Safeguards are concrete enough to check. Both are free and widely used by small businesses.
- **Write for a small business.** I treat the lab as a small business (around ten staff, one public website, one office network, no dedicated security staff). One page per policy.
- **Use real numbers from the lab**, not invented ones: Lynis scores, scan findings, detection results, and the recovery time measured in Phase 5. Where a number is a business choice (a recovery target), it is labelled as my assumption.
- **Phase 5's follow-up fixes are recorded, not built.** Forwarding firewall logs to Wazuh, collecting the systemd journal and alerting on fail2ban bans go into the risk register as planned treatments with owners. That keeps this phase to documentation.

## 1. Asset inventory and data classification

Three levels: **Public** (meant to be seen; integrity and availability matter, confidentiality does not), **Internal** (for staff and IT, mild harm if exposed), **Confidential** (would let someone attack or impersonate the business if exposed).

| Asset | Data held | Classification | Why | Who is affected if lost |
|---|---|---|---|---|
| ubuntu-web | Website content; the web app's database (user accounts and password hashes) | **Confidential** (database), Public (pages) | Phase 4 showed the database can be dumped through the web app, and it holds credentials | Customers, reputation |
| winserver-dc | Admin credentials, scan results, internal files | Confidential | Scan results are a map of every weakness; admin access reaches everything | The business |
| wazuh | Security logs and alerts from every host | Confidential | Logs show who logs in from where, and an attacker who can edit them can hide | The business, any investigation |
| opnsense | Firewall rules and configuration | Confidential | The rule set tells an attacker exactly what is and is not allowed | Everyone behind it |
| Backups (`/var/lib/libvirt/images/`) | Full copies of every disk | Confidential | A backup holds everything the original holds | The business |
| Incident evidence (`~/incident-evidence/`) | Logs, the stored attack payload, hashes | Confidential | Needed intact for any investigation or legal step | The business |

**Finding:** the web server is the only asset in the public zone, but it is not a "public" asset. Its database holds credentials. Classifying by data, not by zone, is what puts it in the right bucket.

## 2. Risk assessment and risk register

Each risk is scored for **likelihood** and **impact** from 1 (low) to 5 (high). **Score = likelihood × impact**: 15 and above is High, 8 to 14 Medium, below 8 Low. Scores are my judgment, informed by what the lab showed.

Treatments: **mitigate** (reduce it), **accept** (document it and live with it), **transfer** (insurance, a provider), **avoid** (stop doing the risky thing). Every accepted risk has a reason and an owner. Owners are roles: **Owner** (the business owner) and **IT** (the IT contact, me in the lab).

| ID | Asset | Threat | Weakness (evidence) | L | I | Score | Treatment | Owner | Residual |
|---|---|---|---|---|---|---|---|---|---|
| R1 | ubuntu-web | Web application attack | App does not validate input: SQLi dumped every password hash, stored XSS persisted (P4, P5) | 5 | 4 | **20 High** | **Accept in the lab** (DVWA is deliberately vulnerable, contained by segmentation). In a business: **mitigate** by fixing the code and adding a WAF | IT | High (lab) |
| R2 | ubuntu-web | Attack hidden in request bodies | Log-based detection never sees POST bodies; stored XSS raised no alert (P4) | 4 | 3 | **12 Med** | Mitigate: request-body inspection or a WAF (ModSecurity) in front of production apps | IT | Low after fix |
| R3 | All | Data loss, failed recovery | Backups manual and irregular; the newest web server backup was 3 days old during the incident; all copies on the same disk (P5) | 3 | 5 | **15 High** | Mitigate: backup after every change (done), scheduled backups, one copy off the host | IT | Medium |
| R4 | All | Hardware failure | The whole network runs on one laptop | 2 | 5 | **10 Med** | Accept (lab). In a business: mitigate with a second host or transfer to a cloud backup provider | Owner | Medium |
| R5 | All | Missing multi-factor authentication | Firewall GUI, Wazuh dashboard and Windows admin use passwords only | 3 | 4 | **12 Med** | Mitigate: MFA on admin access, starting with the firewall | IT | Low after fix |
| R6 | ubuntu-web | Successful break-in not seen by the SIEM | Successful SSH logins appear only in the systemd journal, which the agent does not read; the brute force never reached a high alert (P5) | 3 | 4 | **12 Med** | Mitigate: collect the journal and the fail2ban log in Wazuh, then test that a login alerts | IT | Low after fix |
| R7 | ubuntu-web | Unpatched software | 3 updates pending at recovery (P5); unattended upgrades cover security updates only | 3 | 4 | **12 Med** | Mitigate: patch policy with deadlines; patching added to the recovery checklist | IT | Low |
| R8 | People | Phishing and social engineering | Not covered by the lab at all | 4 | 4 | **16 High** | Mitigate: awareness guide and yearly training (section 6) | Owner | Medium |
| R9 | opnsense | Admin access from any LAN host | OPNsense's anti-lockout rule always allows the GUI from the LAN, ahead of my admin-only rule (P2) | 2 | 5 | **10 Med** | **Accept**, reason: it prevents locking out the only admin, and the LAN is small. Revisit when MFA (R5) is in place | IT | Medium |
| R10 | Network | Reconnaissance not seen by the SIEM | Port scans show only in the firewall log, not in Wazuh (P4) | 4 | 2 | **8 Med** | Mitigate: forward OPNsense syslog to Wazuh | IT | Low after fix |
| R11 | Network | Attacker returns from a new address | Containment blocks one IP address (P5) | 3 | 3 | **9 Med** | Accept, with monitoring: alert on any new source hitting the same pages | IT | Medium |
| R12 | ubuntu-web | Unauthorized SSH access | None left: password login off, key only, fail2ban (P2, P4) | 1 | 5 | **5 Low** | Mitigated | IT | Low |
| R13 | winserver-dc | Password guessing | Was: no minimum length, lockout after 10 tries (P2) | 2 | 4 | **8 Med** | Mitigated: 12-character minimum, lockout after 5 tries for 15 minutes | IT | Low |
| R14 | ubuntu-web | Exposed source and config files | `.git` and a config backup with database credentials were downloadable (P5) | 4 | 3 | **12 Med** | Mitigated: Apache blocks `.git` and backup file types, file deleted | IT | Low |
| R15 | Clients | Certificate warnings, users trained to click through | The internal CA root is trusted only where it was installed (P3) | 3 | 2 | **6 Low** | Accept for now; in a business, push the root to every device by policy | IT | Low |

**What the register shows:** the three High risks are the vulnerable web app (accepted only because this is a lab), backups (R3), and people (R8). Two of the three are not technical. Most of the Medium risks are monitoring gaps that each take under an hour to close.

## 3. Policies

Each is one page: purpose, scope, rules, who is responsible, how it is checked. They are written from what the lab actually does.

| Policy | File | Key rules, taken from the lab |
|---|---|---|
| Acceptable use | [`acceptable-use.md`](policies/acceptable-use.md) | Company systems for business; no unapproved software; report anything odd |
| Password and access control | [`password-access-control.md`](policies/password-access-control.md) | 12+ characters, lockout after 5 tries, key-only SSH, least privilege, MFA for admin access |
| Patch management | [`patch-management.md`](policies/patch-management.md) | Critical patches in 7 days, others in 30, monthly check, scan after patching |
| Backup and recovery | [`backup-recovery.md`](policies/backup-recovery.md) | Backup after every change and on a schedule, hash every copy, one copy off the host, test a restore every quarter |
| Incident response | [`incident-response.md`](policies/incident-response.md) | The Phase 5 plan: severity levels, preserve evidence first, contain at the firewall, review afterwards |
| Change management | [`change-management.md`](policies/change-management.md) | Snapshot or backup first, test after, record it, have a way back |

## 4. Control mapping

**Control type:** preventive, detective, corrective, directive, deterrent, compensating. **Category:** technical, managerial, operational, physical. **CSF 2.0** is shown as function and category (for example `PR.PS` = Protect, Platform Security). **CIS** is the v8.1 Safeguard number.

| Lab control | Phase | Type | Category | CIS v8.1 | NIST CSF 2.0 |
|---|---|---|---|---|---|
| Asset inventory | P6 | Directive | Managerial | 1.1 | ID.AM |
| Data classification | P6 | Directive | Managerial | 3.7 | ID.AM |
| Risk register | P6 | Directive | Managerial | (governance) | GV.RM, ID.RA |
| Policies | P6 | Directive | Managerial | 3.1, 4.1, 7.1, 11.1, 17.4 | GV.PO |
| Network segmentation (LAN, DMZ, attacker zone) | P1 | Preventive | Technical | 12.2 | PR.IR |
| Firewall rules between zones, logged default deny | P1, P2 | Preventive, detective | Technical | 13.4 | PR.IR, DE.CM |
| Host firewalls (UFW, Windows Firewall) | P2 | Preventive | Technical | 4.4, 4.5 | PR.PS |
| SSH: key only, root login off, fail2ban | P2 | Preventive | Technical | 4.1, 4.7 | PR.AA |
| Apache hardening (version hidden, headers, `.git` and backup files blocked) | P2, P5 | Preventive | Technical | 4.1, 4.8 | PR.PS |
| Windows password and lockout policy | P2 | Preventive | Technical | 5.2 | PR.AA |
| Patching and unattended security updates | P2 | Corrective | Technical | 7.3 | PR.PS |
| Lynis audit (56 → 75) | P2 | Detective | Technical | 4.1 | ID.RA |
| Credentialed vulnerability scans (Nessus) | P3 | Detective | Technical | 7.1, 7.5 | ID.RA |
| Certificate finding fixed with an internal CA | P3 | Corrective | Technical | 7.7 | PR.DS |
| auditd rules on account and SSH files | P2 | Detective | Technical | 8.5 | DE.CM |
| Wazuh: central log collection | P4 | Detective | Technical | 8.2, 8.9 | DE.CM |
| Wazuh: alerting and review | P4 | Detective | Technical | 13.1, 8.11 | DE.AE |
| Controlled attack simulation | P4 | Detective | Operational | 18 (Penetration Testing) | ID.IM |
| Incident response plan and roles | P5 | Corrective | Managerial | 17.1, 17.4 | RS.MA |
| Evidence preserved and hashed | P5 | Corrective | Operational | 17.4 | RS.AN |
| Containment rule at the firewall | P5 | Corrective | Technical | 13.4 | RS.MI |
| Post-incident review | P5 | Corrective | Managerial | 17.8 | ID.IM |
| Disk backups with hashes, timed restore | P1, P5 | Corrective (recovery) | Operational | 11.1, 11.3, 11.5 | PR.DS, RC.RP |
| Snapshot before every change | All | Preventive | Operational | 4.1 | PR.PS |
| Security awareness guide | P6 | Directive | Operational | 14.1, 14.2 | PR.AT |

**Coverage by CSF function:**

| Function | Strength | Evidence | Main gap |
|---|---|---|---|
| Govern | Written in this phase | Policies, risk register, owners | Policies not yet tested against real staff |
| Identify | Good | Inventory, classification, Lynis, Nessus | No software inventory (CIS 2.1) |
| Protect | Strong | Segmentation, firewalls, hardening, lockout | No MFA (R5); the app itself is vulnerable (R1) |
| Detect | Good, with gaps | 13,023 alerts on the Phase 4 campaign | POST bodies, recon and successful logins not in the SIEM (R2, R6, R10) |
| Respond | Tested once | Full Phase 5 incident handled end to end | Containment by IP only (R11) |
| Recover | Tested once | Measured RTO about 32 s | Backups were stale (R3) |

**Note:** this mapping shows alignment with the frameworks, not certification. A Safeguard is listed where a lab control meets its intent, even if a business would implement it more fully (for example, automated rather than manual backups for CIS 11.2).

## 5. Business impact and recovery

The website is the business's public face but not its till, so a short outage is tolerable and losing a day of content changes is annoying, not fatal. These targets are **my assumption** for a small business and should be set with the owner:

| Question | Answer |
|---|---|
| How long can the website be down before it hurts? | **RTO target: 4 hours** |
| How much data can be lost? | **RPO target: 24 hours** (no more than one day of changes) |
| Measured recovery time (Phase 5) | **About 32 seconds**: 6.4 s disk copy + under 25 s from start to answering on 443 |
| Does the recovery time meet the target? | **Yes**, by a wide margin |
| Actual recovery point during the Phase 5 incident | **About 3 days** (newest backup was from Dec 9) |
| Does the recovery point meet the target? | **No, it did not.** Now met only because a backup was taken right after the incident. Meeting it every day needs scheduled backups (R3) |

**The lesson:** the fast restore made the recovery *time* look excellent, but the recovery *point* was the real failure. A restore is only as good as the newest backup, and nothing checked how old that was.

The measured time is optimistic: one small VM, a copy that was probably still in the host's cache, and no time counted for noticing the problem or deciding to restore. A realistic business figure would add the time to detect and decide, which is why the target stays at hours, not seconds.

## 6. Security awareness

The lab did not cover phishing or attacks on people (R8), so this phase covers them in writing: [`security-awareness.md`](policies/security-awareness.md). It is a one-page staff guide: how to spot phishing, how to report it, passwords and MFA, locking screens, and who to tell. Each tip is linked to a control in the lab, so staff can see why the rule exists.

## 7. Final report

*Written for the business owner, not a technician.*

### What I built and why

A small-business network on one laptop, split into three zones by a firewall: an internal network for staff and servers, a separate zone for the public website, and a zone that stands in for an outside attacker. The point was to show the full security lifecycle on a realistic network: build it, harden it, scan it, attack it, respond to an incident, and then turn the results into decisions a business can make.

### What was found and fixed

| Area | Before | After |
|---|---|---|
| Web server security audit (Lynis) | 56 | **75**, no warnings |
| Vulnerability scan of the web server | 1 finding (self-signed certificate) | Fixed with an internal certificate authority; no missing patches |
| Internal network firewall | Allow everything | Explicit rules, everything else blocked and logged |
| Windows passwords | No minimum length, lockout after 10 tries | 12 characters minimum, lockout after 5 tries |
| Sensitive files on the website | Source code and a config backup downloadable | Blocked |
| Backups | Newest copy 3 days old | Fresh, verified copy; restore measured at about 32 seconds |

### What the monitoring caught

I ran a staged attack from the attacker zone: a port scan, password guessing against the server's remote login, two kinds of web attack, and an automated vulnerability scanner. The monitoring system raised over 13,000 alerts on it, in real time. The password guessing failed: the server only accepts keys, and it banned the attacker within two seconds. The web attacks succeeded against the test application, which is deliberately weak, and I handled that as a real incident: preserved the evidence, blocked the attacker with one firewall rule, cleaned the server and restored service.

### The top remaining risks

1. **Backups are manual.** During the incident, the newest backup was three days old. Restoring it would have quietly turned off monitoring on the web server. *Recommendation:* scheduled backups, with one copy kept off the main machine, and a test restore every quarter.
2. **People are the untested part.** None of this stops someone being tricked by a phishing email. *Recommendation:* a short yearly awareness session using the one-page guide.
3. **Some attacks are invisible to the monitoring.** Attacks hidden inside web form submissions, and a successful remote login, would not raise an alert today. *Recommendation:* about an hour of configuration to close these gaps, and a web application firewall in front of any real website.
4. **Admin accounts rely on passwords alone.** *Recommendation:* turn on two-factor sign-in for the firewall and monitoring dashboards.

### What it costs to keep running

Roughly **two hours a month** of IT time: apply and check patches (30 minutes), review the month's alerts (30 minutes), check that backups ran and are current (15 minutes), and review firewall rules and accounts (15 minutes). Plus **half a day a quarter** to test a restore and re-run the vulnerability scan, and **one hour a year** for staff awareness. All of the software used here is free; the cost is time.

## 8. Repository clean-up and final checks

| Item | Type | Status |
|---|---|---|
| Add Wazuh to the network diagram | Doing | Done (in the design canvas) |
| Export both diagrams: `Network-diagram.png` (through Phase 4) and `Network-diagram-phase5.png` (after Phase 5) | Doing | [ ] |
| Rename `screenshots/phasee4-attack4-rule.png` and fix its link | Doing | [ ] |
| Remove the stray `screenshots/phase4-attack-detect.md` | Doing | [ ] |
| Correct Phase 4's claim that brute-force rule 5712 fired (Phase 5 shows only level-5 rules 5710 and 5718) | Writing | [ ] |
| Upload the Phase 5 screenshots | Doing | [ ] |
| Check every image link in every doc resolves (case-sensitive) | Doing | [ ] |
| Update the README: phase status, diagram, headline results | Writing | [ ] |
| Final disk copy of every VM | Doing | [ ] |
| Export the OPNsense config with passwords and keys removed into `configs/` | Doing | [ ] |

## Backups

No system changes in this phase. Keep a final copy of the lab and the documentation.

| Item | Method | Status |
|---|---|---|
| Documentation and screenshots | Committed to the GitHub repo | [ ] |
| Final lab state | Shut down, copy each VM's qcow2 (`<vm>-final.qcow2`), record SHA-256 | [ ] |
| Sanitized OPNsense config | `configs/` folder | [ ] |

## Problems and fixes

*Filled in as problems come up during the phase.*

## Result and takeaway

The risk register shows that the lab's technical defenses are mostly sound: segmentation, hardening and monitoring held up under attack, and recovery is fast. The three High risks are a deliberately vulnerable app (accepted because this is a lab), backups, and people. Two of those three are about process and behavior, not technology.

The main lesson of this phase is the gap between "having a control" and "the control working when you need it". The plan in Phase 5 said "recover from backup", and a backup existed, but nobody had checked its age, and using it would have switched off monitoring without any warning. Governance work is what catches that: writing down the target (an RPO of 24 hours), comparing it to the real number (3 days), and giving the gap an owner.

## Limitations

- The risk scores are my own judgment, not measured data.
- A one-laptop lab cannot represent a real business's asset list, its people or its budget.
- The recovery targets are my assumption, not the owner's decision.
- Compliance mapping shows alignment with a framework, not certification against it.
- The policies have not been tested against real staff, so their wording may not survive contact with how people actually work.

## Next: Polish and presentation

Update the README, export the network diagrams, check every screenshot link, tidy the repository, and prepare the poster or summary for the capstone.
