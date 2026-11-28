# AD Lab: Active Directory Service Desk Environment

A Windows Server 2022 Active Directory lab with organizational units, users, security groups and a Group Policy, tested from a domain-joined Windows 11 client.

## Environment

![Environment diagram](screenshots/00-diagram.png)

| Component | Details |
|---|---|
| Domain controller | Windows Server 2022 (AD DS + DNS), static IP `10.0.2.50` |
| Client | Windows 11 Enterprise Evaluation, joined to the domain, IP `[10.0.2.60]` |
| Domain | `local.lab` |
| Hypervisor | VirtualBox 7.2 |
| Network | VirtualBox NAT Network, `10.0.2.0/24` |

![VirtualBox VMs](screenshots/01-virtualbox-vms.png)

## Structure

![AD structure](screenshots/02-ad-structure.png)

| OU | User | Security group |
|---|---|---|
| HR | Mariana Stefan | HR-Staff |
| IT | Marius Zoli | IT-Support |
| Sales | Daniel Popa | Sales-Team |

All accounts are standard domain users. No passwords are stored in this repository.

## Group Policy

The `IT-Restrictions` GPO is linked to the **IT** OU and enables *Prohibit access to Control Panel and PC settings* (User Configuration > Administrative Templates > Control Panel).

![GPO settings](screenshots/03-gpo-settings.png)
![GPO link](screenshots/04-gpo-link.png)

## Ticketing (GLPI + Active Directory)

A GLPI service desk (Ubuntu Server, Apache, PHP-FPM, MariaDB) is integrated with the
`local.lab` domain through LDAP. Users and groups are imported from Active Directory,
IT staff work as technicians and other users open tickets through the self-service
portal. I resolved several tickets based on real problems from this lab and wrote
knowledge base articles for the recurring ones.

![Ticket list](screenshots/35-tickets-list.png)

Full details (architecture, LDAP integration, ticket workflow, security notes and
troubleshooting): [docs/ticketing.md](docs/ticketing.md)

### Verification

I logged in on the domain-joined client with users from different OUs:

- **Marius Zoli (IT):** Control Panel is blocked.
- **Mariana Stefan (HR) / Daniel Popa (Sales):** Control Panel opens normally.

![Blocked for IT user](screenshots/06-control-panel-blocked.png)
![Allowed for non-IT user](screenshots/07-control-panel-open.png)

`gpresult /r` confirms the policy is applied to the IT user:

![gpresult output](screenshots/08-gpresult.png)

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| Client would not have reached the server | The server VM was on plain NAT, where VMs are isolated from each other | Moved it to a VirtualBox NAT Network shared with the client |
| Domain controller address could change | It received its IP from DHCP | Set a static IP and pointed its DNS to itself |
| Network settings looked correct but were not | Subnet mask was `255.0.0.0` instead of `255.255.255.0` | Corrected the mask and re-checked with `ipconfig /all` |
| DNS returned old addresses | Stale records remained after the IP change | Deleted the old A/AAAA records, ran `ipconfig /registerdns`, restarted Netlogon, verified with `nslookup local.lab` |
| GPO did not apply to existing users | The accounts were in the domain root, not in the OU the GPO is linked to | Moved the users into the HR, IT and Sales OUs |

## Limitations and next steps

- Only one GPO is configured, and it only blocks Control Panel.
- No ticketing system yet.
- Not yet connected to a SIEM.

Next steps: add a second GPO, set up a ticketing system (osTicket or GLPI) with knowledge-base articles, and send Windows logs to Wazuh.

Related project: [Home SIEM lab with Wazuh](https://github.com/RaulChiciudean/Home-lab-Wazuh-SIEM-brute-force-FIM-detection)
