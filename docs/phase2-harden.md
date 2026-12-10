# Phase 2: Harden the Network

**Goal:** Take the working network from Phase 1 and make it measurably more secure. Measure each machine before hardening, apply fixes, measure again, and prove the improvement with evidence.

**Security+ (SY0-701) objectives practiced:** 1.2 (least privilege, defense in depth), 2.5 (mitigation techniques: patching, segmentation, hardening), 3.2 (ACLs and firewall policy), 4.1 (secure baselines and hardening targets), 4.5 (modifying firewall rules and access controls), 4.6 (identity and access management)

## Progress

- [x] Backups taken before changes (OPNsense snapshot, ubuntu-web and kali-attacker disk copies)
- [x] Baseline ("before") measurements captured
- [x] Pending updates applied on ubuntu-web and winserver-dc
- [x] ubuntu-web hardened (host firewall, SSH keys, Apache, HTTPS, audit rules)
- [x] "After" measurements captured for ubuntu-web
- [x] Backup of hardened ubuntu-web taken
- [x] winserver-dc given a fixed IP and hardened (password policy, lockout, firewall profiles)
- [x] LAN allow-all replaced with explicit rules
- [x] DVWA installed as the deliberate vulnerable target
- [x] Segmentation tests re-run
- [ ] winserver-dc promoted to domain controller with Group Policy (moved to a later Active Directory project, Phases 3 and 4 do not depend on it)

## Lab inventory

| VM | OS | Zone | IP | Role in Phase 2 |
|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | LAN allow-all replaced with explicit rules |
| winserver-dc | Windows Server 2025 | LAN | 10.0.10.250 (static, outside the DHCP pool 10.0.10.41 to .245) | Admin workstation for the LAN, local hardening applied |
| ubuntu-web | Ubuntu Server 26.04.1 LTS | DMZ | 10.0.20.10 | Hardened Apache server, then DVWA added |
| kali-attacker | Kali Linux 2026.3 | Attacker | 10.0.30.10 | Used for before and after scans |

## Network layout

```mermaid
flowchart TB
    NET[Internet via libvirt NAT] --- FW
    FW[OPNsense firewall]
    FW --- LAN[LAN 10.0.10.0/24<br/>winserver-dc 10.0.10.250]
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

**Fixed IP:** the server had a DHCP address that changed between phases (10.0.10.178, then 10.0.10.54). I checked the DHCP pool in OPNsense (Dnsmasq, LAN range 10.0.10.41 to 10.0.10.245) and set a static address **outside** it, 10.0.10.250, so the firewall can never hand it to another device and rules can name the host.

```
netsh interface ip set address "Ethernet" static 10.0.10.250 255.255.255.0 10.0.10.1
netsh interface ip set dns "Ethernet" static 10.0.10.1
```

**Local policy:**
- Password policy: `net accounts /minpwlen:12 /maxpwage:90`
- Account lockout: threshold 5 attempts, 15-minute lockout, set in the Local Security Policy console (`secpol.msc`), because `net accounts` cannot set lockout options on this version
- Windows Firewall enabled on the Domain, Private and Public profiles

**Not done (deliberately):** promoting the server to a domain controller and applying Group Policy. That work takes the most time and nothing in Phases 3 and 4 depends on it, so it moves to a separate Active Directory lab. The hardening above uses the same ideas (password length, lockout, firewall) through local policy instead of Group Policy.

**Credentials:** passwords go in a password manager, never in the repo, chat or screenshots.

![Windows static IP](../screenshots/phase2-win-static-ip.png)
*Static address, mask, gateway, a ping to the firewall and a DNS lookup through it.*

![Windows after](../screenshots/phase2-win-after.png)
*Local password and lockout policy after hardening.*

![Windows ports after](../screenshots/phase2-win-after-ports.png)
*Firewall profiles all enabled, and the listening ports (default Windows Server services, RDP is not listening).*

## 6. Tighten the firewall

The LAN used to allow everything. I added explicit rules, disabled both "Default allow LAN to any" rules (IPv4 and IPv6), and added a logged block at the bottom. The two default rules were **disabled, not deleted**, so I can switch them back on if something breaks.

| # | Action | Protocol | Source | Destination | Description | Evidence |
|---|---|---|---|---|---|---|
| 1 | Pass | TCP 443 | 10.0.10.250 | This Firewall | Admin GUI from winserver only | OPNsense GUI still reachable from winserver |
| 2 | Pass | TCP 22 | 10.0.10.250 | This Firewall | Admin SSH to firewall from winserver | Not tested |
| 3 | Pass | TCP/UDP 53 | LAN net | This Firewall | DNS to firewall | `nslookup example.com` answered by 10.0.10.1 |
| 4 | Pass | TCP 80 | LAN net | 10.0.20.10 | LAN to web HTTP | `Test-NetConnection` port 80 True |
| 5 | Pass | TCP 443 | LAN net | 10.0.20.10 | LAN to web HTTPS | `Test-NetConnection` port 443 True |
| 6 | Pass | TCP 22 | 10.0.10.250 | 10.0.20.10 | Admin SSH to web from winserver | `Test-NetConnection` port 22 True |
| 7 | Pass | TCP 80 | LAN net | not 10.0.0.0/8 | LAN outbound HTTP | Not tested |
| 8 | Pass | TCP 443 | LAN net | not 10.0.0.0/8 | LAN outbound HTTPS | `Test-NetConnection example.com -Port 443` True |
| 9 | Block (log) | any | LAN net | any | LAN default block | Port 3389 to the web server timed out |

Rules 1, 2 and 3 use the firewall itself as the destination. Rules 7 and 8 use the inverted private range so that outbound web traffic can reach the internet without being able to reach any internal zone.

![LAN rules](../screenshots/phase2-lan-rules.png)
*LAN rules in order, with the two original default-allow rules disabled.*

![LAN allow tests](../screenshots/phase2-lan-allow-tests.png)
*From winserver: the allowed ports return True.*

![LAN block log](../screenshots/phase2-lan-block-log.png)
*Live View showing the LAN default block on a port that has no allow rule.*

**Lockout caution that applied:** I took an OPNsense snapshot (`phase2-lan-rules-start`) before changing anything and left the allow-all rule in place while I built the new rules, so I could not lock myself out.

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
| Pending updates (Windows) | 5 | **0** |
| Address (Windows) | DHCP, changed between phases | **Static 10.0.10.250** |
| Minimum password length (Windows) | 0 | **12** |
| Maximum password age (Windows) | 42 days | 90 days |
| Account lockout (Windows) | 10 attempts, 10 minutes | **5 attempts, 15 minutes** |
| Firewall profiles (Windows) | All enabled | All enabled |
| Listening ports (Windows) | Default Windows Server set (135, 139, 445, 5985, 47001, dynamic RPC) | Unchanged, exposure limited by segmentation (see section 9) |
| LAN firewall policy | Allow all | **Explicit rules, default block (logged)** |

**Reading the Lynis numbers:** the suggestion count rose to 45 midway through, even though the index improved. Once SSH, auditd and Apache SSL were configured, Lynis ran more checks on them and raised new suggestions (six SSH settings, plus an empty-auditd-ruleset notice). Comparing the suggestion IDs before and after showed the real fixes (no firewall, auditd not enabled) were gone. The final scan, after applying the SSH settings and audit rules, shows 38.

![Lynis after](../screenshots/phase2-lynis-after.png)
*Lynis hardening score after changes: 75, up from 56, with no warnings.*

![Ports after](../screenshots/phase2-ubuntu-ports-after.png)
*Listening ports and host firewall after hardening.*

![nmap after](../screenshots/phase2-nmap-after.png)
*What Kali can now see on the web server: no version information, and HTTPS open.*

## 8. Add DVWA (deliberately vulnerable)

DVWA is a web app with built-in flaws, kept as the target for the Phase 3 vulnerability scans and the Phase 4 attacks.

- Backed up ubuntu-web first (`ubuntu-web-hardened.qcow2`).
- Installed from the DVWA GitHub repo into its own directory, `/var/www/html/dvwa`, so the rest of the site stays separate. Packages added: `git`, `php`, `php-mysqli`, `php-gd`, `libapache2-mod-php`, `mariadb-server`.
- Database `dvwa` and a `dvwa` user created in MariaDB. The default weak password is deliberate, and the database listens on localhost only, so it cannot be reached from the network.
- Initialized from the browser at `/dvwa/setup.php`, logged in with the default `admin` account, security level set to **Low**.
- **Decision:** DVWA runs on ubuntu-web, not a separate VM, to keep the load on the laptop down. The cost is that the hardened server also hosts a vulnerable app.
- **Setup warnings I left alone:** the reCAPTCHA key (only for the CAPTCHA labs), `mod_rewrite` (only for the API labs), and PHP's `display_errors` and `allow_url_include`, which are safe defaults I did not want to weaken.
- The "after" measurements in section 7 were taken **before** installing DVWA. DVWA is a deliberate exception to the hardening, and it is contained by the DMZ rules: the attacker zone can reach it only on 80 and 443, and it cannot reach the LAN.

![DVWA setup](../screenshots/phase2-dvwa-setup.png)
*DVWA setup check: database connected, folders writable.*

![DVWA login](../screenshots/phase2-dvwa-login.png)
*DVWA running with the security level set to low.*

## 9. Testing segmentation

I re-ran the segmentation tests after the firewall changes, to show that what should be blocked is still blocked and the new LAN rules do what they say. A block counts as proven when the firewall log shows the entry with my rule's description.

| Test | Expected | Result | Evidence |
|---|---|---|---|
| Kali to DMZ web, ports 80, 443, 22 | 80 and 443 open, 22 blocked | 80 and 443 open, 22 filtered | `phase2-segmentation-retest.png` |
| Kali to winserver, ports 22, 445, 3389 | Blocked | All three filtered | `phase2-segmentation-retest.png` |
| DMZ host to LAN (`nc -zv -w 3 10.0.10.250 445`) | Blocked | [fill in] | `phase2-dmz-to-lan-blocked.png` |
| LAN to DMZ web, ports 80, 443 | Allowed | Both True | `phase2-lan-allow-tests.png` |
| LAN to DMZ SSH from winserver | Allowed | True | `phase2-lan-allow-tests.png` |
| LAN to an unlisted port (DMZ 3389) | Blocked and logged | Timed out | `phase2-lan-block-log.png` |
| LAN outbound HTTPS | Allowed | True | `phase2-lan-allow-tests.png` |

![Segmentation retest](../screenshots/phase2-segmentation-retest.png)
*From Kali: only the web ports on the web server are reachable, and the LAN host shows everything filtered.*

![DMZ to LAN blocked](../screenshots/phase2-dmz-to-lan-blocked.png)
*From ubuntu-web: a connection to the LAN host times out.*

## Backups

| Item | Method | Status |
|---|---|---|
| opnsense (start of phase) | libvirt snapshot `phase2-start` | Done |
| opnsense (before LAN rule changes) | libvirt snapshot `phase2-lan-rules-start` | Done |
| opnsense (LAN rules finished and tested) | libvirt snapshot `phase2-lan-rules-done` | Done |
| ubuntu-web (before patching) | Shut down, copy qcow2 (`ubuntu-web-phase1-done.qcow2`) | Done |
| ubuntu-web (hardened, before DVWA) | Shut down, copy qcow2 (`ubuntu-web-hardened.qcow2`) | Done |
| ubuntu-web (hardened, with DVWA) | Shut down, copy qcow2 (`ubuntu-web-phase2-done.qcow2`) | Done |
| kali-attacker | Shut down, copy qcow2 (`kali-attacker-phase1-done.qcow2`) | Done |
| OPNsense config | Sanitized export in `configs/` | [ ] |

## Problems and fixes

**Windows server changed address**
- **Symptom:** `netstat` on the Windows server showed it at 10.0.10.54, but my Phase 1 tests and notes used 10.0.10.178.
- **Diagnosis:** The server gets its address by DHCP, and the lease changed.
- **Fix:** Phase 1 evidence is unchanged (it was correct when taken). I set a static address outside the DHCP pool (10.0.10.250) so firewall rules can name the host.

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

**Looked for the DHCP pool in the wrong service**
- **Symptom:** The Kea DHCPv4 page showed the service disabled with no interfaces, so I could not find the LAN address pool.
- **Diagnosis:** This firewall hands out leases with Dnsmasq, not Kea. Kea was never enabled.
- **Fix:** Read the pool from Services, Dnsmasq DNS & DHCP, DHCP ranges (LAN 10.0.10.41 to 10.0.10.245), and left Kea off so two DHCP servers would not conflict.

**Static IP was entered with the wrong mask and no gateway**
- **Symptom:** After setting the address, `ipconfig` showed subnet mask 255.0.0.0 and an empty default gateway, though the ping to the firewall still worked.
- **Diagnosis:** The `netsh` command was cut off after the address, so the mask and gateway were never set. The wrong mask still covered the firewall, which hid the problem.
- **Fix:** Re-ran the full command with the mask and gateway. `ipconfig` then showed 255.255.255.0 and gateway 10.0.10.1.

**`net accounts` rejected the lockout options**
- **Symptom:** `net accounts /minpwlen:12 /maxpwage:90 /lockoutthreshold:5 ...` printed "The option /LOCKOUTTHRESHOLD:5 is unknown", and `net accounts` still showed the old values.
- **Diagnosis:** The command rejects the whole line when one option is unsupported, so nothing was applied. This version of `net accounts` has no lockout options.
- **Fix:** Set password length and age with `net accounts`, and set the lockout threshold in the Local Security Policy console.

**New LAN rules never matched traffic to the web server**
- **Symptom:** Right after replacing allow-all, `Test-NetConnection` to the web server on ports 80, 443 and 22 all failed. Live View showed the built-in "Default deny / state violation rule", not my rules.
- **Diagnosis:** That label means no rule matched at all. The rules looked correct and the host aliases they used (`ubuntu_web`, `winserver`) showed the right addresses. Replacing the alias with the typed address in the same rule made the test pass, so the aliases were the problem. I did not find why the aliases failed.
- **Fix:** Used typed addresses in rules 4, 5 and 6. **Lesson:** test each new rule, and read the log label. A built-in label means no rule of mine matched.

**The default block rule was created as a floating rule**
- **Symptom:** After adding the block rule it appeared under Floating rules.
- **Diagnosis:** I clicked the add button from the wrong view. Floating rules run before interface rules, so a block-everything rule there can override the allow rules.
- **Fix:** Deleted it and recreated it from the LAN tab, below the allow rules, with logging on. Retested: 443 passed and 3389 timed out.

**Both "Default allow LAN" rules had to be disabled, not just one**
- **Symptom:** There was an IPv4 and an IPv6 default-allow rule on the LAN.
- **Diagnosis:** Leaving the IPv6 rule on would let LAN hosts reach anything over IPv6 and skip the new rules.
- **Fix:** Unticked the enabled box on both rows, then applied. I disabled them instead of deleting them so they can be turned back on if something breaks.

## Result and takeaway

The web server went from a Lynis score of 56 to 75 with no warnings and no pending updates, and its host firewall, SSH, Apache and audit logging are all configured. The Windows server has a fixed address, a stronger password and lockout policy, and all firewall profiles on. The biggest change is on the network: the LAN went from allow-everything to an explicit rule set with a logged default block, and the retest from Kali shows that only the web ports on the web server are reachable while the LAN is not.

The main lessons: measure before changing anything, read the firewall log label (it tells you which rule matched), and check what a score change actually means instead of reading the number alone. The one rule that is not fully enforced yet is the admin-only GUI rule, because OPNsense has a hidden anti-lockout rule that always lets LAN hosts reach the firewall GUI (see Limitations).

## Limitations

- Hardening is applied to a lab with one server per role, not a full business network.
- Lynis and similar scores measure configuration, not real-world security.
- DVWA is deliberately vulnerable and sits on the hardened web server by design.
- Phishing and other attacks on users are out of scope.
- OPNsense's automatic anti-lockout rule still lets any LAN host reach the firewall GUI and SSH, so rules 1 and 2 (admin from winserver only) are not strictly enforced until that rule is disabled.
- winserver-dc is hardened with local policy only. It is not a domain controller and has no Group Policy.
- The Windows listening ports are unchanged. Exposure is limited by the firewall and segmentation, not by closing services.
- Two rules (admin SSH to the firewall and LAN outbound HTTP) are in place but were not tested individually.

## Next: Phase 3, Vulnerability Management

Scan the lab with a vulnerability scanner, rank the findings, fix the highest-risk ones and rescan.
