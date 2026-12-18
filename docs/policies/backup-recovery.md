# Backup and Recovery Policy

**Purpose:** Make sure the business can get its systems and data back, quickly and recently enough, after a failure, a mistake or an attack.

**Scope:** Every server and the firewall configuration. (Staff files belong on company file storage, which is covered as part of the server that holds them.)

## Targets

| System | Recovery time (RTO) | Recovery point (RPO) |
|---|---|---|
| Public web server | 4 hours | 24 hours |
| Firewall | 4 hours | Last change |
| Monitoring server | 1 day | 1 week (alerts are also exported for incidents) |
| Admin server | 1 day | 24 hours |

## Rules

1. **Back up after every change** and **on a schedule**: daily for the web server, weekly for the others. The firewall configuration is exported after every rule change.
2. **3-2-1:** at least three copies of important data, on two different kinds of storage, with **one copy off the main machine**. *(The lab keeps all copies on one disk; see risk R3.)*
3. **Consistent copies.** Shut a server down, or use a proper snapshot, before copying its disk, so the copy is not taken mid-write.
4. **Hash every backup** (SHA-256) when it is made, and check the hash before restoring.
5. **Name backups clearly**, with the system, the state and the date (for example `ubuntu-web-phase5-clean.qcow2`).
6. **Protect backups** like the systems they copy: they are Confidential. Only IT can read or delete them.
7. **Check the age of the newest backup** every week, not just that a backup exists. *(Phase 5's lesson: the only backup was 3 days old, and restoring it would have switched off monitoring.)*
8. **Test a restore every quarter**, timed, and compare the time with the target. A restore is only finished when the service is checked: it answers, sign-ins work, monitoring reports, and pending patches are applied.

## Responsibilities

| Role | Responsibility |
|---|---|
| IT | Run, check and test backups; record results |
| Owner | Set the targets; approve the cost of off-site storage |

## How it is checked

- Weekly: the newest backup of each system is within its RPO.
- Quarterly: a timed test restore, recorded with the time taken and whether it met the RTO. *(Phase 5 measured about 32 seconds for the web server.)*
- After any incident: the post-incident review asks whether the backups were good enough.

**Review:** yearly, or after any restore. **Owner:** IT.
