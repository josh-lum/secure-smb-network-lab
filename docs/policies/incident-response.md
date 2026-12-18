# Incident Response Policy

**Purpose:** Handle security incidents the same way every time: quickly, without destroying evidence, and learning from each one.

**Scope:** Any event that may harm the confidentiality, integrity or availability of company systems or data: an alert, a report from staff, a lost device, or a message from outside.

## Roles

| Role | Who | Does |
|---|---|---|
| Incident lead | IT | Runs the response, makes the technical calls |
| Analyst | IT (or an outside provider for a large incident) | Investigates logs and systems |
| System owner | Owner | Approves downtime, decides who is told |

## Severity

| Level | Meaning | Response |
|---|---|---|
| Low | An alert, no sign of real hostile activity | Review within 1 working day |
| Medium | Confirmed hostile activity, no impact | Start within 4 hours |
| High | Confirmed compromise or data exposure | Start at once; tell the owner at once |

## Process (NIST incident response lifecycle)

1. **Prepare.** Keep this policy, working backups, central logging and a contact list current.
2. **Detect and analyze.** Confirm the alert in a second source (a host log, the firewall log). Record what happened, which systems, from where, when, and whether it succeeded. Set the severity.
3. **Preserve evidence first.** Copy and hash (SHA-256) the relevant logs before changing anything, and keep a chain-of-custody record: what, from where, when, by whom.
4. **Contain.** Block the source at the firewall, at the **top** of the rule list. If the host itself is compromised, disconnect it from the network without shutting it down, so memory and logs survive. Snapshot the firewall before changing it.
5. **Eradicate.** Check for anything left behind (new accounts, keys, scheduled tasks, web shells, changed files), remove it, and fix the weakness that let it in.
6. **Recover.** Restore from a known-good backup if needed (check its age first), patch, and verify: the service answers, sign-ins work, monitoring reports again.
7. **Review.** Within 2 weeks, write down the root cause, what worked, what did not, and turn each lesson into a change with an owner and a date.

## Rules

- Record times in **UTC**, and note the time zone of every source.
- Do not "clean up" before evidence is preserved.
- Do not talk about an incident outside the business until the owner agrees. If personal data may be involved, the owner checks the legal duty to notify.
- Containment rules stay in place until the review is closed.

## How it is checked

- One exercise a year: a simulated incident run end to end. *(Phase 5 was the first: a five-stage attack, contained with one firewall rule, recovered with a measured RTO.)*
- Each real incident ends with a written review.

**Review:** yearly, and after every High incident. **Owner:** IT, approved by the business owner.
