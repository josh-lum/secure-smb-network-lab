# Password and Access Control Policy

**Purpose:** Make sure only the right people can sign in to company systems, with only the access their job needs.

**Scope:** Every account on company systems: staff accounts, admin accounts, service accounts and remote access (SSH).

## Rules

**Passwords**
1. At least **12 characters**. A passphrase (several unrelated words) is easier to remember and harder to guess.
2. Unique: never reused across systems, and never a personal account's password.
3. Kept in the company password manager, never in a file, a browser note or on paper at the desk.
4. Changed at least every **90 days** on Windows systems, and immediately if there is any chance it was exposed.

**Lockout**

5. Accounts lock after **5 failed attempts** for **15 minutes**. Repeated lockouts are reported to IT and investigated.

**Multi-factor authentication (MFA)**

6. Required for every admin console (firewall, monitoring dashboard, server admin) and for any remote access, as soon as each system supports it. *(Planned: see risk R5.)*

**Remote access to servers**

7. SSH uses **keys only**. Password login and direct root login are turned off, and only named accounts are allowed.
8. SSH is reachable only from the internal network, never from the public zone.
9. Repeated failed logins are blocked automatically (fail2ban).

**Least privilege**

10. Staff get the access their job needs and no more. Admin rights are given to named people, for admin work only, on a separate admin account where the system allows it.
11. Default accounts are disabled or have their passwords changed before a system goes live.

**Joiners, movers and leavers**

12. Accounts are created only on the owner's request, changed when someone's role changes, and **disabled on the person's last day**.
13. Temporary or test accounts are deleted as soon as the task is done, and the deletion is checked. *(In the lab, every test account from Phase 4 was removed and verified.)*

## Responsibilities

| Role | Responsibility |
|---|---|
| All staff | Strong, unique passwords; never share them; report lockouts |
| IT | Enforce the settings above; manage accounts; review access |
| Owner | Approve new access and admin rights |

## How it is checked

- IT confirms the password and lockout settings on each system every quarter (on Windows: `net accounts` and the Local Security Policy).
- IT reviews every account and its access every quarter, and removes anything not needed.
- The monitoring system alerts on repeated failed logins; IT reviews these alerts monthly.

**Review:** yearly. **Owner:** IT.
