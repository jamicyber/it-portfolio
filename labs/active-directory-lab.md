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

## Built and verified so far (December 19–27, 2026)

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

- I installed pfSense 26.10 (RC) in VirtualBox (FreeBSD 64-bit, 2048 MB RAM, 2 CPUs, EFI off, 16 GB VDI) with the Netgate Installer v26.10-RC, using GPT/ZFS Stripe on ada0. WAN is em0 on NAT with DHCP 10.0.2.15/24. LAN is em1 on Host-only, static 192.168.56.2/24, with no LAN gateway, no IPv6 and the DHCP server disabled; I kept the HTTPS webConfigurator. I changed the admin password myself and assigned WAN em0 / LAN em1. I pinged DC1 at 192.168.56.10 from pfSense: 3 transmitted, 3 received, 0.0% packet loss, ttl=128. I then signed in to the web GUI at https://192.168.56.2/ (proceeding past the self-signed certificate warning for my own lab), completed the setup wizard with America/Toronto time, and verified the dashboard for pfSense 26.10-RC with WAN 10.0.2.15 and LAN 192.168.56.2/24 up. On WAN I kept no pass rule except Block bogon networks. On LAN I kept the defaults and added a logged Pass IPv4 ICMP rule from LAN subnets to LAN address, then applied changes successfully. From my Dell host, `ping 192.168.56.2` returned Sent 4, Received 4, Lost 0 (0% loss), TTL=64. I do not claim NAT routing for clients, DHCP service, or Wazuh monitoring of pfSense as done.

## Physical devices stage - December 27, 2026

- My Dell host is 10.0.0.68 on Wi-Fi (lab Host-only 192.168.56.1, gateway 10.0.0.1). My HP laptop is 10.0.0.107; I cleared its BIOS Administrator and Power-On passwords myself and verified it boots with no BIOS password prompt. After enabling File and Printer Sharing rules on the Dell (`Updated 32 rule(s). Ok.`), HP `ping 10.0.0.68` returned 4/4, 0% loss, TTL=128, average 3ms.
- My MacBook Pro is 10.0.0.84 (`ipconfig getifaddr en0`); `ping -c 4 10.0.0.68` returned 4/4, 0.0% loss, ttl=128, average 31.353ms.
- My HP printer first showed wireless Status OFF with an old SSID. I reconnected it with Wireless Setup Wizard to Naomi, the Wi-Fi network my PCs use, entering the passphrase myself. It showed Connection established on Naomi, Channel 1 (2.4 GHz), Status Ready, Wireless ON, IPv4 10.0.0.20. Dell `ping 10.0.0.20` returned 4/4, 0% loss, TTL=255, average 24ms.
- Physical devices stage complete. Next: Wazuh monitoring across my PCs (started below).

## Wazuh lab-network stage - December 27, 2026

- I first reached my Wazuh 4.14.11 dashboard on its Bridged adapter at 10.0.0.235; Agents Summary showed 0 active / 1 disconnected. pfSense was powered off and DC1 stayed running.
- I shut Wazuh down and moved Adapter 1 to my lab network: after briefly setting Internal Network by mistake, I corrected it to Host-only Adapter (VirtualBox Host-Only Ethernet Adapter, Virtual Cable Connected). After restart and console login, `ip -br a` showed eth0 UP 192.168.56.107/24.
- I opened https://192.168.56.107 (http was refused), signed in to the dashboard, and verified API Connections: default, Cluster Disabled, Manager wazuh-server, Host https://127.0.0.1, Port 55000, Status Online, Version v4.14.11.
- Next: ping 192.168.56.107 from DC1, then enroll the DC1 agent first. I do not claim DC1 agent enrollment or Wazuh monitoring of my lab PCs as done yet.

## Build order from here
1. Kali connected to the lab network December 26, 2026 (evening): 4096 MB RAM, Adapter 2 Host-only with Adapter 1 NAT kept, ping to DC1 verified (see above); next I will shut Kali down
2. Ubuntu Server VM installed December 26, 2026 (see above); later Docker for Email (mailcow) and Elastic Monitoring
3. pfSense firewall VM installed December 27, 2026 (see above): WAN em0 = NAT, LAN em1 = Host-only; web GUI login and firewall rules done December 27, 2026; NAT routing for clients is not done yet. Next: Wazuh monitoring.
4. Physical network: Dell + HP laptop + MacBook + printer, ping/share tests done December 27, 2026 (see above). Next: Wazuh monitoring across my PCs.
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


## December 28, 2026 (night) — DC1 and my main PC active in Wazuh

- I enrolled DC1 (Windows Server 2022, homelab.local, 192.168.56.10) in Wazuh v4.14.11.
- My first attempt failed with "Invalid group: Default" because ossec.conf had the group with a capital D. I fixed it to "default", restarted WazuhSvc, and DC1 went pending, then active (ID 002).
- I reconnected abiola-pc (my main Dell, ID 001) by correcting its agent manager address from 10.0.0.234 to 192.168.56.107.
- My dashboard now shows Agents (2), Active (2), Disconnected (0).
- On DC1 I can now see about 360 events, vulnerability findings (122 Critical, 2,751 High, 1,015 Medium, 10 Low), a CIS Windows Server 2022 configuration assessment (99 passed, 260 failed, 27%), and MITRE ATT&CK activity (Defense Evasion 5, Initial Access 4, Persistence 4, Privilege Escalation 4).
- Next: I will analyse the DC1 logs, then enrol Sales-PC, Audit-PC, HR-PC, Ubuntu and Kali one by one. Those systems are not yet monitored.


## December 29, 2026 (night) — My MacBook Pro active in Wazuh

- Tonight I gave my Wazuh VM a second network adapter — Bridged on Wi-Fi (10.0.0.78) alongside the lab Host-only network (192.168.56.107) — so my physical MacBook can reach the same manager as my lab VMs. Ping from the MacBook: 4/4, 0% loss.
- I installed the Intel Wazuh agent 4.14.11 on macOS 12.7.6. It first failed because `ossec.conf` still had the placeholder `MANAGER_IP`. I fixed the manager address, restarted the agent, and all services came up running.
- My dashboard now shows Agents (4), Active (2) — my main Dell and my MacBook Pro (ID 004). DC1 and Sales-PC show disconnected only because those VMs are off; they are enrolled and reconnect when powered on.
- I now have Windows and macOS endpoints reporting to one SIEM. Next: Audit-PC, HR-PC, Ubuntu and Kali, one by one.
## December 30, 2026 (12:01 a.m. EST) — All 4 Wazuh agents active
After a period where all my agents showed disconnected, I restarted my Wazuh VM and changed my MacBook agent's manager address back to 10.0.0.78. The dashboard recovered step by step — Active (2), then Active (3), then Active (4).
Final dashboard verified December 30, 2026 at 12:01 a.m. EST: Agents (4), Active (4), Disconnected (0) — abiola-pc (ID 001), DC1 (ID 002), Sales-PC (ID 003) and my MacBook (ID 004), all in group default on Wazuh v4.14.11 (screenshot-verified).
Next I will enrol Audit-PC, then HR-PC, Ubuntu and Kali one by one. I do not claim Wazuh monitoring of those machines yet.

## Wazuh Audit-PC stage — December 30–31, 2026

- On December 30–31, 2026, I enrolled **Audit-PC** as Wazuh agent **ID 005**. I now have 5 agents enrolled, all on v4.14.11 in the default group: abiola-pc, DC1, Sales-PC, MacBook and Audit-PC.
- I shut Audit-PC down and enabled Adapter 2 NAT.
- My first attempt to start the Wazuh service failed with System error 1067. I verified the manager, agent and group in the configuration, and the service then started successfully.
- On the dashboard at 12:01 a.m. EST on December 31, 2026, I verified Active (4) and Disconnected (1), with Audit-PC Active. Sales-PC was the disconnected agent because it was powered off.
- My next Wazuh enrolments are HR-PC, Ubuntu and Kali; I have not enrolled them yet.


On December 31, 2026, I removed Marry Johnson's temporary Domain Admins membership that I had added for the Audit-PC Wazuh install. I screenshot-verified her Member Of showed only AllStaff and Domain Users, so the temporary admin access is closed. My Wazuh dashboard that afternoon showed Active (3) — abiola-pc, DC1 and Audit-PC — and Disconnected (2) — Sales-PC and my MacBook — because those machines were off.


On January 1, 2027, all 5 of my Wazuh agents were Active together for the first time — abiola-pc, DC1, Sales-PC, my MacBook and Audit-PC, Active (5), Disconnected (0), screenshot-verified. Next: HR-PC, Ubuntu and Kali one by one.
