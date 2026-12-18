# Change Management Policy

**Purpose:** Make changes to company systems safely: planned, reversible, tested and recorded.

**Scope:** Changes to servers, the firewall, network settings, monitoring and security settings. Routine password resets and adding users through the normal process are not changes under this policy.

## Rules

1. **Plan it.** Before changing anything, write one or two lines: what will change, why, and how to undo it.
2. **Approval.** Normal changes are approved by IT. Changes that cause downtime, or touch the firewall's rules between zones, are also approved by the owner. Emergency changes (during an incident) can be made at once and recorded afterwards.
3. **Have a way back.** Take a snapshot or backup first, named for the change (for example the firewall snapshots `phase4-start` and `ir-containment`).
4. **Do not lock yourself out.** Keep the old access working until the new one is proven. *(In the lab: the SSH key was tested before password login was turned off, and the allow-all rule stayed until the new LAN rules were tested.)*
5. **Firewall rules:** describe every rule clearly, put allow rules above block rules (the firewall uses the first rule that matches), and use typed addresses instead of aliases where aliases have proven unreliable.
6. **Test it.** Check that the change works and that nothing else broke. For a firewall change, the proof is a log entry showing the rule's description, not just a failed connection.
7. **Temporary changes are removed** when their purpose ends, and the removal is checked. *(Phase 4's temporary rules and test accounts were all removed and verified.)*
8. **Record it.** Date, what changed, who, the snapshot name, and the test result.
9. **Back up after** a significant change, so the newest backup includes it.

## Responsibilities

| Role | Responsibility |
|---|---|
| IT | Plan, snapshot, make, test and record changes |
| Owner | Approve changes that cause downtime or alter zone rules |

## How it is checked

- IT reviews the change record monthly, alongside the firewall rules, and removes anything temporary that is still in place.
- Any problem caused by a change is reviewed like an incident.

**Review:** yearly. **Owner:** IT.
