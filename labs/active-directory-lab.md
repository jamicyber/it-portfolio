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
- **Kali Linux** — attacker VM I added and booted on December 26, 2026 for authorized security testing in my own lab (cybersecurity defence practice); connected to DC1 on my Host-only lab network on December 26, 2026 (evening), with ping verified
- **Router / switch** — connects LAN to internet, segments subnets
- **Physical devices** — Dell (main host), HP laptop (on charger), MacBook, printer, connected together on the network

## Built and verified so far (December 19–26, 2026)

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
- December 25, 2026: I configured a Desktop Wallpaper setting in Lab-Policy. Enforcement is **not verified yet** — the wallpaper I used was already the default, so it did not prove the policy applied. My next GPO test will use a visibly different setting and a before/after check on a joined client.

### Downloads completed (December 20, 2026)
- Windows 11 multi-edition ISO (Windows11_Client_x64_en-us_26300_9457.iso) — install **Pro** (Home cannot join a domain)
- Kali Linux VirtualBox image (kali-linux-2026.3-virtualbox-amd64.7z)
- Ubuntu Server ISO (ubuntu-26.10-live-server-amd64.iso)
- pfSense/Netgate installer image (netgate-installer-26.10-BETA-amd64.img.gz)

### Department client VMs — Sales-PC, Audit-PC and HR-PC joined
- **Sales-PC** (joined December 25, 2026): Windows 11 Pro, 3 CPUs (2 CPUs gave a black screen — raising to 3 fixed it), about 6 GB RAM, 80 GB disk, Adapter 1 Host-only, video memory 128 MB. I installed Windows 11 Pro, installed VirtualBox Guest Additions, set DNS to 192.168.56.10, joined **homelab.local**, and verified sign-in as **HOMELAB\jsmith** (John Smith).
- **Audit-PC** (joined December 26, 2026): Windows 11 Pro, 6144 MB RAM, 3 CPUs, 80 GB disk, Adapter 1 Host-only, unattended installation off so I could choose Pro. I completed setup with a local account, installed Guest Additions, set DNS to 192.168.56.10, joined **homelab.local**, and verified the Marry Johnson (**mjohnson@homelab.local**) desktop. When her first domain sign-in failed, I reset her password in Active Directory Users and Computers (Staff OU) with must-change-at-next-logon, and she signed in and set a new password.
- **HR-PC** (joined December 26, 2026): Windows 11 Pro, 6144 MB RAM, 3 CPUs, 80 GB disk, Adapter 1 Host-only. I installed Windows 11 Pro, installed Guest Additions 7.2.22, set DNS to 192.168.56.10, joined **homelab.local** ("Welcome to the homelab.local domain"), and verified sign-in as John Smith (**jsmith@homelab.local**).
- All three Windows clients are now domain-joined: Sales-PC (December 25, 2026), Audit-PC (December 26, 2026) and HR-PC (December 26, 2026).
- I run DC1 plus one client VM at a time and power a finished client off before building the next one, so the host stays stable.

## Kali stage — December 26, 2026

I extracted the Kali Linux 2026.3 VirtualBox image from its .7z archive and added it as a Debian 64-bit VM with 2048 MB RAM, 2 CPUs, 128 MB video memory and an 80.09 GB disk. For the first boot I kept Adapter 1 on NAT. I verified the Kali desktop from a screenshot and adjusted the display to fit full screen. I then ran `sudo apt update`, which completed and reported that 1487 packages can be upgraded. I confirmed the full upgrade, which finished on December 26, 2026, and the prompt returned (1401 upgrading, 77 installing, 2823 MB to download).

December 26, 2026 (evening): I raised Kali RAM from 2048 MB to 4096 MB and added Adapter 2 as Host-only while keeping Adapter 1 NAT. I started Kali and ran ping -c 4 192.168.56.10: 4 packets transmitted, 4 received, 0% packet loss — Kali can reach DC1 on my Host-only lab network. I then built Ubuntu Server (see below). Next comes the firewall VM, the physical setup, and Wazuh monitoring. This is authorized practice in my own lab for cybersecurity defence.

## Ubuntu Server stage - December 26, 2026

- I installed Ubuntu Server 26.10 in VirtualBox (4096 MB RAM, 2 CPUs, EFI, 40.37 GB VDI, Adapter 1 NAT + Adapter 2 Host-only) and completed the installation. My exact username is `ab_cyber`. I recovered access with a GRUB root-shell password reset, then verified normal login. `enp0s3` is 10.0.2.15 (NAT) and `enp0s8` is 192.168.56.106 (Host-only). I ran `ping -c 4 192.168.56.10` to DC1: 4 transmitted, 4 received, 0% loss, ttl=128. Next is the firewall VM; physical devices and Wazuh monitoring of Ubuntu remain goals only.

## pfSense firewall stage - December 27, 2026

- I installed pfSense 26.10 (RC) in VirtualBox (FreeBSD 64-bit, 2048 MB RAM, 2 CPUs, EFI off, 16 GB VDI) with the Netgate Installer v26.10-RC, using GPT/ZFS Stripe on ada0. WAN is em0 on NAT with DHCP 10.0.2.15/24. LAN is em1 on Host-only, static 192.168.56.2/24, with no LAN gateway, no IPv6 and the DHCP server disabled; I kept the HTTPS webConfigurator. I changed the admin password myself and assigned WAN em0 / LAN em1. I pinged DC1 at 192.168.56.10 from pfSense: 3 transmitted, 3 received, 0.0% packet loss, ttl=128. Web GUI login, firewall rules, NAT routing for clients and Wazuh monitoring of pfSense are not done yet. Next: physical devices, then Wazuh monitoring.

## Build order from here
1. Kali connected to the lab network December 26, 2026 (evening): 4096 MB RAM, Adapter 2 Host-only with Adapter 1 NAT kept, ping to DC1 verified (see above); next I will shut Kali down
2. Ubuntu Server VM installed December 26, 2026 (see above); later Docker for Email (mailcow) and Elastic Monitoring
3. pfSense firewall VM installed December 27, 2026 (see above): WAN em0 = NAT, LAN em1 = Host-only; web GUI login, firewall rules and NAT routing for clients are not done yet.
4. Physical network: Dell + HP laptop + MacBook + printer, ping/share tests
5. AD practice: one visibly different Lab-Policy setting tested properly, account unlock with a locked account, Log On To restrictions, DHCP on DC1 (not installed yet)
6. Connect the systems together and monitor them like a real organisation: Wazuh agents/logging on the clients, security analysis and attack hunting across the lab

RAM rule: my host has 32 GB — I run DC1 plus one client VM at a time and shut a finished client down before the next build.

## Skills demonstrated
- Windows Server installation and domain controller promotion
- Active Directory design basics: OUs, users, security groups
- Group Policy creation and domain-level linking
- Static IP / DNS configuration for domain join
- VirtualBox VM sizing and troubleshooting (RAM/CPU upgrades, Host-only networking, Guest Additions)
- Windows 11 Pro client builds, DNS configuration and domain join for three department PCs
- Domain sign-in troubleshooting: password reset in ADUC with must-change-at-next-logon
- Honest lab documentation: verified stages only, passwords never recorded

Full step-by-step build notes: [home-lab-build-notes.md](home-lab-build-notes.md)

*Home-lab practice environment, built and documented by me — not a production network. Stages marked "planned" or "next" are not built yet.*
