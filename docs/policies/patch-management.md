# Patch Management Policy

**Purpose:** Keep software up to date so known weaknesses are fixed before attackers can use them.

**Scope:** Every company system: servers, the firewall, staff computers and the applications on them.

## Rules

1. **Deadlines by severity**, counted from the day the update is released:

   | Severity | Deadline | Examples |
   |---|---|---|
   | Critical, or being exploited now | **7 days** (48 hours for the public web server) | Remote code execution, a flaw in the news |
   | High | **14 days** | Privilege escalation |
   | Medium and low | **30 days** | Everything else |

2. **Automatic security updates** are turned on wherever the system supports them (on Ubuntu: unattended-upgrades).
3. **Monthly patch check.** On the first working day of the month, IT checks every system for pending updates, including ones automatic updates do not cover, and applies them.
4. **Backup first.** Take a snapshot or backup before a large update, so it can be rolled back (see the change management policy).
5. **Check after patching.** Confirm the service still works, then re-run a vulnerability scan to confirm the fix.
6. **Patching is part of recovery.** A system restored from backup is patched before it goes back into service, because the backup may be older than the latest updates. *(Added after Phase 5, where 3 updates were pending on the recovered server.)*
7. **Exceptions** (an update that breaks something) are written down with a reason, a compensating control and a date to try again, and approved by the owner.

## Responsibilities

| Role | Responsibility |
|---|---|
| IT | Apply updates on time, check results, record exceptions |
| Owner | Approve exceptions and maintenance windows |
| All staff | Restart computers when asked; never postpone updates for more than a day |

## How it is checked

- A credentialed vulnerability scan (Nessus) every quarter and after major changes. *(Phase 3 found no missing patches on the hardened web server.)*
- A configuration audit (Lynis) on Linux servers every quarter.
- The monthly check is recorded: date, systems, updates applied, any exceptions.

**Review:** yearly. **Owner:** IT.
