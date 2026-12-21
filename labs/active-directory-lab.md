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
- **Physical devices** — Dell (main host), HP laptop (on charger), MacBook, printer, connected together on the network

## Built and verified so far (December 19–20, 2026)

### Domain controller — DC1
- VM: 8192 MB RAM, 4 CPUs, 61.97 GB disk (upgraded from 4096 MB / 2 CPUs after repeated hanging — shutdown, change settings, restart)
- OS: Windows Server 2022 Standard Evaluation (Desktop Experience)
- Promoted to first domain controller of new forest **homelab.local** (NetBIOS HOMELAB), DNS + Global Catalog, forest/domain functional levels Windows Server 2016
- Network: Adapter 1 NAT + Adapter 2 Host-only; Ethernet 2 static IP 192.168.56.10/24, DNS 127.0.0.1 (client DNS for domain join: 192.168.56.10)

### Active Directory structure
- OUs: **Staff**, **IT**, **Disabled**
- Test users: John Smith (jsmith, Staff), Marry Johnson (mjohnson, Staff), Jamiu Salau (jsalau, IT)
- Security groups: **HelpDesk** (IT OU, member jsalau), **AllStaff** (Staff OU, members jsmith + mjohnson)
- Practice done: password reset for John Smith, "must change password at next logon" ticked, account unlocked

### Group Policy
- **Lab-Policy** GPO created, Enabled, linked at the homelab.local domain level
- No policy setting configured yet — next step is one real, visible setting, then test on a joined client

### Downloads completed (December 20, 2026)
- Windows 11 multi-edition ISO (Windows11_Client_x64_en-us_26300_9457.iso) — install **Pro** (Home cannot join a domain)
- Kali Linux VirtualBox image (kali-linux-2026.3-virtualbox-amd64.7z)
- Ubuntu Server ISO (ubuntu-26.10-live-server-amd64.iso)
- pfSense/Netgate installer image (netgate-installer-26.10-BETA-amd64.img.gz)

### First client VM created
- **Sales-PC**: Windows 11 Pro, 4096 MB RAM, 2 CPUs, EFI, 80 GB VDI, Adapter 1 Host-only
- Not installed yet — next session: install Windows 11 Pro, set DNS 192.168.56.10, join homelab.local, sign in as jsmith, test Lab-Policy

## Build order from here
1. Install Sales-PC, join domain, test users + Lab-Policy
2. Audit-PC and HR-PC clients (rename, rejoin domain each)
3. Kali attacker VM (extract .7z, VirtualBox → Machine → Add, Host-only)
4. Ubuntu Server VM; later Docker for Email (mailcow) and Elastic Monitoring
5. Firewall VM (pfSense or OPNsense): WAN = NAT, LAN = Host-only; operations + IT subnets
6. Physical network: Dell + HP laptop + MacBook + printer, ping/share tests
7. Verify DC1 with ipconfig/nslookup; configure Lab-Policy setting; account unlock + Log On To practice

RAM rule: host has 32 GB — run DC1 (8 GB) plus 2–3 client VMs at a time, not everything at once.

## Skills demonstrated
- Windows Server installation and domain controller promotion
- Active Directory design basics: OUs, users, security groups
- Group Policy creation and domain-level linking
- Static IP / DNS configuration for domain join
- VirtualBox VM sizing and troubleshooting (RAM/CPU upgrades, Host-only networking)
- Honest lab documentation: verified stages only, passwords never recorded

Full step-by-step build notes: [home-lab-build-notes.md](home-lab-build-notes.md)

*Home-lab practice environment, built and documented by me — not a production network. Stages marked "planned" or "next" are not built yet.*
