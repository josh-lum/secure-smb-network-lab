# Phase 2: Harden the Network

**Goal:** Take the working network from Phase 1 and make it measurably more secure. Measure each machine before hardening, apply fixes, measure again, and prove the improvement with evidence.

**Security+ (SY0-701) objectives practiced:** 1.2 (least privilege, defense in depth), 2.5 (mitigation techniques: patching, segmentation, hardening), 3.2 (ACLs and firewall policy), 4.1 (secure baselines and hardening targets), 4.5 (modifying firewall rules and access controls), 4.6 (identity and access management)

## Progress

- [x] Backups taken before changes (OPNsense snapshot, ubuntu-web and kali-attacker disk copies)
- [x] Baseline ("before") measurements captured
- [x] Pending updates applied on ubuntu-web and winserver-dc
- [x] ubuntu-web hardened (host firewall, SSH keys, Apache, HTTPS, audit rules)
- [x] "After" measurements captured for ubuntu-web
- [ ] Backup of hardened ubuntu-web taken
- [ ] winserver-dc given a fixed IP, promoted to domain controller and hardened with Group Policy
- [ ] LAN allow-all replaced with explicit rules
- [ ] DVWA installed as the deliberate vulnerable target
- [ ] Segmentation tests re-run, with log evidence

**Order of work:** sections 1 to 4 and 7 first, then 6 and 8, with section 5 (domain controller) last because Phases 3 and 4 do not depend on it.

## Lab inventory

| VM | OS | Zone | IP | Role in Phase 2 |
|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | LAN rules tightened, temporary rules removed |
| winserver-dc | Windows Server 2025 | LAN | 10.0.10.54 (DHCP, was 10.0.10.178 in Phase 1) | To be promoted to domain controller, Group Policy applied |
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

Every later step can break something, so backups came first.

- OPNsense snapshot `phase2-start` taken from the running VM.
- ubuntu-web and kali-attacker shut down and their qcow2 files copied (sparse copies, so they use far less than their virtual size).
- Phase 1 loose ends: rule list screenshots, network diagram and sanitized OPNsense config export are tracked in the Phase 1 write-up.

**Rule for the whole phase:** back up before each major change.

## 2. Baseline ("before")

| Machine | Measurement | Result | Screenshot |
|---|---|---|---|
| ubuntu-web | Lynis audit | Hardening index **56**, 1 warning, 40 suggestions | `phase2-lynis-before.png` |
| ubuntu-web | Listening ports, host firewall | SSH (22) and Apache (80) on all interfaces, UFW inactive | `phase2-ubuntu-ports-before.png` |
| ubuntu-web | Pending updates | 198 | |
| winserver-dc | Local password policy | Minimum length 0, maximum age 42 days, no password history, lockout after 10 attempts for 10 minutes | `phase2-win-baseline-before.png` |
| winserver-dc | Firewall profiles | Domain, Private and Public all enabled | `phase2-win-ports-before.png` |
| winserver-dc | Listening ports | 135, 139, 445, 5985, 47001 and the dynamic RPC ports | `phase2-win-ports-before.png` |
| winserver-dc | Windows Update | 5 pending security updates | `phase2-win-updates-before.png` |
| Kali to DMZ | `nmap -sV 10.0.20.10` | Port 80 open, banner `Apache httpd 2.4.66 ((Ubuntu))` (exact version and OS leaked), 443 closed, 998 filtered | `phase2-nmap-before.png` |

![Lynis before](../screenshots/phase2-lynis-before.png)
*Lynis hardening score on ubuntu-web before any changes.*

![Ports before](../screenshots/phase2-ubuntu-ports-before.png)
*Listening ports and host firewall state before hardening.*

![Windows baseline before](../screenshots/phase2-win-baseline-before.png)
*Local password and lockout policy before hardening.*

![Windows ports before](../screenshots/phase2-win-ports-before.png)
*Windows listening ports and firewall profiles before hardening.*

![Windows Update before](../screenshots/phase2-win-updates-before.png)
*Windows Update showing five pending security updates.*

![nmap before](../screenshots/phase2-nmap-before.png)
*What Kali can see on the web server before hardening.*

## 3. Patching

- ubuntu-web: `sudo apt update && sudo apt upgrade -y` applied 198 updates, and unattended security updates are active. A later re-scan found 3 more security updates (`ca-certificates`, `libsqlite3-0`, `libevent-core`) and they were applied the same way.
- winserver-dc: all 5 pending updates installed and the server restarted. Windows Update now reports up to date.
- Lynis was held at its current version (`apt-mark hold lynis`) so the before and after scans use the same version.

![Ubuntu patched](../screenshots/phase2-ubuntu-patched.png)
*No upgradable packages and unattended-upgrades active.*

![Windows Update after](../screenshots/phase2-win-updates-after.png)
*Windows Update showing the server is up to date.*

## 4. Harden ubuntu-web (DMZ)

**Host firewall (UFW):** default deny incoming, allow 80 and 443 from anywhere, allow SSH only from the LAN subnet (10.0.10.0/24).

**Brute-force protection and logging:** fail2ban installed with its SSH jail active. auditd installed with rules watching `/etc/passwd`, `/etc/shadow`, `/etc/group`, the sudoers files and the SSH config. Wazuh will use these logs in Phase 4.

**SSH:**
- Key-based login only (ed25519 key generated on the Windows server). The key was verified to work **before** password login was disabled.
- Password login off, root login off, only the `tree` user allowed.
- `MaxAuthTries 3`, `LoginGraceTime 30`, `X11Forwarding no`, `AllowTcpForwarding no`, `AllowAgentForwarding no`, `TCPKeepAlive no`, `LogLevel VERBOSE`, `MaxSessions 2`.
- The settings live in `/etc/ssh/sshd_config.d/00-hardening.conf`. The `00-` prefix makes sure they are read first, because SSH uses the first value it finds.

**Apache:**
- `ServerTokens Prod`, `ServerSignature Off`, `TraceEnable Off`, `FileETag None`
- Security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`
- Directory listing off, default Ubuntu page replaced
- HTTPS enabled with a self-signed certificate, so port 443 now has a real listener
- ModSecurity deliberately **not** installed, so the DVWA attacks in Phase 4 still work

**System:** kernel network and security settings applied through `/etc/sysctl.d/99-hardening.conf` and a login warning banner added. Unneeded services (ModemManager, multipathd, open-vm-tools) were disabled.

![UFW status](../screenshots/phase2-ubuntu-ufw.png)
*Host firewall rules on ubuntu-web.*

![fail2ban](../screenshots/phase2-ubuntu-fail2ban.png)
*fail2ban with the SSH jail active.*

![Audit rules](../screenshots/phase2-ubuntu-auditd-rules.png)
*auditd rules loaded.*

![Apache headers](../screenshots/phase2-apache-headers.png)
*Server header shows only "Apache", plus the new security headers.*

![HTTPS](../screenshots/phase2-ubuntu-https.png)
*The web server answers over HTTPS and Apache listens on port 443.*

![SSH config](../screenshots/phase2-ubuntu-ssh-config.png)
*Effective SSH settings after hardening.*

![SSH key login](../screenshots/phase2-ssh-key-login.png)
*Key-based login from the Windows server.*

![SSH password denied](../screenshots/phase2-ssh-password-denied.png)
*A password-only login attempt is refused.*

![Services disabled](../screenshots/phase2-ubuntu-services-disabled.png)
*Unneeded services disabled.*

## 5. Harden winserver-dc (LAN)

*To do last.*

- Give the server a fixed IP address (or a DHCP reservation in OPNsense) first, because a domain controller needs one and the firewall rule for admin access depends on it.
- Back up the VM (shut down and copy the qcow2) **before** promotion, because promoting to a domain controller is hard to undo.
- Install AD DS and promote the server to a domain controller for a new lab domain. The DC becomes the LAN's DNS server and forwards other lookups to the firewall.
- Create organizational units, test users and groups (including an admin group and a standard user group).
- Group Policy: password length and complexity, account lockout, audit policy.
- Disable SMBv1 and other legacy protocols, and consider turning off NetBIOS (139) and WinRM (5985, 47001) if unused.
- Confirm Windows Defender and the Windows firewall are on.
- Use a separate admin account for administration, not the default Administrator for daily work.

**Credentials:** passwords go in a password manager, never in the repo, chat or screenshots.

![Domain controller](../screenshots/phase2-win-dc-promoted.png)
*Server Manager showing the AD DS role and the domain.*

![Group Policy](../screenshots/phase2-gpo-password-lockout.png)
*Password and account lockout policy in Group Policy.*

![Lockout test](../screenshots/phase2-win-lockout-test.png)
*A test user locked out after repeated failed logins.*

## 6. Tighten the firewall

*To do next.* The LAN currently allows everything. Replace that with explicit rules, and remove the temporary ICMP rule on OPT1.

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

**Lockout caution:** add the GUI allow rule (#1) **before** removing allow-all, take an OPNsense snapshot first, and keep the console as a fallback. The same one-port-per-rule and TCP/UDP rules from Phase 1 apply.

## 7. Verify ("after")

| Measurement | Before | After |
|---|---|---|
| Lynis hardening index (ubuntu-web) | 56 | **75** |
| Lynis warnings (ubuntu-web) | 1 | **0** |
| Lynis suggestions (ubuntu-web) | 40 | 38 |
| Pending updates (ubuntu-web) | 198 | **0** |
| Listening ports (ubuntu-web) | 22, 80 | 22, 80, 443 (HTTPS added on purpose) |
| Host firewall (ubuntu-web) | Inactive | **Active, default deny** |
| SSH login (ubuntu-web) | Password allowed | **Key only, root off, one allowed user** |
| Banner shown by `nmap -sV` | Apache httpd 2.4.66 ((Ubuntu)) | **Apache httpd** (no version or OS) |
| Minimum password length (Windows) | 0 | [after section 5] |
| Account lockout (Windows) | 10 attempts, 10 minutes | [after section 5] |

**Reading the Lynis numbers:** the suggestion count rose to 45 midway through, even though the index improved. Once SSH, auditd and Apache SSL were configured, Lynis ran more checks on them and raised new suggestions (six SSH settings, plus an empty-auditd-ruleset notice). Comparing the suggestion IDs before and after showed the real fixes (no firewall, auditd not enabled) were gone. The final scan, after applying the SSH settings and audit rules, shows 38.

![Lynis after](../screenshots/phase2-lynis-after.png)
*Lynis hardening score after changes: 75, up from 56, with no warnings.*

![Ports after](../screenshots/phase2-ubuntu-ports-after.png)
*Listening ports and host firewall after hardening.*

![nmap after](../screenshots/phase2-nmap-after.png)
*What Kali can now see on the web server: no version information, and HTTPS open.*

## 8. Add DVWA (deliberately vulnerable)

*To do after the firewall changes.* DVWA is a web app with built-in flaws, kept as the target for the Phase 3 vulnerability scans and the Phase 4 attacks.

- Take a backup of ubuntu-web first (`ubuntu-web-hardened.qcow2`).
- Install DVWA on ubuntu-web in its own directory (for example `/var/www/html/dvwa`), so the rest of the site stays separate.
- **Decision:** DVWA runs on ubuntu-web, not a separate VM, to keep the load on the laptop down. The cost is that the hardened server also hosts a vulnerable app.
- The "after" measurements in section 7 were taken **before** installing DVWA. Document DVWA as a deliberate exception to the hardening.

![DVWA](../screenshots/phase2-dvwa-login.png)
*DVWA reachable from the attacker zone on port 80.*

## 9. Testing segmentation

*To do after section 6.* Re-run the Phase 1 tests to show nothing that should be blocked is now open, plus the new LAN rules. A block counts as proven only when the firewall log shows the entry with my rule's description.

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
| opnsense | libvirt snapshot `phase2-start` | Done |
| ubuntu-web (before patching) | Shut down, copy qcow2 (`ubuntu-web-phase1-done.qcow2`) | Done |
| kali-attacker | Shut down, copy qcow2 (`kali-attacker-phase1-done.qcow2`) | Done |
| ubuntu-web (hardened, before DVWA) | Shut down, copy qcow2 (`ubuntu-web-hardened.qcow2`) | [ ] |
| winserver-dc (before promotion) | Shut down, copy qcow2 | [ ] |
| opnsense (before LAN rule changes) | libvirt snapshot | [ ] |
| OPNsense config | Sanitized export in `configs/` | [ ] |

## Problems and fixes

**Windows server changed address**
- **Symptom:** `netstat` on the Windows server showed it at 10.0.10.54, but my Phase 1 tests and notes used 10.0.10.178.
- **Diagnosis:** The server gets its address by DHCP, and the lease changed.
- **Fix:** Phase 1 evidence is unchanged (it was correct when taken). I will pin a fixed address before writing firewall rules that depend on it and before promoting the server to a domain controller.

**Pasting into a text-only VM console did not work**
- **Symptom:** The ubuntu-web console in virt-manager is text only and cannot receive pasted text, which made long commands error-prone.
- **Diagnosis:** There is no clipboard channel to a plain text console.
- **Fix:** Enabled a serial console login (`serial-getty@ttyS0`) and connected from the host with `virsh console ubuntu-web`, where pasting works. Plan to disable it at the end of the phase.

**SSH key install failed when piped**
- **Symptom:** Installing my public key with `type id_ed25519.pub | ssh tree@10.0.20.10 "cat >> ~/.ssh/authorized_keys"` printed `ssh-ed25519: command not found`, and key login was refused with `Permission denied (publickey,password)`.
- **Diagnosis:** The server's shell received the key text as a command instead of saving it, so `authorized_keys` was never updated. An earlier attempt also failed because `ssh` cannot ask to trust a new host key when its input is a pipe.
- **Fix:** Accepted the host key with a normal login (after comparing its fingerprint with the server's), copied the key with `scp`, and appended it with `cat` on the server. Key login then worked, and I disabled password login.

**Removing unneeded packages would have removed the server metapackages**
- **Symptom:** `apt purge modemmanager open-vm-tools multipath-tools` also listed `ubuntu-server` and `ubuntu-server-minimal` for removal.
- **Diagnosis:** Those metapackages depend on the packages I wanted to remove.
- **Fix:** Cancelled the removal and disabled the services instead (`systemctl disable --now`), which reduces the attack surface without changing the install.

**Lynis suggestion count went up after hardening**
- **Symptom:** The score improved from 56 to 66, but suggestions rose from 40 to 45.
- **Diagnosis:** Comparing suggestion IDs before and after showed two fixed (no firewall, auditd not enabled) and several new ones from checks that only apply once SSH, auditd and Apache SSL are configured.
- **Fix:** Applied the new SSH settings and audit rules. The final scan showed 75 with 0 warnings and 38 suggestions. **Lesson:** read the suggestion changes, not just the count.

**A security warning remained after patching**
- **Symptom:** Lynis still reported `PKGS-7392` (vulnerable packages) when `apt list --upgradable` showed nothing.
- **Diagnosis:** The Lynis log showed it ran its own `apt-get update` and found 3 new security updates published since my earlier patching.
- **Fix:** Ran the upgrade again. The warning cleared. **Lesson:** patching is continuous, and unattended upgrades matter.

**Permission denied reading the saved Lynis reports**
- **Symptom:** `grep` on `~/lynis-before.dat` failed with `Permission denied`.
- **Diagnosis:** I copied the files with `sudo cp`, so they were owned by root.
- **Fix:** `sudo chown tree:tree ~/lynis-*.dat`.

## Result and takeaway

*(Write after section 7 is complete for both machines: what improved, by how much, and what you would do next.)*

## Limitations

- Hardening is applied to a lab with one server per role, not a full business network.
- Lynis and similar scores measure configuration, not real-world security.
- DVWA is deliberately vulnerable and sits on the hardened web server by design.
- Phishing and other attacks on users are out of scope.

## Next: Phase 3, Vulnerability Management

Scan the lab with a vulnerability scanner, rank the findings, fix the highest-risk ones and rescan.
