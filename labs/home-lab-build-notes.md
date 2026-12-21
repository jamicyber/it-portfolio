# Active Directory Home Lab — Build Notes

Started December 19, 2026; domain promoted December 20, 2026 (Toronto time).

## Domain controller
- Host: Dell PC (32 GB RAM), VirtualBox — corrected December 20, 2026, Abiola: "I don't have HP. I have Dell." Physical devices he wants connected together in the lab (December 20, 2026): Dell (main), HP laptop (poor battery — keep on charger), MacBook, and a printer, all working together on the network like the Wazuh detection setup.
- VM: DC1 — 8192 MB RAM (upgraded from 4096 MB on December 20, 2026 after repeated hanging; shut down, changed Base Memory in VirtualBox Settings, then started again with GUI), 4 CPUs (upgraded from 2 on December 20, 2026 evening after repeated hanging/session locked; powered off, Settings → System → Processor set to 4, OK, screenshot-verified, then Start), 61.97 GB disk, Adapter 1 NAT + Adapter 2 Host-only
- OS: Windows Server 2022 Standard Evaluation (Desktop Experience)
- Computer name: DC1
- Forest/domain: homelab.local (NetBIOS: HOMELAB)
- Roles: Active Directory Domain Services, DNS server, Global Catalog
- Forest/domain functional levels: Windows Server 2016
- Promotion prerequisites passed; signed in as HOMELAB\Administrator after restart
- DC1 was on NAT/DHCP 10.0.2.15 at promotion.
- December 20, 2026 evening: DC1 shut down properly (Start → Power → Shut down, not restart), VirtualBox Settings → Network → Adapter 2 enabled and set to Host-only Adapter (Adapter 1 NAT left as-is), saved with OK, screenshot-verified. DC1 restarted and signed in. Ethernet 2 IPv4 set by Abiola to static 192.168.56.10, subnet 255.255.255.0, default gateway blank, preferred DNS 127.0.0.1, alternate DNS blank, saved with OK/OK; Network Connections screenshot showed Ethernet and Ethernet 2, both homelab.local. DC1 froze once during IP entry (mouse moved, clicks/typing did not work) and was recovered with Machine → Reset; ipconfig/nslookup verification not yet shown. Client DNS for join: 192.168.56.10.

## Organizational Units
- Staff
- IT
- Disabled

## Test users
- John Smith (jsmith) — Staff OU, must change password at next logon
- Marry Johnson (mjohnson) — Staff OU
- Jamiu Salau (jsalau) — IT OU

## Security groups
- HelpDesk (Global, Security) — IT OU, created December 20, 2026; member: Jamiu Salau (jsalau@homelab.local), added December 20, 2026
- AllStaff (Global, Security) — Staff OU, created December 20, 2026; members John Smith and Marry Johnson (both homelab.local/Staff), screenshot-verified December 20, 2026, then Apply/OK

## Practice done
- Password reset for John Smith (jsmith) — December 20, 2026; "User must change password at next logon" ticked, account shown Unlocked, confirmation that the password was changed

## Group Policy
- December 20, 2026 evening: Group Policy Management opened, Forest: homelab.local expanded to show Disabled, IT, Staff, Group Policy Objects. Group Policy Objects list showed Default Domain Controllers Policy and Default Domain Policy (both Enabled). Right-click → New, Name: Lab-Policy, Source Starter GPO: (none), OK. Lab-Policy appeared in Group Policy Objects in homelab.local, Enabled, WMI Filter None, modified 12/20/2026, screenshot-verified. Right-click Lab-Policy → Edit opened Group Policy Management Editor: Lab-Policy [DC1.HOMELAB.LOCAL] Policy, Computer Configuration and User Configuration (Policies, Preferences), screenshot-verified. Then navigated in the editor: User Configuration → Policies → Windows Settings → Scripts (Logon/Logoff), opened Logon Properties (Logon Scripts for Lab-Policy, Scripts/PowerShell Scripts tabs, empty Name/Parameters list, Add/Edit/Remove/Show Files), screenshot-verified December 20, 2026 evening. No script added (Add a Script / Browse opened the empty SYSVOL Logon folder, cancelled), no policy setting configured. Editor closed, back in Group Policy Management. Link an Existing GPO opened Select GPO (Look in: homelab.local; Default Domain Controllers Policy, Default Domain Policy, Lab-Policy), Lab-Policy selected/highlighted, screenshot-verified December 20, 2026 evening. Abiola then pressed OK and reported Lab-Policy linked/confirmed at the homelab.local domain level; screenshot-verify it under homelab.local next. Reopened Lab-Policy editor and Logon Properties again — still empty, Browse showed empty SYSVOL Logon folder, no script exists to add. Do not loop back to Add Script; supply script content/steps first if a logon script is wanted.

## Cybersecurity home-lab plan (Abiola leading, December 20, 2026 evening)
Abiola took the lead after the empty logon-script loop and set the target architecture: internet → router → pfSense/Netgate firewall → network switch → operations subnet + IT subnet, with Windows Server (DC1, done), Ubuntu Server, Kali Linux, and Windows client PCs for HR, Audit and CIS/IT, all connected so they communicate. Core components he named: network switch, pfSense firewall, router, Windows Server, Ubuntu Server, Kali, Windows PCs. Next step he chose: download the Windows ISO image for the client PCs. Lab-Policy is linked at domain level (his report, screenshot under homelab.local still to verify); no GPO setting/script configured yet.

Core Components list (screenshot Abiola sent December 20, 2026, 22:40 EST): 1) Virtualization manager: VirtualBox; 2) Windows Server (Domain Controller): Active Directory, DNS, DHCP (DHCP not yet installed on DC1); 3) Ubuntu Server: web apps, databases, or containers (e.g. Docker); 4) Firewall (pfSense Netgate): secures internal traffic, provides NAT; 5) Windows PCs for Sales, Audit, HR; 6) Kali Linux; 7) Router: connects LAN to internet; 8) Client Devices: Windows and Ubuntu desktops/laptops. Note: client departments on his list are Sales/Audit/HR (earlier voice said CIS/IT — follow his list, confirm if CIS is separate). Abiola clarified December 20, 2026: "Windows 8" on the list means any Windows client version available — Windows 7, 8, 10 or 11 all work for Sales/Audit/HR; use Windows 11 Pro ISO (Pro needed for domain join).

## Step-by-step build order
1. Download Windows 11 ISO (Microsoft official page, multi-edition x64, English, 64-bit Download) for Sales/Audit/HR client VMs; install Windows Pro (Home cannot join a domain)
2. Download Kali Linux ISO — the "pirate" attacker machine (confirmed by Abiola)
3. Download Ubuntu Server ISO
4. Download pfSense (Netgate) ISO for the firewall VM
5. Build client VMs (Sales, Audit, HR), join to homelab.local, test users + Lab-Policy; connect physical Dell, HP laptop (on charger), MacBook and printer on the network
6. Build Kali attacker VM, Ubuntu Server VM, pfSense firewall; connect operations + IT subnets through switch/router/firewall

Downloads in progress (screenshot December 20, 2026, 23:03 EST): ubuntu-26.10-live-server-amd64.iso (168 MB of 2.7 GB, 13 mins left — note 26.10 is interim, not LTS); netgate-installer-26.10-BETA-amd64-20261214-2139.img.gz (55.2 MB of 637 MB, 5 hours left at 33.6 KB/s — beta Netgate installer image, not a plain ISO); kali-linux-2026.3-virtualbox-amd64.7z (1.3 GB of 3.6 GB, 1 hour left). Windows11InstallationAssistant.exe was downloaded by mistake and Removed (do not open — it upgrades the Dell). Update 23:05 EST: Windows11_Client_x64_en-us_26300_9457.iso downloading (247 MB of 8.4 GB, 15 mins left); ubuntu-26.10-live-server-amd64.iso done (Open file); netgate installer 135 MB of 637 MB, 5 mins left; Kali 2.4 GB of 3.6 GB, 1 min left. SERVER_EVAL_x64FRE_en-us.iso already downloaded.

Lab Topology slide (screenshot December 20, 2026, 23:04 EST): Internet cloud → OPNsense Next-Gen Firewall → Virtual L2 Switch. Virtual Servers on the switch: Email Server, AD/DC/DNS, Ubuntu Server, Elastic Monitoring. Virtual Clients: Windows 10 Client, Kali attack machine. Note: slide firewall is OPNsense; Abiola's download in progress is pfSense/Netgate installer — confirm which firewall he wants before building.

## How to start working on it (build plan, December 20, 2026)
Downloads: Ubuntu Server ISO done, Kali VirtualBox .7z done, pfSense/Netgate installer .img.gz done, Windows 11 ISO done (Abiola confirmed "done" December 20, 2026, 23:14 EST). Then build in this order, one VM at a time, screenshot each stage:
1. Sales-PC (Windows 11 Pro VM, 4 GB RAM, 2 CPUs, 60 GB disk, Adapter 1 Host-only). Install Pro, set DNS to 192.168.56.10, join homelab.local, sign in as jsmith, test Lab-Policy.
2. Clone/copy for Audit-PC and HR-PC (rename, rejoin domain each).
3. Kali attacker VM: extract kali-linux-2026.3-virtualbox-amd64.7z with 7-Zip, VirtualBox → Machine → Add → .vbox file, Adapter Host-only, login kali/kali then change password.
4. Ubuntu Server VM (2-4 GB RAM, 2 CPUs, 40 GB, Host-only + NAT if updates needed): install from ubuntu-26.10-live-server-amd64.iso; later Docker for Email (mailcow) and Elastic Monitoring.
5. pfSense firewall VM (2 GB RAM, 2 CPUs, 20 GB): extract netgate installer .img.gz, Adapter 1 NAT (WAN), Adapter 2 Host-only (LAN); or OPNsense dvd ISO if he picks OPNsense per topology slide — decide one firewall only.
6. Physical network: Dell (main) + HP laptop on charger + MacBook + printer on same home Wi-Fi/LAN; test ping between them, share printer.
7. Verify DC1: ipconfig + nslookup homelab.local screenshot; configure one real Lab-Policy setting (no script needed); account unlock + Log On To practice.
RAM rule: host 32 GB — run DC1 (8 GB) + 2-3 client VMs at a time, not everything at once.
Sales-PC VM created December 20, 2026, 23:21 EST (screenshots): Windows 11 Pro ISO (Windows11_Client_x64_en-us_26300_9457.iso), 4096 MB RAM, 2 CPUs, Use EFI, 80 GB VDI, unattended installation unchecked. Adapter 1 changed NAT → Host-only Adapter and OK clicked (Abiola confirmed December 20, 2026, 23:23 EST). Not started yet — Abiola stopped to sleep December 20, 2026, 23:24 EST. Next: Start Sales-PC, install Windows 11 Pro, then start DC1, set client DNS 192.168.56.10, join homelab.local.

GitHub documented December 20, 2026, 23:27 EST: jamicyber/it-portfolio labs/active-directory-lab.md rewritten to verified Dec 19-20 build + target architecture (commit 73bba7f), README updated + NPower corrected to attended/not completed (commit 185fe32).

## Not yet done
- Configure a Lab-Policy setting
- Windows client VM join to homelab.local
- Account unlock practice
- Screenshots for GitHub portfolio

Passwords are not recorded in this file.
