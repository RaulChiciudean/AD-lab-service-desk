# Incident Casebook — AD Security Events

Analyst-style write-ups for the Wazuh alerts generated in this lab (see
[wazuh-ad-detection.md](wazuh-ad-detection.md) for how they were produced),
written as if triaging them on a SOC L1 shift: what the alert says, what I
checked, and what I would do next.

## Case 1 — Repeated failed logons (Event ID 4625)

**Alert:** Wazuh rule 60122, level 5, 3 hits
**Source:** [host/IP]
**Account:** Administrator

### What the alert shows
[paste/describe the raw alert fields: source IP, target account, logon type, timestamp]

### Triage questions I asked
- Is this one account or many? (single-account brute-force vs. password spray)
- Is the source internal (domain-joined client) or external?
- Did any attempt succeed right after the failures?

### Investigation steps
1. [checked Wazuh Threat Hunting for related events around the same timestamp]
2. [checked if the account got locked out — Event ID 4740]
3. [confirmed no successful logon followed]

### Verdict
Benign — self-generated test (failed sign-in attempts from the domain controller
logon screen).

### What I'd do in production
- Correlate with 4740 (account lockout) and 4768/4769 (Kerberos) for the same account.
- Check source IP reputation if external.
- If the pattern repeats across multiple accounts, suspect password spray and escalate to L2.

---

## Case 2 — New account created (Event ID 4720)

**Alert:** Wazuh rule 60109, level 8, 1 hit
**Account created:** test.wazuh

### What the alert shows
[fields: who created it, when, from which host]

### Triage questions I asked
- Was this creation authorized/expected (change ticket, known admin activity)?
- What group was the account added to right after creation?

### Investigation steps
1. [checked who has permission to create accounts in this OU]
2. [checked immediate follow-up actions on the same account — see Case 3]

### Verdict
Benign — lab test account created via PowerShell (`New-ADUser`) for detection testing.

### What I'd do in production
- Unexplained account creation outside a change window is a high-priority item to escalate.
- Check whether the creating account itself shows other unusual activity that shift.

---

## Case 3 — Privilege escalation: added to Domain Admins (Event ID 4728)

**Alert:** Wazuh rule 60159, level 12, 2 hits (add + my own removal)
**Account:** test.wazuh

### What the alert shows
[fields: account added, group, who performed the action, timestamp]

### Triage questions I asked
- Is this the highest-privilege group in the domain? (yes — Domain Admins)
- Was it added and then removed quickly (looks like testing), or does it persist?

### Investigation steps
1. Confirmed this was my own PowerShell command (`Add-ADGroupMember`), not an attacker.
2. Removed the account from the group (`Remove-ADGroupMember`) and documented the cleanup.

### Verdict
Benign — self-generated test event.

### What I'd do in production
- Any unplanned addition to Domain Admins is a **stop-and-escalate-immediately** event,
  not something to triage alone as L1.
- Would notify the domain admin team and check for other recent AD changes by the same
  actor (other 4728/4756 events, GPO changes).

## Summary table

| Case | Event ID | Severity (Wazuh level) | My verdict | Real-world action |
|---|---|---|---|---|
| Repeated failed logons | 4625 | 5 | Benign (self-test) | Correlate with lockout + Kerberos events |
| Account created | 4720 | 8 | Benign (self-test) | Verify against change record |
| Added to Domain Admins | 4728 | 12 | Benign (self-test) | Immediate escalation, not L1-only triage |

## What this exercise taught me
[reflection: how severity levels map to real urgency, why context matters more than
the raw event, how I'd structure a handoff note for the next shift]
