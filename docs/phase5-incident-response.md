# Phase 5: Incident Response

**Goal:** Handle the alerts from Phase 4 as a real incident: confirm what happened, contain it, clean up, recover, and write the report a manager would need. The point is a repeatable process, not just a fix.

**Security+ (SY0-701) objectives practiced:** 2.4 (indicators of malicious activity), 4.4 (alerting and monitoring), 4.8 (incident response: process, root cause analysis, lessons learned), 4.9 (log data and other data sources for investigations), 3.4 (resilience and recovery, backups)

## Progress

- [ ] Incident response plan written (roles, severity levels, steps)
- [ ] Alerts from Phase 4 triaged and one chosen as the incident
- [ ] Evidence preserved with checksums
- [ ] Timeline built from the logs
- [ ] Containment carried out
- [ ] Eradication and recovery carried out and checked
- [ ] Incident report written
- [ ] Lessons learned turned into changes

**Order of work:** the plan first (section 1), then the incident steps in order (sections 2 to 6), then the report.

## Lab inventory

| VM | OS | Zone | IP | Role in Phase 5 |
|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | Containment point, firewall logs as evidence |
| wazuh | Ubuntu Server | LAN | 10.0.10.251 | Alerts and log source |
| winserver-dc | Windows Server 2025 | LAN | 10.0.10.250 | Admin workstation, Windows log source |
| ubuntu-web | Ubuntu Server 26.04.1 LTS | DMZ | 10.0.20.10 | Affected system, restored from backup |
| kali-attacker | Kali Linux 2026.3 | Attacker | 10.0.30.10 | Source of the activity being investigated |

## Network layout

```mermaid
flowchart TB
    FW[OPNsense firewall]
    FW --- LAN[LAN 10.0.10.0/24<br/>winserver-dc + wazuh]
    FW --- DMZ[DMZ 10.0.20.0/24<br/>ubuntu-web: affected system]
    FW --- ATK[Attacker 10.0.30.0/24<br/>kali-attacker]
    ATK -. blocked during containment .-x DMZ
```

![Network diagram](../screenshots/Network-diagram.png)

## Decisions

- **Use NIST's four phases** (preparation, detection and analysis, containment/eradication/recovery, post-incident activity) as the structure, because they are the standard reference and map to the Security+ objectives.
- **Pick one real incident from the Phase 4 alerts** and handle it end to end, rather than skimming all of them.
- **Preserve evidence before changing anything.** Logs are copied and hashed first, then the system is changed.

## 1. Preparation: the incident response plan

A one-page plan, written before the incident:

| Item | My lab's answer |
|---|---|
| Who responds | Me (all roles in the lab), with the role names kept so the plan scales |
| Severity levels | Low: alert only. Medium: confirmed hostile activity, no impact. High: confirmed compromise or data exposure |
| Where evidence lives | Wazuh alerts, `/var/log` on the affected host, OPNsense firewall log |
| Contain by | Block at the firewall, then isolate the VM from the network if needed |
| Recover from | Disk backups (`ubuntu-web-phase3-done.qcow2`, and earlier) |
| Who gets told | In a business: the owner and IT contact. In the lab: noted in the report |

Save it as `docs/incident-response-plan.md`.

## 2. Detection and analysis

- Open the Wazuh alerts from Phase 4 and sort by severity and time.
- Choose one incident and answer: what happened, which hosts, from where, when it started and ended, and whether it succeeded.
- Record the **indicators of compromise**: source address, targeted account, targeted URL or port, timestamps, alert rule names.
- Confirm in a second source (for example the firewall log or the host's own logs) so the finding does not rest on a single alert.
- Classify the severity using the plan.

![Alert triage](../screenshots/phase5-alert-triage.png)
*The Wazuh alerts for the incident, sorted by time.*

## 3. Preserve the evidence

Before changing the affected system, copy the relevant logs somewhere safe and hash them so I can show they were not altered:
```bash
mkdir -p ~/incident-evidence
sudo cp /var/log/auth.log /var/log/apache2/access.log ~/incident-evidence/
sha256sum ~/incident-evidence/* | tee ~/incident-evidence/SHA256SUMS
```
Also export the firewall log and the relevant Wazuh alerts. Record who collected what and when (a simple chain-of-custody table).

| Item | Collected from | When | SHA-256 |
|---|---|---|---|
| [fill in] | | | |

## 4. Timeline

Build a table from the logs, in order, with the time zone stated:

| Time | Source | Event | Meaning |
|---|---|---|---|
| [fill in] | | | |

The timeline also gives **time to detect**: the gap between the first hostile event and the first Wazuh alert.

## 5. Containment, eradication and recovery

**Short-term containment:** block the source at the firewall, and confirm the block in the log with its rule description.

**If the host needs to be isolated:** disconnect it from the virtual network without shutting it down, so memory and logs are preserved:
```bash
virsh domiflist ubuntu-web
virsh domif-setlink ubuntu-web <interface-name> down
```
Reconnect later with the same command and `up`.

**Eradication:** remove anything the activity left behind (test accounts, changed files, temporary firewall rules and temporary service settings), and check each removal.

**Recovery:** restore ubuntu-web from the known-good disk copy, start it, and verify it behaves as before:
```bash
virsh shutdown ubuntu-web
sudo cp --sparse=always /var/lib/libvirt/images/ubuntu-web-phase3-done.qcow2 /var/lib/libvirt/images/ubuntu-web.qcow2
virsh start ubuntu-web
```
Then check: the site answers on 80 and 443, the Wazuh agent shows Active, and a rescan shows the same findings as before the incident. **Record how long the restore took.** That number is the lab's recovery time, and Phase 6 uses it.

![Containment](../screenshots/phase5-containment-block.png)
*Firewall log showing the source blocked by the containment rule.*

![Recovery](../screenshots/phase5-recovery-verified.png)
*Web server restored and verified.*

## 6. Post-incident review

- **Root cause:** which weakness or gap made the activity possible or visible?
- **What worked:** which detections fired, and how fast?
- **What did not:** what was missed or slow?
- **Changes I will make:** each lesson becomes a concrete change (a rule, a setting, a log source), done or listed with an owner.

| Lesson | Change | Status |
|---|---|---|
| [fill in] | | |

## Backups

| Item | Method | Status |
|---|---|---|
| ubuntu-web (known-good, before the incident) | `ubuntu-web-phase3-done.qcow2` | Done in Phase 4 |
| ubuntu-web (affected state, for evidence) | Disk copy before restoring (`ubuntu-web-incident.qcow2`) | [ ] |
| Evidence folder | Hashed logs in `incident-evidence/` | [ ] |
| OPNsense snapshot | Before containment rules | [ ] |

## Problems and fixes

*Filled in as problems come up during the phase.*

## Result and takeaway

*(Write at the end: what the incident was, how long detection, containment and recovery took, and what changed afterward.)*

## Limitations

- A lab incident is staged, so timing and pressure are not realistic.
- A single analyst plays every role, so there is no real escalation or communication practice.
- The restore uses a full disk copy, which is slower and cruder than what a business would use.

## Next: Phase 6, Governance and Risk

Turn what the lab showed into a risk register, short policies and a final report that a small business owner could read.
