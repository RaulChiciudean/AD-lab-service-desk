# Incident Casebook — AD Security Events

Analyst-style write-ups for the Wazuh alerts generated in this lab (see
[wazuh-ad-detection.md](wazuh-ad-detection.md) for how they were produced),
written as if triaging them on a SOC L1 shift: what the alert says, what I
checked, and what I would do next.

## Case 1 — Repeated failed logons (Event ID 4625)

**Alert:** Wazuh rule 60122, level 5, 3 hits
**Source:** domain controller `AD-DC01`, `10.0.2.50` (console logon screen, logon type 2)
**Account:** Administrator

### What the alert shows
Three failed logon attempts (Event ID 4625) against the local Administrator account,
generated from the domain controller's own console logon screen, logon type 2
(interactive) — not a network logon type (3), so this was not a remote attack attempt.
Exact time of the attempts: see the event timestamp in Wazuh Threat Hunting (I generated
these live, so the timestamp is whenever this test was run — fill in from the dashboard
if you want the precise time in here).

### Triage questions I asked
- Is this one account or many? (single-account brute-force vs. password spray)
- Is the source internal (domain-joined client) or external?
- Did any attempt succeed right after the failures?

### Investigation steps
1. Checked Wazuh Threat Hunting for related events in the same time window — only the
   3 failed attempts, no successful logon (4624) and no other accounts involved.
2. Checked whether the account got locked out (Event ID 4740) — it did not, since the
   lab's default lockout threshold wasn't configured to trigger at 3 attempts.
3. Confirmed no successful logon followed the failures.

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
Account `test.wazuh` created with `New-ADUser` run from the domain controller `AD-DC01`
(`10.0.2.50`) under the Administrator account, which is the only account with rights to
create users in this lab. The account landed in the domain root, not one of the
HR/IT/Sales OUs, since it was created purely to trigger the detection, not to represent
a real employee.

### Triage questions I asked
- Was this creation authorized/expected (change ticket, known admin activity)?
- What group was the account added to right after creation?

### Investigation steps
1. Checked who has permission to create accounts in this lab — only the built-in
   Administrator account, so the actor was known and expected.
2. Checked for immediate follow-up actions on the same account — see Case 3, where it
   was added to Domain Admins a few minutes later as part of the same test.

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
`test.wazuh` added to the **Domain Admins** security group via `Add-ADGroupMember`, run
from the domain controller under the Administrator account — the same session that
created the account in Case 2. Removed again shortly after with `Remove-ADGroupMember`,
which is the second of the two recorded hits for this rule.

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
Severity level alone doesn't tell the whole story, a level 5 alert can
be completely routine, while a level 12 alert (Domain Admins membership change) demands
an immediate reaction almost regardless of context, because the blast radius of that one
action is so much bigger. 

What actually decides whether an alert is urgent is
the context around it: who the actor is, whether the action matches an expected change,
and what happened immediately before and after. Writing these cases up also made me
think about handoffs, if I were passing an open alert to the next shift I'd want to
give them the verdict and the reasoning, not just the raw alert so they don't have to
redo the same investigation from zero.
