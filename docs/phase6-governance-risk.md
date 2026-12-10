# Phase 6: Governance, Risk and Compliance

**Goal:** Turn the technical work into what a business actually needs: a list of assets and risks, a few short policies, a mapping of the controls I built to a standard framework, and a final report a non-technical owner can read.

**Security+ (SY0-701) objectives practiced:** 1.1 (categories and types of security controls), 3.4 (resilience and recovery: backups, recovery time), 5.1 (security governance: policies), 5.2 (risk management), 5.4 (security compliance), 5.5 (audits and assessments), 5.6 (security awareness)

## Progress

- [ ] Asset inventory with data classification
- [ ] Risk assessment and risk register
- [ ] Policies written
- [ ] Controls mapped to a framework
- [ ] Business impact and recovery numbers recorded
- [ ] Security awareness material written
- [ ] Final report for the business owner
- [ ] Repository cleaned up and documentation checked

**Order of work:** sections 1 and 2 first, since the policies and the mapping depend on them. Sections 5 to 7 can be done in any order.

## Lab inventory

This phase is documentation, so the lab itself does not change. The assets are the lab's:

| Asset | Type | Zone | Role in the business |
|---|---|---|---|
| opnsense | Firewall | All zones | Controls all traffic between zones |
| wazuh | Monitoring server | LAN | Collects security logs and raises alerts |
| winserver-dc | Windows server | LAN | Admin workstation and internal services |
| ubuntu-web | Web server | DMZ | Public website, the only system exposed to outsiders |
| kali-attacker | Test machine | Attacker | Stands in for an outside attacker |

## Network layout

```mermaid
flowchart TB
    NET[Internet] --- FW[OPNsense firewall]
    FW --- LAN[LAN: internal systems and monitoring]
    FW --- DMZ[DMZ: public web server]
    FW --- ATK[Attacker zone: test only]
```

![Network diagram](network-diagram.png)

## Decisions

- **Framework:** map controls to the **CIS Controls v8**, because it is practical and free, and to the **NIST Cybersecurity Framework** functions (Identify, Protect, Detect, Respond, Recover) for the big picture.
- **Keep the documents short.** One page per policy, written for a small business, not a large company.
- **Use real numbers from the lab**, not invented ones: Lynis scores, scan finding counts, recovery time from Phase 5.

## 1. Asset inventory and data classification

| Asset | Data held | Classification | Who is affected if lost |
|---|---|---|---|
| ubuntu-web | Public website content | Public (integrity matters) | Customers, reputation |
| winserver-dc | Admin credentials, internal files | Confidential | The business |
| wazuh | Security logs | Internal | The security team |
| opnsense | Firewall configuration | Confidential | Everyone behind it |

Classifications: public, internal, confidential. A short note on why each one has its level.

## 2. Risk assessment and risk register

For each risk, score likelihood and impact from 1 to 5, multiply for a score, and choose a treatment. Use real findings from earlier phases.

| ID | Asset | Threat | Weakness | Likelihood | Impact | Score | Treatment | Residual risk |
|---|---|---|---|---|---|---|---|---|
| R1 | ubuntu-web | Web attack | Vulnerable web application (DVWA) | | | | Accept, contained by segmentation | |
| R2 | ubuntu-web | Unauthorized access | Password login disabled, key-only | | | | Mitigated | |
| R3 | winserver-dc | Credential guessing | Weak password policy (baseline) | | | | Mitigated (policy, lockout) | |
| R4 | opnsense | Admin access from any LAN host | Automatic anti-lockout rule | | | | Accept or mitigate | |
| R5 | All | Data loss | No offsite backup | | | | Mitigate or transfer | |
| [fill in] | | | | | | | | |

Treatments: **mitigate** (reduce it), **accept** (document and live with it), **transfer** (insurance, a provider), **avoid** (stop doing the risky thing). Every accepted risk needs a reason and an owner.

## 3. Policies

Write each as one page: purpose, scope, rules, who is responsible, how it is checked. Save under `docs/policies/`.

| Policy | Key content, taken from what the lab does |
|---|---|
| Acceptable use | What staff may do on company systems |
| Password and access control | Minimum length 12, maximum age 90 days, lockout after 5 attempts, key-only SSH, least privilege |
| Patch management | How fast critical and other updates are applied, with evidence from Phases 2 and 3 |
| Backup and recovery | What is backed up, how often, who tests restores, recovery targets |
| Incident response | The plan from Phase 5 |
| Change management | Backup or snapshot before changes, test after, record it (the lab practice) |

## 4. Control mapping

| Lab control | Control type | Category | CIS Controls v8 | NIST CSF function |
|---|---|---|---|---|
| Network segmentation (LAN, DMZ, attacker zone) | Preventive | Technical | Network infrastructure management | Protect |
| Firewall rules and default block | Preventive | Technical | Network infrastructure management | Protect |
| Host firewall, SSH keys, Apache hardening | Preventive | Technical | Secure configuration | Protect |
| Vulnerability scanning and remediation | Detective, corrective | Technical, operational | Continuous vulnerability management | Identify, Protect |
| Wazuh monitoring and alerting | Detective | Technical | Audit log management | Detect |
| Incident response plan | Corrective | Managerial | Incident response management | Respond |
| Backups and restore test | Corrective, recovery | Operational | Data recovery | Recover |
| Policies | Directive | Managerial | (several) | Identify |

Keep the exact CIS control names consistent with the current CIS Controls v8 list when writing the final version.

## 5. Business impact and recovery

| Question | Answer from the lab |
|---|---|
| How long can the website be down before it hurts? | [decide] |
| How much data can be lost? | [decide] |
| Measured recovery time | [fill in from Phase 5] |
| Does the measured time meet the target? | [fill in] |

**RTO** (recovery time objective) and **RPO** (recovery point objective) are set from the business answer and compared with the real restore time.

## 6. Security awareness

The lab did not cover phishing or attacks on users, so this phase covers them in writing:
- A one-page staff guide: recognizing phishing, reporting a suspicious email, strong passwords, locking screens.
- A short list of what to do when something looks wrong, and who to tell.
- A note linking each tip to a control in the lab (for example, the lockout policy).

## 7. Final report

A short report for a small business owner, not a technician:

1. What was built and why (one paragraph, one diagram).
2. What was found and fixed (before and after numbers: Lynis, scan findings, firewall policy).
3. What the monitoring caught, and how fast.
4. The top remaining risks, in plain language, and what I recommend.
5. What it would cost in time and effort to keep this running.

## Backups

No system changes in this phase. Keep a final copy of the documentation.

| Item | Method | Status |
|---|---|---|
| Documentation and screenshots | Committed to the GitHub repo | [ ] |
| Final lab state | Disk copies of each VM | [ ] |
| Sanitized OPNsense config | `configs/` folder | [ ] |

## Problems and fixes

*Filled in as problems come up during the phase.*

## Result and takeaway

*(Write at the end: what the risk register shows, which risks remain, and what I learned about the gap between technical controls and business needs.)*

## Limitations

- The risk scores are my own judgment, not measured data.
- A one-server lab cannot represent a real business's asset list or its people.
- Compliance mapping shows alignment with a framework, not certification against it.

## Next: Polish and presentation

Update the README, export the network diagram, check every screenshot link, tidy the repository, and prepare the poster or summary for the capstone.
