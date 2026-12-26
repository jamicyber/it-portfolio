# Active Directory & Cybersecurity Home Lab

A Windows domain and cybersecurity lab I am building from scratch on my Dell PC (32 GB RAM) in VirtualBox, to practise the identity, device and network administration behind IT support and junior security roles. Started December 19, 2026; documented as I build, with screenshots at each verified stage.

## Target architecture

Internet → router → firewall (pfSense/OPNsense — deciding) → virtual switch → operations + IT subnets.

Core components:
- **VirtualBox** — virtualization manager
- **Windows Server (DC1)** — Active Directory, DNS (DHCP planned)
- **Ubuntu Server** — web apps, databases, Docker containers (Email Server and Elastic Monitoring planned on top)
- **Firewall** — pfSense (Netgate) or OPNsense, secures internal traffic, provides NAT
- **Windows clients** — Sales, Audit, HR department PCs
- **Kali Linux** — attacker machine for security testing
- **Router / switch** — connects LAN to internet, segments subnets

## What I have built so far

### Domain controller — DC1 (December 23, 2026)
- Windows Server installed in VirtualBox (6144 MB RAM, 2 CPUs, 60 GB disk); renamed to **DC1**; static IP **192.168.56.10**, DNS set to itself (192.168.56.10).
- Adapter 1 Host-only (192.168.56.x lab network); Adapter 2 NAT for internet/updates.
- Installed AD DS and DNS roles; promoted to domain controller; created new forest **homelab.local** (NetBIOS: HOMELAB).
- Verified: `Get-ADDomain` shows Forest homelab.local, DomainMode Windows2016Domain, PDC DC1.homelab.local.

### AD structure (December 24, 2026)
- OUs: **Homelab Users** (with department OUs Sales, HR, IT, Audit), **Homelab Computers**.
- Security groups: **Sales Users**, **HR Users**, **Audit Users**, **IT Admins**.
- Users created: **John Smith** (HR, jsmith@homelab.local), **Jane Doe** (Sales, jdoe@homelab.local), **Admin User** (IT, admin@homelab.local) — passwords set to never expire (lab only); each user added to their department group.
- Note: I used simple lab passwords to avoid lockouts while learning — production would use strong passwords with expiry.

### Group Policy (December 24, 2026)
- Created and linked **"Department Wallpaper"** GPO to the Homelab Users OU.
- Settings: Desktop Wallpaper (UNC path `\\DC1\Wallpapers\wallpaper.jpg`, style Fill) and Prevent Changing Desktop Background (Enabled).
- Not yet verified as enforced on a client — the wallpaper file/share needs finishing and enforcement still has to be tested on a joined PC.

### Department client VMs — Sales-PC, Audit-PC and HR-PC joined
- **Sales-PC** (joined December 25, 2026): Windows 11 Pro, 6144 MB RAM, 3 CPUs, 80 GB disk, Adapter 1 Host-only. I installed Windows 11 Pro (offline local account during setup), set DNS to 192.168.56.10, joined **homelab.local** ("Welcome to the homelab.local domain"), and verified sign-in as Jane Doe (**jdoe@homelab.local**).
- **Audit-PC** (joined December 26, 2026): Windows 11 Pro, 6144 MB RAM, 3 CPUs, 80 GB disk, Adapter 1 Host-only. I installed Windows 11 Pro, installed Guest Additions 7.2.22, set DNS to 192.168.56.10, joined **homelab.local** ("Welcome to the homelab.local domain"), and verified sign-in as Jane Doe (**jdoe@homelab.local**).
- **HR-PC** (joined December 26, 2026): Windows 11 Pro, 6144 MB RAM, 3 CPUs, 80 GB disk, Adapter 1 Host-only. I installed Windows 11 Pro, installed Guest Additions 7.2.22, set DNS to 192.168.56.10, joined **homelab.local** ("Welcome to the homelab.local domain"), and verified sign-in as John Smith (**jsmith@homelab.local**).
- All three Windows clients are now domain-joined: Sales-PC (December 25, 2026), Audit-PC (December 26, 2026) and HR-PC (December 26, 2026).
- I run one client at a time with DC1 to keep host RAM manageable.

## Screenshots

[Domain controller verified](screenshots/ad-dc-verified.png) · [AD structure — OUs, groups, users](screenshots/ad-structure.png) · [Group Policy — Department Wallpaper GPO](screenshots/gpo-wallpaper.png) · [Sales-PC domain join](screenshots/sales-pc-domain-join.png) · [Sales-PC domain sign-in](screenshots/sales-pc-sign-in.png)

Full build log with dates: [Home Lab Build Notes](home-lab-build-notes.md)

## Build order / next steps
1. Kali attacker VM (extract .7z, VirtualBox → Machine → Add, Host-only)
2. Ubuntu Server (web, database, Docker, email, monitoring)
3. Firewall (pfSense/OPNsense)
4. Physical devices (router, managed switch) integrated with the lab
5. AD practice: password policies, GPO testing, user/group management
6. Monitoring goal: Wazuh (SIEM/XDR) for log collection, alerting and security monitoring across the lab

## Skills demonstrated so far
- VirtualBox VM provisioning and host-only networking
- Windows Server installation, static IP and DNS configuration
- AD DS forest creation (homelab.local) and domain controller promotion
- OU, security group and user administration
- Group Policy creation and linking (enforcement testing pending)
- Windows 11 Pro installation and domain join for three department PCs
- Troubleshooting: working through the offline-account setup, DNS pointing to the DC, and verifying domain sign-in
