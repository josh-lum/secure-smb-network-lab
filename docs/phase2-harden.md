# Phase 2: Harden the Network

**Goal:** Take the working network from Phase 1 and make it measurably more secure. Measure each machine before hardening, apply fixes, measure again, and prove the improvement with evidence.

**Security+ (SY0-701) objectives practiced:** 1.2 (least privilege, defense in depth), 2.5 (mitigation techniques: patching, segmentation, hardening), 3.2 (ACLs and firewall policy), 4.1 (secure baselines and hardening targets), 4.5 (modifying firewall rules and access controls), 4.6 (identity and access management)

## Progress

- [ ] Phase 1 loose ends closed and backups taken
- [ ] Baseline ("before") measurements captured
- [ ] Pending updates applied on ubuntu-web and winserver-dc
- [ ] ubuntu-web hardened (SSH, host firewall, Apache, HTTPS)
- [ ] winserver-dc promoted to domain controller and hardened with Group Policy
- [ ] LAN allow-all replaced with explicit rules
- [ ] "After" measurements captured and compared
- [ ] DVWA installed as the deliberate vulnerable target
- [ ] Segmentation tests re-run, with log evidence

## Lab inventory

| VM | OS | Zone | IP | Role in Phase 2 |
|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | LAN rules tightened, temporary rules removed |
| winserver-dc | Windows Server 2025 | LAN | 10.0.10.178 | Promoted to domain controller, Group Policy applied |
| ubuntu-web | Ubuntu Server 26.04.1 LTS | DMZ | 10.0.20.10 | Hardened Apache server, then DVWA added |
| kali-attacker | Kali Linux 2026.3 | Attacker | 10.0.30.10 | Used for before and after scans |

## Network layout

```mermaid
flowchart TB
    NET[Internet via libvirt NAT] --- FW
    FW[OPNsense firewall]
    FW --- LAN[LAN 10.0.10.0/24<br/>winserver-dc: domain controller]
    FW --- DMZ[DMZ 10.0.20.0/24<br/>ubuntu-web: hardened Apache + DVWA]
    FW --- ATK[Attacker 10.0.30.0/24<br/>kali-attacker]
    LAN -. explicit rules only .-> DMZ
    ATK -. HTTP/HTTPS only .-> DMZ
    ATK -. blocked .-x LAN
    DMZ -. blocked .-x LAN
```

![Network diagram](network-diagram.png)

## 1. Housekeeping and backups

Every later step can break something, so take backups first and note each one in the Backups table below.

- Add the Phase 1 rule list screenshots and the network diagram if they are not in the repo yet.
- Shut down ubuntu-web and kali-attacker and copy their qcow2 files.
- Export a sanitized OPNsense config to `configs/`.
- Take a fresh OPNsense snapshot before any firewall change.

**Rule for the whole phase:** back up before each major change.

## 2. Baseline ("before")

You can't show improvement without a starting point.

| Machine | Measurement | Screenshot |
|---|---|---|
| ubuntu-web | Lynis audit (`sudo lynis audit system`): score and warning count | `phase2-lynis-before.png` |
| ubuntu-web | Listening ports (`ss -tulpn`) and `sudo ufw status` | `phase2-ubuntu-ports-before.png` |
| winserver-dc | Windows Update status, `netstat -an`, `net accounts` | `phase2-win-baseline-before.png` |
| Kali to DMZ | `nmap -sV 10.0.20.10` | `phase2-nmap-before.png` |

![Lynis before](../screenshots/phase2-lynis-before.png)
*Lynis hardening score on ubuntu-web before any changes.*

![Ports before](../screenshots/phase2-ubuntu-ports-before.png)
*Listening ports and host firewall state before hardening.*

![Windows baseline before](../screenshots/phase2-win-baseline-before.png)
*Windows Update, open ports and local password policy before hardening.*

![nmap before](../screenshots/phase2-nmap-before.png)
*What Kali can see on the web server before hardening.*

## 3. Patching

- ubuntu-web reported pending updates at login. Take a backup, then run `sudo apt update && sudo apt upgrade` and reboot if required.
- Run Windows Update on winserver-dc and reboot.
- Turn on unattended security updates for ubuntu-web.

![Patched](../screenshots/phase2-ubuntu-patched.png)
*`apt list --upgradable` showing nothing pending.*

![Windows Update](../screenshots/phase2-win-updates.png)
*Windows Update showing the server is up to date.*

## 4. Harden ubuntu-web (DMZ)

**SSH:** key-based login only, password login disabled, root login disabled, and only named users allowed.

**Host firewall:** UFW enabled, default deny incoming, allow only 80 and 443, and SSH from the LAN only.

**Brute-force protection and logging:** install and configure fail2ban for SSH, and confirm auditd or journald logging is on so Wazuh can collect it in Phase 4.

**Apache:**
- Hide version information (`ServerTokens Prod`, `ServerSignature Off`)
- Disable directory listing
- Replace the default Ubuntu page
- Add security headers
- Enable HTTPS with a self-signed certificate. This gives port 443 a real listener, so the Phase 1 `closed` result becomes `open`

**Other:** remove unneeded packages and services, and confirm AppArmor is enforcing.

![SSH config](../screenshots/phase2-ubuntu-ssh-config.png)
*SSH configuration after hardening.*

![UFW status](../screenshots/phase2-ubuntu-ufw.png)
*Host firewall rules on ubuntu-web.*

![Ports after](../screenshots/phase2-ubuntu-ports-after.png)
*Listening ports after hardening.*

![HTTPS in browser](../screenshots/phase2-https-page.png)
*The web server answering over HTTPS from a LAN host.*

## 5. Harden winserver-dc (LAN)

- Back up the VM (shut down and copy the qcow2) **before** promotion, because promoting to a domain controller is hard to undo.
- Install AD DS and promote the server to a domain controller for a new lab domain. The DC becomes the LAN's DNS server and forwards other lookups to the firewall.
- Create organizational units, test users and groups (including an admin group and a standard user group).
- Group Policy: password length and complexity, account lockout, audit policy.
- Disable SMBv1 and other legacy protocols.
- Confirm Windows Defender and the Windows firewall are on.
- Remove unneeded roles and features.
- Use a separate admin account for administration, not the default Administrator for daily work.

**Credentials:** passwords go in a password manager, never in the repo, chat or screenshots.

![Domain controller](../screenshots/phase2-win-dc-promoted.png)
*Server Manager showing the AD DS role and the domain.*

![Group Policy](../screenshots/phase2-gpo-password-lockout.png)
*Password and account lockout policy in Group Policy.*

![Lockout test](../screenshots/phase2-win-lockout-test.png)
*A test user locked out after repeated failed logins.*

## 6. Tighten the firewall

The LAN currently allows everything. Replace that with explicit rules, and remove the temporary ICMP rule on OPT1.

| # | Action | Protocol | Destination | Description | Evidence |
|---|---|---|---|---|---|
| 1 | Pass | TCP | This Firewall, port 443, source winserver-dc only | LAN admin to firewall GUI | [fill in] |
| 2 | Pass | TCP/UDP | This Firewall, port 53 | LAN DNS to firewall | [fill in] |
| 3 | Pass | TCP | 10.0.20.10, port 80 | LAN to DMZ web (HTTP) | [fill in] |
| 4 | Pass | TCP | 10.0.20.10, port 443 | LAN to DMZ web (HTTPS) | [fill in] |
| 5 | Pass | TCP | 10.0.20.10, port 22, source winserver-dc only | LAN admin to DMZ SSH | [fill in] |
| 6 | Pass | TCP | Not 10.0.0.0/8, port 80 | LAN outbound HTTP | [fill in] |
| 7 | Pass | TCP | Not 10.0.0.0/8, port 443 | LAN outbound HTTPS | [fill in] |
| 8 | Block (log) | any | any | LAN default block | [fill in] |

![LAN rules](../screenshots/phase2-opnsense-rules-lan.png)

**Lockout caution:** add the GUI allow rule (#1) **before** removing allow-all, take the OPNsense snapshot first, and keep the console as a fallback. The same one-port-per-rule and TCP/UDP rules from Phase 1 apply.

## 7. Verify ("after")

| Measurement | Before | After |
|---|---|---|
| Lynis hardening score (ubuntu-web) | [fill in] | [fill in] |
| Lynis warnings (ubuntu-web) | [fill in] | [fill in] |
| Pending updates (ubuntu-web) | 187 | [fill in] |
| Listening ports (ubuntu-web) | [fill in] | [fill in] |
| Information exposed to `nmap -sV` | [fill in] | [fill in] |
| Minimum password length (Windows) | [fill in] | [fill in] |
| Account lockout (Windows) | [fill in] | [fill in] |

![Lynis after](../screenshots/phase2-lynis-after.png)
*Lynis hardening score after changes.*

![nmap after](../screenshots/phase2-nmap-after.png)
*What Kali can see on the web server after hardening.*

![Windows baseline after](../screenshots/phase2-win-baseline-after.png)
*Windows policy after Group Policy was applied.*

## 8. Add DVWA (deliberately vulnerable)

DVWA is a web app with built-in flaws. It is kept as the target for the Phase 3 vulnerability scans and the Phase 4 attacks.

- Back up ubuntu-web first.
- Install DVWA on ubuntu-web in its own directory (for example `/var/www/html/dvwa`), so the rest of the site stays separate.
- **Decision:** DVWA runs on ubuntu-web, not a separate VM, to keep the load on the laptop down. The cost is that the hardened server also hosts a vulnerable app.
- Take the "after" measurements in section 7 **before** installing DVWA, and document DVWA as a deliberate exception to the hardening.

![DVWA](../screenshots/phase2-dvwa-login.png)
*DVWA reachable from the attacker zone on port 80.*

## 9. Testing segmentation

Re-run the Phase 1 tests to show nothing that should be blocked is now open, plus the new LAN rules. A block counts as proven only when the firewall log shows the entry with my rule's description.

| Test | Expected | Result | Evidence |
|---|---|---|---|
| Kali scans LAN | Blocked and logged | [fill in] | `phase2-opnsense-log-attacker-blocked.png` |
| DMZ host to LAN | Blocked and logged | [fill in] | `phase2-opnsense-log-dmz-blocked.png` |
| LAN to DMZ web (80 and 443) | Allowed | [fill in] | `phase2-lan-to-dmz-web.png` |
| LAN to DMZ SSH from winserver-dc | Allowed | [fill in] | `phase2-lan-ssh.png` |
| LAN to an unlisted port (for example DMZ 3306) | Blocked and logged under "LAN default block" | [fill in] | `phase2-opnsense-log-lan-block.png` |
| Kali to DMZ web on 80 and 443 | Allowed | [fill in] | `phase2-kali-dmz-web.png` |

## Backups

| Item | Method | Status |
|---|---|---|
| opnsense | libvirt snapshot before rule changes | [ ] |
| ubuntu-web (before patching) | Shut down, copy qcow2 | [ ] |
| ubuntu-web (before DVWA) | Shut down, copy qcow2 | [ ] |
| winserver-dc (before promotion) | Shut down, copy qcow2 | [ ] |
| kali-attacker | Shut down, copy qcow2 | [ ] |
| OPNsense config | Sanitized export in `configs/` | [ ] |

## Problems and fixes

*(Fill in as issues come up, in the same format as Phase 1.)*

**[Problem title]**
- **Symptom:** [what you saw]
- **Diagnosis:** [what caused it and how you found out]
- **Fix:** [what you changed and how you confirmed it]

## Result and takeaway

*(Write after section 7: what improved, by how much, and what you would do next.)*

## Limitations

- Hardening is applied to a lab with one server per role, not a full business network.
- Lynis and similar scores measure configuration, not real-world security.
- DVWA is deliberately vulnerable and sits on the hardened web server by design.
- Phishing and other attacks on users are out of scope.

## Next: Phase 3, Vulnerability Management

Scan the lab with a vulnerability scanner, rank the findings, fix the highest-risk ones and rescan.
