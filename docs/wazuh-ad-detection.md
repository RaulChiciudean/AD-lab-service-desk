# Detecting Active Directory Security Events with Wazuh

## Goal
Connect the existing Wazuh SIEM (from the [Home-lab-Wazuh-SIEM-brute-force-FIM-detection]
(https://github.com/RaulChiciudean/Home-lab-Wazuh-SIEM-brute-force-FIM-detection) project)
to this Active Directory domain, so that security-relevant Windows events (failed logons,
account creation, privilege escalation) are collected and detected centrally, instead of
only being visible in the local Windows Event Viewer.

## Architecture
| Component | Role | Address |
|---|---|---|
| Wazuh manager/indexer/dashboard | Existing SIEM from Project 1, reused as-is | 10.0.2.3 |
| Active Directory domain controller | Monitored endpoint (new Wazuh agent installed) | 10.0.2.50 |
| Network | Same VirtualBox NAT Network as the rest of the lab | 10.0.2.0/24 |

The domain controller did not need a new SIEM: a lightweight Wazuh **agent** was installed
on it, which forwards Windows Event Log data to the manager already built in Project 1.

## Setup
1. Verified network reachability from the domain controller to the manager on the Wazuh
   agent ports (1514 data, 1515 agent registration) with `Test-NetConnection`.
2. Registered a new agent (`AD-DC01`) from the Wazuh dashboard (Agents management ->
   Deploy new agent), targeting the manager at 10.0.2.3.
3. Installed the generated agent package on the domain controller via PowerShell and
   started the `WazuhSvc` service.
4. Confirmed the agent reached **Active** status in the dashboard.
5. Verified that the agent's default configuration (`ossec.conf`) already collects the
   `Security`, `System` and `Application` Windows event channels via `eventchannel`
   log format - no extra configuration was needed.

![Agent registered and active](../screenshots/[agent-active].png)

## Detections verified
Three real Active Directory security events were generated on purpose and confirmed as
alerts in the Wazuh dashboard (Threat Hunting), filtered by `agent.name: AD-DC01`.

| Scenario | Windows Event ID | Wazuh rule.id | Level | Why it matters |
|---|---|---|---|---|
| Failed domain logon (wrong password, 3 attempts) | 4625 | 60122 | 5 | Repeated failures can indicate a brute-force attempt or a locked-out/compromised account. |
| New domain user account created (`test.wazuh`) | 4720 | 60109 | 8 | Unexpected account creation can indicate an attacker establishing persistence. |
| Account added to **Domain Admins** | 4728 | 60159 | 12 | Privilege escalation to a highly privileged group; the highest severity of the three, and correctly ranked highest by Wazuh. |

![Logon failure alert](../screenshots/50-wazuh-alert-4625.png)
![Account created alert](../screenshots/51-wazuh-alert-4720.png)
![Domain Admins alert](../screenshots/52-wazuh-alert-4728.png)

## How I generated each event
- **4625**: attempted to sign in with a valid domain account (`[username]`) and a wrong
  password, 3 times, from [the Windows 11 client / the domain controller logon screen].
- **4720**: created a test account with PowerShell:
  ```powershell
  New-ADUser -Name "Test Wazuh" -SamAccountName "test.wazuh" `
    -AccountPassword (ConvertTo-SecureString "[password]" -AsPlainText -Force) -Enabled $true
  ```
- **4728**: added the test account to Domain Admins, confirmed the alert, then removed it
  immediately:
  ```powershell
  Add-ADGroupMember -Identity "Domain Admins" -Members "test.wazuh"
  # ... confirmed alert in Wazuh ...
  Remove-ADGroupMember -Identity "Domain Admins" -Members "test.wazuh" -Confirm:$false
  Remove-ADUser -Identity "test.wazuh" -Confirm:$false
  ```

## Cleanup / lab hygiene
The `test.wazuh` account was created only to trigger these three events and was removed
from Domain Admins and deleted right after the alerts were confirmed, so no test account
with elevated privileges was left in the domain.

## How I would triage these as an analyst
- **4625**: check the source IP/workstation and the targeted account; 3 failures in a
  short window from the same source is suspicious but not yet conclusive; I would check
  for a pattern across multiple accounts (possible brute-force) before escalating.
- **4720**: verify whether the account creation matches an approved change (ticket,
  change request); an unexplained new account is a red flag for persistence.
- **4728**: treat as high priority by default; group membership changes to Domain Admins
  (or other privileged groups) should always be verified against a known, approved request.

## Next steps
- [Add a custom Wazuh rule/decoder if the default ruleset doesn't cover a scenario well.]
- [Forward alerts to the GLPI ticketing system, so a 4728 alert automatically opens a
  high-priority ticket for the IT-Support group.]
- [Add detection for GPO changes or DNS zone modifications.]
