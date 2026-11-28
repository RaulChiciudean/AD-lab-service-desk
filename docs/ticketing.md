# Ticketing: GLPI Service Desk integrated with Active Directory

## Goal
Add a service desk to the AD lab: users open tickets, a technician resolves them,
and sign-in uses Active Directory accounts (LDAP).

## Architecture
| Component | Details |
|---|---|
| Domain controller | Windows Server [2025 - verify with winver], `local.lab`, 10.0.2.50 |
| Service desk | GLPI 12.0.1 on Ubuntu Server 26.04, 10.0.2.70 |
| Stack | Apache + PHP-FPM + MariaDB |
| Network | VirtualBox NAT Network 10.0.2.0/24, static IPs, `glpi.local.lab` A record |
| Access | Port forwarding from host (127.0.0.1) |

## What I built
1. Installed GLPI (Apache, PHP-FPM, MariaDB), with config/files/logs moved outside the web root.
2. Created a read-only AD service account (`svc-glpi`, member of Domain Users only).
3. Connected GLPI to AD over LDAP (Base DN `DC=local,DC=lab`, login field `samaccountname`).
4. Imported users and the HR-Staff, IT-Support and Sales-Team groups.
5. Defined roles: IT staff = Technician, other users = Self-Service.
6. Created ticket categories and resolved 5 tickets from real lab problems.
7. Wrote 2 knowledge base articles.

![LDAP test](../screenshots/20-glpi-ldap-test.png)
![Imported users](../screenshots/21-glpi-users-imported.png)
![Groups](../screenshots/22-glpi-groups.png)

## Ticket workflow
User creates a ticket (Self-Service) -> technician is assigned -> diagnosis follow-up ->
solution -> user approves -> closed.

![Created](../screenshots/30-ticket-created.png)
![Assigned](../screenshots/31-ticket-assigned.png)
![Follow-up](../screenshots/32-ticket-followup.png)
![Solution](../screenshots/33-ticket-solution.png)
![Closed](../screenshots/34-ticket-closed.png)

## Resolved tickets
| Ticket | Category | Cause | Fix |
|---|---|---|---|
| Domain-joined PC cannot resolve internal names | Network & DNS | stale DNS records | removed records, re-registered, flushed cache |
| Control Panel is blocked for IT staff| Group Policy | intended policy | verified with gpresult |
| Group Policy not applied to a new user | Account & Access | user in wrong container | moved to OU, gpupdate |
| Cannot sign in with domain account: password expired| Account & Access | password expired (sub-code 532) | reset password |

![Ticket list](../screenshots/35-tickets-list.png)

## Knowledge base
![KB article](../screenshots/36-kb-article.png)

## Security notes
- **Lab-only change:** Windows Server 2025 rejects unsigned LDAP simple binds by default.
  I set "LDAP server signing requirements" to None and the enforcement policy to Disabled
  so GLPI could bind. In production I would use LDAPS/StartTLS with a valid certificate.
  ![GPO](../screenshots/23-gpo-ldap-signing.png)
- Service account with least privilege (no admin rights).
- Default GLPI accounts disabled or passwords changed. No credentials are stored in this repo.
- "Password never expires" used only on lab test accounts.

## Troubleshooting log
| Problem | Cause | Fix |
|---|---|---|
| `Unable to locate package php8.3-fpm` | newer Ubuntu with a different PHP version | installed `php-fpm` and the matching `php8.x-*` extensions |
| Apache: `Invalid command 'RewriteEngine'` | `rewrite` module not enabled | `a2enmod rewrite proxy_fcgi` |
| LDAP test: "Strong(er) authentication required (8)" | Server 2025 enforces LDAP signing | relaxed the policy (lab only) |
| LDAP sign-in fails with sub-code 532 | password expired | reset password |
| Technician can't see tickets | user only had Self-Service profile | added Technician profile |

## Lessons learned
- How to configure Ubuntu, AD and GLPI
- How to manage tickets and roles on GLPI
- How to solve tehnical problems when creating users, passwords and specific roles

## Next steps
- Forward AD security events to Wazuh and write detections (Event IDs 4625, 4720, 4728).
- Move LDAP to LDAPS.
