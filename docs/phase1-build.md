# Phase 1: Build the Segmented Network

**Goal:** Build a small-business network on one laptop with three isolated zones (LAN, DMZ, Attacker) separated by a firewall, then prove the segmentation works with evidence.

**Security+ (SY0-701) objectives practiced:** 1.2 (least privilege, zero trust concepts), 3.2 (network segmentation, screened subnet, ACLs), 4.5 (modifying firewall rules and access controls)

## Progress

- [x] Virtualization stack installed (KVM, libvirt, virt-manager)
- [x] Isolated networks created (lan, dmz, attacker)
- [x] OPNsense firewall installed and reachable from the LAN
- [x] Windows Server, Ubuntu web server and Kali VMs built and addressed
- [x] Firewall rules written
- [x] Segmentation tests run, with log evidence

## Lab inventory

| VM | OS | Zone | IP | Role | Size |
|---|---|---|---|---|---|
| opnsense | OPNsense 26.7 | All zones | WAN 192.168.122.93, LAN 10.0.10.1, DMZ 10.0.20.1, Attacker 10.0.30.1 | Firewall and router | 2 vCPU, 2 GB RAM, 20 GB disk |
| winserver-dc | Windows Server 2025 | LAN | 10.0.10.178 (DHCP) | Future domain controller (not promoted yet) | 4 vCPU [confirm], 4 GB RAM, 50 GB disk |
| ubuntu-web | Ubuntu Server 26.04.1 LTS | DMZ | 10.0.20.10 (static) | Apache web server | [vCPU], [RAM], [disk] |
| kali-attacker | Kali Linux 2026.3 | Attacker | 10.0.30.10 (static) | Attack and test machine | [vCPU], [RAM], [disk] |

**Host:** Framework 16 laptop running Ubuntu, with KVM/QEMU, libvirt and virt-manager.

## Network layout

```mermaid
flowchart TB
    NET[Internet via libvirt NAT<br/>192.168.122.0/24] --- FW
    FW[OPNsense firewall<br/>WAN .93 / LAN .1 / DMZ .1 / Attacker .1]
    FW --- LAN[LAN 10.0.10.0/24<br/>winserver-dc 10.0.10.178]
    FW --- DMZ[DMZ 10.0.20.0/24<br/>ubuntu-web 10.0.20.10]
    FW --- ATK[Attacker 10.0.30.0/24<br/>kali-attacker 10.0.30.10]
    ATK -. HTTP/HTTPS only .-> DMZ
    ATK -. blocked .-x LAN
    DMZ -. blocked .-x LAN
```
![Network diagram](../screenshots/Network-diagram.png)



## 1. Virtualization stack

Installed KVM, libvirt and virt-manager on the Ubuntu host. Virtual disks are thin-provisioned qcow2 files, and ISOs and disks live in `/var/lib/libvirt/images/`.

![Virtual networks](../screenshots/phase1-networks.png)
*Isolated virtual networks created in libvirt.*

## 2. Isolated networks

Each zone is an isolated layer-2 libvirt network with no host IP and no DHCP, so the host cannot route traffic between zones. Only the firewall can.

```bash
export LIBVIRT_DEFAULT_URI=qemu:///system
for n in lan dmz attacker; do
  printf "<network>\n  <name>%s</name>\n  <bridge name='virbr-%s' stp='on' delay='0'/>\n</network>\n" $n $n > /tmp/$n.xml
  virsh net-define /tmp/$n.xml
  virsh net-start $n
  virsh net-autostart $n
done
```

| Network | Subnet | Purpose |
|---|---|---|
| default | 192.168.122.0/24 | NAT to the internet (firewall WAN) |
| lan | 10.0.10.0/24 | Internal business systems |
| dmz | 10.0.20.0/24 | Public-facing servers (screened subnet) |
| attacker | 10.0.30.0/24 | Attack machine, treated as hostile |

## 3. Firewall VM

OPNsense has four virtio NICs, one per network: default (WAN), lan, dmz and attacker. Interfaces and IPs were assigned from the console menu, then the web GUI was reached from the Windows server on the LAN.

![OPNsense NICs](../screenshots/phase1-opnsense-nics.png)
![OPNsense console menu](../screenshots/phase1-opnsense-menu.png)
![OPNsense dashboard](../screenshots/phase1-opnsense-dashboard.png)

A snapshot named `opnsense-gui-configured` was taken once the GUI worked.

## 4. Remaining VMs

- **Windows Server 2025** needed the VirtIO storage driver (viostor) during setup and the VirtIO guest tools afterward to get a network adapter. It is UEFI, so it is backed up with a disk copy, not a libvirt snapshot.
- **Ubuntu Server 26.04.1** was installed with the standard server profile, static IP 10.0.20.10, then Apache.
- **Kali 2026.3** was installed with static IP 10.0.30.10.

![Windows server network config](../screenshots/phase1-winserver-ipconfig.png)
*The server received 10.0.10.178 from the firewall's LAN DHCP.*

## 5. Firewall rules

OPNsense evaluates rules per ingress interface, top to bottom, first match wins. Optional interfaces (DMZ and Attacker) are default deny, so anything not explicitly allowed is dropped.

### OPT1 (DMZ)

| # | Action | Protocol | Destination | Description | Evidence |
|---|---|---|---|---|---|
| 1 | Block (log) | any | LAN net | DMZ to LAN blocked (no pivoting) | `phase1-opnsense-log-dmz-blocked.png`, `phase1-ubuntu-dmz-tests.png` |
| 2 | Pass | TCP/UDP | This Firewall, port 53 | DMZ DNS to firewall | Package index and name lookups worked (`phase1-ubuntu-apt-apache.png`) |
| 3 | Pass | TCP | Not 10.0.0.0/8, port 80 | DMZ outbound HTTP | `apt install apache2` succeeded |
| 4 | Pass | TCP | Not 10.0.0.0/8, port 443 | DMZ outbound HTTPS to internet | `curl -sI https://www.ubuntu.com` returned HTTP/2 301 |
| 5 | Pass (temporary) | ICMP | This Firewall | Temporary ping test | `phase1-ubuntu-ping.png`, `phase1-opnsense-rule-icmp.png`. To be removed in Phase 2 |

![OPT1 rules](../screenshots/phase1-opnsense-rules-opt1.png)

### OPT2 (Attacker)

| # | Action | Protocol | Destination | Description | Evidence |
|---|---|---|---|---|---|
| 1 | Pass | TCP | 10.0.20.10, port 80 | Attacker to DMZ web (HTTP) | `phase1-kali-curl-nmap-dmz.png` (curl 200 OK, port 80 open) |
| 2 | Pass | TCP | 10.0.20.10, port 443 | Attacker to DMZ web (HTTPS) | `phase1-kali-nmap-443-closed.png` (closed means the firewall allowed it) |
| 3 | Block (log) | any | LAN net | Attacker to LAN blocked | `phase1-opnsense-log-attacker-blocked.png` |

![OPT2 rules](../screenshots/phase1-opnsense-rules-opt2.png)

### LAN

Default allow-all, kept for now so the build could be finished. **To be tightened in Phase 2.**

**Design notes:**
- One port per rule, and the protocol must be TCP or UDP before a port can be set.
- Everything not listed is dropped by default deny. For example, Kali's DNS queries to the firewall show up as "Default deny" in the log, and its scan of port 22 on the web server reports `filtered`.
- The OPNsense log label drops the parentheses from rule descriptions, so "(no pivoting)" appears as "no pivoting".
- Rules marked "auto-generated" in the rule list are system rules, not mine.

## 6. Testing segmentation

A block is only counted as proven when the firewall log shows the entry with my rule's description. A failed ping alone proves nothing, because default deny and host firewalls also drop silently.

| Test | Expected | Result | Evidence |
|---|---|---|---|
| LAN host browses DMZ web server on port 80 | Allowed | Apache default page loads (LAN is still allow-all) | `phase1-windows-apache-page.png` |
| Kali to DMZ web on port 80 (`curl`, `nmap -p 80`) | Allowed | 200 OK, port 80 open | `phase1-kali-curl-nmap-dmz.png` |
| Kali to DMZ web on port 443 (`nmap -Pn -p 443 10.0.20.10`) | Allowed by firewall | `closed` (no HTTPS listener yet) | `phase1-kali-nmap-443-closed.png` |
| Kali scans LAN (`nmap -Pn 10.0.10.178`) | Blocked and logged | All ports blocked, logged as "Attacker to LAN blocked" | `phase1-opnsense-log-attacker-blocked.png` |
| DMZ host to LAN (`nc -vz -w 3 10.0.10.178 445`) | Blocked and logged | Timed out, logged as "DMZ to LAN blocked no pivoting" | `phase1-opnsense-log-dmz-blocked.png`, `phase1-ubuntu-dmz-tests.png` |
| DMZ host outbound HTTPS (`curl -sI https://www.ubuntu.com`) | Allowed | HTTP/2 301 | `phase1-ubuntu-dmz-tests.png` |

![Attacker blocked from LAN](../screenshots/phase1-opnsense-log-attacker-blocked.png)
*Live View: the Kali scan of the LAN host is blocked by the "Attacker to LAN blocked" rule.*

![DMZ blocked from LAN](../screenshots/phase1-opnsense-log-dmz-blocked.png)
*Live View: the compromised-web-server scenario. The DMZ host cannot reach the LAN, which stops pivoting.*

![Apache reachable from LAN](../screenshots/phase1-windows-apache-page.png)
*A LAN host reaches the DMZ web server on port 80.*

![DMZ tests from ubuntu-web](../screenshots/phase1-ubuntu-dmz-tests.png)
*From the DMZ host: the connection to the LAN times out, and outbound HTTPS works.*

![Kali port 443 scan](../screenshots/phase1-kali-nmap-443-closed.png)
*Port 443 on the web server reports `closed`: the firewall let the probe through and the host answered.*

## 7. Backups

| Item | Method | Status |
|---|---|---|
| opnsense | libvirt snapshot `opnsense-gui-configured` | Done |
| winserver-dc | Shut down, copy qcow2 (`winserver-clean-network.qcow2`) | Done |
| ubuntu-web | Shut down, copy qcow2 | [ ] |
| kali-attacker | Shut down, copy qcow2 | [ ] |
| OPNsense config | Sanitized export in `configs/` | [ ] |

## Problems and fixes

**KVM stopped working after every reboot**
- **Symptom:** virt-manager warned that KVM was unavailable and `/dev/kvm` was missing after each reboot. `sudo modprobe kvm_amd` fixed it only until the next reboot.
- **Diagnosis:** `/etc/modprobe.d/blacklist-kvm.conf` was blacklisting the module at boot.
- **Fix:** Renamed the file to `.disabled`, ran `sudo update-initramfs -u` and rebooted. Confirmed with `lsmod | grep kvm` and `ls -l /dev/kvm`.

**Snapshot of the Windows VM failed**
- **Symptom:** "internal snapshots of a VM with pflash based firmware are not supported".
- **Diagnosis:** UEFI VMs cannot use libvirt internal snapshots.
- **Fix:** Shut the VM down and copied its qcow2 file as the backup.

**Windows installer showed no disk**
- **Symptom:** The installer offered no drive to install on.
- **Diagnosis:** Windows has no built-in driver for the virtio disk controller.
- **Fix:** Loaded `viostor` from the virtio-win ISO during setup.

**Windows had no network adapter**
- **Symptom:** No NIC after installation.
- **Diagnosis:** The virtio network driver was missing.
- **Fix:** Installed `virtio-win-gt-x64.msi`. A harmless "NCB in use" error appeared on `ipconfig /renew`, and the server then received 10.0.10.178.

**ISO permission error**
- **Symptom:** "emulator might not have search permissions for the path".
- **Diagnosis:** The ISO sat in my home directory, which the libvirt emulator cannot read.
- **Fix:** Moved ISOs to `/var/lib/libvirt/images/`.

**DHCP failed on DMZ and Attacker VMs**
- **Symptom:** The Ubuntu and Kali installers could not autoconfigure the network.
- **Diagnosis:** Optional interfaces are default deny, so DHCP requests to the firewall were dropped.
- **Fix:** Used static IPs (10.0.20.10 and 10.0.30.10) with the firewall as gateway and DNS.

**DMZ host could not ping the firewall**
- **Symptom:** 100% packet loss from ubuntu-web to 10.0.20.1.
- **Diagnosis:** No rule allowed ICMP on the DMZ interface.
- **Fix:** Added a temporary ICMP pass rule to confirm connectivity (3/3 replies). It is marked for removal in Phase 2.

**Rule would not save**
- **Symptom:** "Destination ports are only valid for tcp or udp type rules".
- **Fix:** Set the protocol to TCP or TCP/UDP before choosing a port. Each port also needs its own rule.

**apt install returned 404 errors**
- **Symptom:** `apt install apache2` failed with 404s from the Ubuntu security mirror.
- **Diagnosis:** The package index was stale.
- **Fix:** Ran `sudo apt update`, then reinstalled.

**Port 443 showed `filtered` instead of `closed`**
- **Symptom:** nmap from Kali showed 443 as `filtered`, and Live View showed the DMZ host's outbound HTTPS hitting "Default deny".
- **Diagnosis:** The log showed 443 traffic matching default deny, and the rule lists showed I had only created port 80 rules.
- **Fix:** Added a TCP 443 rule on each interface. nmap then reported `closed`, and `curl` over HTTPS from the DMZ worked. **Lesson:** `filtered` means a firewall dropped the packet, while `closed` means the host answered.

## Result and takeaway

Traffic between zones now follows least privilege. The attacker can reach only the web ports on the DMZ web server, and neither the attacker nor a compromised DMZ host can reach the LAN. Every block is shown in the firewall log under my own rule's description.

**Takeaway:** a failed connection does not prove a rule works. Proof is the log entry with the rule's name. I also learned that a plan on paper can miss a port, and the log is how I found it.

## Limitations

- The LAN is still allow-all, to be tightened in Phase 2.
- The Windows server is not yet a domain controller.
- Apache has no HTTPS listener yet.
- This lab tests network-level attacks only. It cannot simulate phishing or other attacks on users, which matter a great deal for small businesses.

## Next: Phase 2, Harden

Harden each machine (Lynis before and after, CIS and Group Policy), tighten the LAN rules, remove the temporary ICMP rule, apply the pending updates on ubuntu-web, back up and then promote the Windows server to a domain controller, and install DVWA.
