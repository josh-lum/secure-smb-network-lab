# Phase 3: Vulnerability Management

**Goal:** Find the weaknesses in the lab the way a security team would: scan, analyze the results, fix the highest-risk findings, rescan to prove the fix worked, and document what I chose not to fix and why.

**Security+ (SY0-701) objectives practiced:** 2.3 (types of vulnerabilities), 2.5 (mitigation techniques), 4.3 (vulnerability management: scanning, analysis, prioritization, remediation, validation, reporting), 5.2 (risk management: mitigate, accept, compensating controls)

## Progress

- [x] Scope and rules of engagement written down
- [x] Backups taken before installing the scanner
- [x] Scanner (Nessus Essentials) installed and activated on winserver-dc
- [x] Scan 1: web server, no credentials (what an outsider can see)
- [x] Scan 2: web server, with SSH credentials (what is really on the machine)
- [x] Results triaged: findings ranked, decisions made
- [x] Top finding remediated (self-signed certificate replaced with an internal-CA-signed cert)
- [x] Rescan completed and compared with the first scan
- [x] Accepted risks documented
- [ ] Scan 3: winserver-dc credentialed scan (moved to Further goals)

## Lab inventory

| VM | OS | Zone | IP | Role in Phase 3 |
|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | Filters scan traffic, logs what it blocks |
| winserver-dc | Windows Server 2025 | LAN | 10.0.10.250 (static) | **Runs the Nessus scanner**; also the client used to validate the cert fix |
| ubuntu-web | Ubuntu Server 26.04.1 LTS | DMZ | 10.0.20.10 | Main scan target (hardened Apache + DVWA) |
| kali-attacker | Kali Linux 2026.3 | Attacker | 10.0.30.10 | Shut down during scanning to free memory |

## Decisions

- **Scanner: Nessus Essentials.** Free for up to 16 addresses, widely used in industry, supports credentialed scans and report export. The alternative, OpenVAS (Greenbone), needs much more memory and a long feed download, which would strain a laptop that already lags.
- **Scanner location: winserver-dc (LAN).** It has internet access through the firewall for activation and plugin downloads, and it is the only host allowed to SSH into the web server (rule 6 in Phase 2). Kali sits in the attacker zone, where the firewall allows only 80 and 443 to the web server, so a credentialed scan is impossible from there.
- **Credentialed and non-credentialed scans.** A scan without credentials shows what an outsider sees; a credentialed scan logs in and checks installed package versions, which finds far more. Doing both shows the difference and is good evidence of the hardening.
- **The firewall shapes the results.** From the LAN the scanner can only reach 80, 443 and 22 on the web server; everything else hits the "LAN default block" rule. Ports the firewall blocks are not exposed to scan.

## 1. Scope and preparation

| Item | Value |
|---|---|
| Targets | 10.0.20.10 (ubuntu-web) this phase; 10.0.10.250 (winserver-dc) planned |
| Not scanned | The firewall, kali-attacker, anything outside the lab |
| Authorization | My own lab VMs, on a private virtual network |
| Method | Nessus Essentials from winserver-dc |

**Before installing anything:** shut down kali-attacker to free memory, and made a disk copy of winserver-dc (`winserver-phase2-done.qcow2`) so a bad scanner install could be rolled back. ubuntu-web already had `ubuntu-web-phase2-done.qcow2` from the end of Phase 2.

## 2. Install the scanner

On winserver-dc: downloaded the Nessus Windows installer from Tenable, requested a free **Nessus Essentials** activation code, installed with defaults, then activated at `https://localhost:8834` and created the admin account.

The plugin step runs in two parts: a network-bound **download** of the plugin feed (low CPU), then a CPU-bound **compile** (high CPU) that pegs the processor and makes the laptop lag. Nessus won't let you create or run a scan until the compile finishes and the dashboard reaches **My Scans**.

![Nessus ready](../screenshots/phase3-nessus-ready.png)
*Nessus Essentials running on winserver-dc, plugins loaded.*

## 3. Scan 1: web server without credentials

The outsider view: what a scanner finds with no login.

- Basic Network Scan, name `ubuntu-web no creds`, target `10.0.20.10`.

**Result:** **0 Critical / 0 High / 2 Medium / 0 Low**, plus 42 informational. Elapsed 16 minutes. The **Auth** column showed **Fail** — expected, because no credentials were supplied, so Nessus notes it could not run authenticated checks. Both Mediums were about the TLS certificate:

| Plugin | Finding | CVSS v3.0 |
|---|---|---|
| 51192 | SSL Certificate Cannot Be Trusted | 6.5 |
| 57582 | SSL Self-Signed Certificate (CN=ubuntu-web) | 6.5 |

This clean result reflects the Phase 2 hardening: only 80/443/22 are exposed, and the server leaks no version or OS banner.

![Scan 1 summary](../screenshots/phase3-scan1-nocreds-summary.png)
*Scan results with no credentials: only the two certificate findings.*

![Scan 1 firewall log](../screenshots/phase3-scan1-firewall-blocks.png)
*Firewall Live View: the scanner's probes to other ports hit the LAN default block.*

## 4. Scan 2: web server with SSH credentials

A credentialed scan logs in and reads real package versions, so it finds more and guesses less.

- Copied the scan as `ubuntu-web credentialed`, added an **SSH** credential: public-key auth, user `tree`, using the key generated on winserver-dc in Phase 2 (password login is disabled on the server), with `sudo` privilege escalation.

**Result:** the **Auth** column showed **Pass** — the key login worked, so this is a true authenticated scan. Findings: **0 Critical / 0 High / 2 Medium / 0 Low**, plus 77 informational. Elapsed 13 minutes. The extra informational items come from Nessus now enumerating installed packages; the only findings at Medium or above were the same two certificate issues.

**The headline result:** even logged in and checking every installed package version, Nessus found **no missing patches and no known-vulnerable packages** at Low or above. That is the Phase 2 patching and hardening proving out under an authenticated scan.

![Scan 2 summary](../screenshots/phase3-scan2-creds-summary.png)
*Credentialed scan: Auth Pass, still only the two certificate findings at Medium.*

## 5. Analyze and prioritize

Both scans agree: the only actionable findings are the two certificate issues, which share one root cause — the self-signed certificate created in Phase 2.

| Finding | Plugin | Severity | Real? | Reachable from attacker zone? | Decision |
|---|---|---|---|---|---|
| SSL Certificate Cannot Be Trusted | 51192 | Medium 6.5 | Yes | Yes (443) | Remediate |
| SSL Self-Signed Certificate | 57582 | Medium 6.5 | Yes | Yes (443) | Remediate |
| 77 informational items | — | Info | n/a | — | No action (service/port detection) |

A self-signed certificate is a genuine weakness — nothing verifies the server's identity, which makes a man-in-the-middle easier — so I chose to remediate rather than simply accept it, both to fix the finding and to practice certificate management.

## 6. Remediate: replace the self-signed certificate

Instead of buying a public certificate (pointless for an internal lab), I did what an internal IT team does: stood up a small **internal certificate authority**, signed the web server's certificate with it, and distributed the CA's root to the client that needs to trust it.

Steps on ubuntu-web:
1. Created an internal root CA (`Home Lab Root CA`, 4096-bit, 10-year).
2. Generated a new server key and CSR for `ubuntu-web`.
3. Signed the server certificate with the CA, adding a **Subject Alternative Name** for `DNS:ubuntu-web` and `IP:10.0.20.10` (modern clients require SAN, not just CN).
4. Configured Apache to send the CA as the chain (`SSLCertificateChainFile`) and reloaded.

Then on winserver-dc: copied the CA root certificate over with `scp` and imported it into the machine's **Trusted Root Certification Authorities** store.

**Verification on the server:**
```
issuer=  C=US, O=Home Lab, CN=Home Lab Root CA
subject= C=US, O=Home Lab, CN=ubuntu-web
X509v3 Subject Alternative Name: DNS:ubuntu-web, IP Address:10.0.20.10
```

![Cert trusted in browser](../screenshots/phase3-cert-trusted-browser.png)
*After importing the CA on winserver, Edge loads `https://10.0.20.10` with a padlock and no warning — the client now trusts the server.*

## 7. Rescan and validate

Re-ran the credentialed scan with the same settings.

**Result:** the browser now trusts the certificate, but Nessus **still reports 51192 and 57582**. The rescan output shows why — the chain now ends in `CN=Home Lab Root CA`, a self-signed root that Nessus does not carry in its own trusted-CA list. This is the key lesson of the exercise: **certificate trust is established per validator.** A private CA only helps the parties you distribute its root to. The client I control (winserver) trusts the server; a third-party scanner that doesn't carry my root still does not, exactly as a random internet client wouldn't.

| Measurement | Before | After |
|---|---|---|
| Critical / High / Low findings | 0 / 0 / 0 | 0 / 0 / 0 |
| Medium findings | 2 (cert) | 2 (cert, see note) |
| Informational (credentialed) | 77 | 77 |
| Certificate type | Self-signed (CN=ubuntu-web) | CA-signed by internal CA, with SAN |
| Trust from the controlled client (winserver browser) | Untrusted (warning) | **Trusted (padlock)** |
| Trust from a third-party scanner (Nessus) | Untrusted | Untrusted (lacks the private root) |

**Decision on the residual finding:** accept. The real-world risk is reduced — the actual client now verifies the server's identity — and the remaining Nessus finding is expected for a private CA in an isolated lab. Fully clearing it in Nessus would require adding my root to the scanner's own trust store (see Further goals).

![Rescan summary](../screenshots/phase3-rescan-summary.png)
*Rescan: same two findings remain because the scanner does not trust the private CA.*

## Accepted risks

| Finding | Why I am not fixing it further | Compensating control |
|---|---|---|
| DVWA's built-in flaws | Deliberate target for Phase 4 | Contained in the DMZ: attacker zone reaches only 80/443, and the DMZ cannot reach the LAN |
| Certificate not trusted by third parties (51192 / 57582) | Private internal CA by design; no public users | The controlled client trusts it; traffic stays inside the isolated lab |

## Backups

| Item | Method | Status |
|---|---|---|
| ubuntu-web (end of Phase 2) | `ubuntu-web-phase2-done.qcow2` | Done |
| winserver-dc (before installing the scanner) | `winserver-phase2-done.qcow2` | Done |
| ubuntu-web (after cert remediation) | `ubuntu-web-phase3-done.qcow2` | [ ] |

## Problems and fixes

**Plugin step looked stuck**
- **Symptom:** The Nessus dashboard sat on "downloading / compiling plugins" for a long time and the laptop locked up; I could not create a scan.
- **Diagnosis:** The feed download is network-bound (low CPU) and the compile that follows is CPU-bound (pegs the processor). Watching the `nessusd` process, CPU was flat during download and climbed during compile.
- **Fix:** Waited it out and tracked progress with `Get-Process nessusd` (CPU climbing = compiling) rather than guessing from the browser. Did not restart the service, which would restart the compile.

**SSH from the host would not connect**
- **Symptom:** `ssh tree@10.0.20.10` from the host laptop terminal failed.
- **Diagnosis:** The Phase 2 UFW rule allows SSH only from the LAN subnet (10.0.10.0/24); the host is not on it, and the key lives on winserver.
- **Fix:** Ran SSH from winserver (in-subnet, has the key), and used the serial console for host-side work.

**Remediated certificate still flagged by Nessus**
- **Symptom:** After signing the cert with the internal CA and confirming the browser trusted it, the rescan still reported 51192 and 57582.
- **Diagnosis:** Nessus validates against its own bundled CA list, separate from the Windows trust store, and does not carry my private root.
- **Fix:** Documented it as a per-validator trust result and accepted the residual finding; added "make Nessus trust the CA" to Further goals.

## Result and takeaway

An authenticated vulnerability scan of the hardened web server found **no missing patches and no vulnerable packages** — only a self-signed certificate at Medium. I remediated it the real-world way, by running an internal CA, issuing a SAN certificate, and distributing the root to the client, which then trusted the server (padlock, no warning). The rescan taught the sharper lesson: the scanner still flagged it because trust is established per validator, and a private CA only helps parties that carry its root.

The main takeaways: a clean credentialed scan is a direct measure that the Phase 2 hardening held; scanner findings are a starting point, not a verdict — confirm the root cause before acting; and "fixed" depends on *whose* trust you mean.

## Further goals

Things I would do with more time, listed so the scope is explicit:

- **Make Nessus trust the internal CA**, then rescan to clear 51192/57582 in the scanner as well — this closes the loop fully and practices managing a scanner's trust store. (Requires adding the root to Nessus's CA store and reloading the service.)
- **Scan 3: credentialed scan of winserver-dc** (10.0.10.250) with local Administrator credentials, to cover the Windows side.
- **External view from Kali**: `nmap -sV --script vuln -p 80,443 10.0.20.10` from the attacker zone, to compare what an outsider in that zone can learn with what the credentialed scan sees.

## Limitations

- Nessus Essentials is capped at 16 addresses and has fewer web-application checks than the paid product, so it will not find every DVWA flaw. Phase 4 tests those by attacking them directly.
- The scanner runs on the same laptop as the targets, so scan timing says nothing about real networks.
- Scanners produce false positives and miss things; a clean scan is not proof a system is secure.
- Only the web server was scanned this phase; the Windows credentialed scan is a Further goal.

## Next: Phase 4, Attack and Detect

Stand up Wazuh on a monitoring host, enroll the web server and the Windows server as agents, run controlled attacks from Kali, and show the alerts appear.
