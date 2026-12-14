# Active Directory Lab

A Windows domain built from scratch in my home lab to practise the identity and device administration work behind IT support and junior systems roles.

## Goal

Build a small but realistic Active Directory environment — domain controller, joined client, organizational units, users and groups, and Group Policy — then extend the practice into cloud identity with Microsoft Entra ID, Intune, and Microsoft 365 administration.

## Setup

- **Virtualization:** Proxmox host for the main lab systems; a separate documented build on VirtualBox (internal network `LabNet`, 10.0.2.0/24)
- **Domain controller:** DC1, Windows Server, domain `homelab.local`
- **Client:** WIN11-01, Windows 11, joined to the domain
- **Structure:** HR organizational unit with its own users and a dedicated Group Policy object

## What I configured

- Installed Windows Server and promoted DC1 to a domain controller for `homelab.local`
- Configured DNS and DHCP so lab systems resolve and address correctly
- Created organizational units, user accounts, and security groups, keeping the structure department-based (for example, an HR OU)
- Joined the Windows 11 client (WIN11-01) to the domain and verified domain logon
- Built and linked a Group Policy object — **HR Desktop Policy** — to apply desktop settings to HR users, then verified the policy applied on the client
- Practised account administration tasks support teams do daily: creating users, resetting passwords, managing group membership, and checking policy results when settings do not apply as expected
- Extended the same identity practice to the cloud: Microsoft Entra ID user and group administration, Intune device policy and compliance settings, and Microsoft 365 administration tasks

## Skills demonstrated

- Windows Server installation and domain controller promotion
- Active Directory design basics: OUs, users, groups
- Group Policy creation, linking, and verification
- DNS/DHCP configuration in a lab network
- Domain join and client troubleshooting
- Cloud identity administration: Entra ID, Intune, Microsoft 365

*Home-lab practice environment, built and maintained by me — not a production network.*
