# Active Directory Home Lab — My Build Notes

I started this lab on December 19, 2026 and promoted the domain on December 20, 2026 (Toronto time). I write these notes myself as I build.

## Domain controller
- Host: my Dell PC (32 GB RAM), VirtualBox. Physical devices I am connecting together in the lab: Dell (main), HP laptop (poor battery — keep on charger), MacBook, and a printer, all working together on the network like my Wazuh detection setup.
- VM: DC1 — 8192 MB RAM (upgraded from 4096 MB on December 20, 2026 after repeated hanging; shut down, changed Base Memory in VirtualBox Settings, then started again with GUI), 4 CPUs (upgraded from 2 on December 20, 2026 evening after repeated hanging/session locked; powered off, Settings → System → Processor set to 4, OK, verified by screenshot, then Start), 61.97 GB disk, Adapter 1 NAT + Adapter 2 Host-only
- OS: Windows Server 2022 Standard Evaluation (Desktop Experience)
- Computer name: DC1
- Forest/domain: homelab.local (NetBIOS: HOMELAB)
- Roles: Active Directory Domain Services, DNS server, Global Catalog
- Forest/domain functional levels: Windows Server 2016
- Promotion prerequisites passed; signed in as HOMELAB\Administrator after restart
- DC1 was on NAT/DHCP 10.0.2.15 at promotion.
- December 20, 2026 evening: DC1 shut down properly (Start → Power → Shut down, not restart), VirtualBox Settings → Network → Adapter 2 enabled and set to Host-only Adapter (Adapter 1 NAT left as-is), saved with OK, verified by screenshot. DC1 restarted and signed in. I set Ethernet 2 IPv4 to static 192.168.56.10, subnet 255.255.255.0, default gateway blank, preferred DNS 127.0.0.1, alternate DNS blank, saved with OK/OK; Network Connections screenshot showed Ethernet and Ethernet 2, both homelab.local. DC1 froze once during IP entry (mouse moved, clicks/typing did not work) and was recovered with Machine → Reset; ipconfig/nslookup verification not yet shown. Client DNS for join: 192.168.56.10.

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
- AllStaff (Global, Security) — Staff OU, created December 20, 2026; members John Smith and Marry Johnson (both homelab.local/Staff), verified by screenshot December 20, 2026, then Apply/OK

## Practice done
- Password reset for John Smith (jsmith) — December 20, 2026; "User must change password at next logon" ticked, account shown Unlocked, confirmation that the password was changed

## Group Policy
- December 20, 2026 evening: Group Policy Management opened, Forest: homelab.local expanded to show Disabled, IT, Staff, Group Policy Objects. Group Policy Objects list showed Default Domain Controllers Policy and Default Domain Policy (both Enabled). Right-click → New, Name: Lab-Policy, Source Starter GPO: (none), OK. Lab-Policy appeared in Group Policy Objects in homelab.local, Enabled, WMI Filter None, modified 12/20/2026, verified by screenshot. Right-click Lab-Policy → Edit opened Group Policy Management Editor: Lab-Policy [DC1.HOMELAB.LOCAL] Policy, Computer Configuration and User Configuration (Policies, Preferences), verified by screenshot. Then navigated in the editor: User Configuration → Policies → Windows Settings → Scripts (Logon/Logoff), opened Logon Properties (Logon Scripts for Lab-Policy, Scripts/PowerShell Scripts tabs, empty Name/Parameters list, Add/Edit/Remove/Show Files), verified by screenshot December 20, 2026 evening. No script added (Add a Script / Browse opened the empty SYSVOL Logon folder, cancelled), no policy setting configured. Editor closed, back in Group Policy Management. Link an Existing GPO opened Select GPO (Look in: homelab.local; Default Domain Controllers Policy, Default Domain Policy, Lab-Policy), Lab-Policy selected/highlighted, verified by screenshot December 20, 2026 evening. I pressed OK and linked Lab-Policy at the homelab.local domain level. Reopened Lab-Policy editor and Logon Properties again — still empty, Browse showed empty SYSVOL Logon folder, no script exists to add. No logon script exists yet; I will add one only when I have script content ready.

## My cybersecurity home-lab plan (December 20, 2026)
I set the target architecture: internet → router → pfSense/Netgate firewall → network switch → operations subnet + IT subnet, with Windows Server (DC1, done), Ubuntu Server, Kali Linux, and Windows client PCs for HR, Audit and CIS/IT, all connected so they communicate. Core components: network switch, pfSense firewall, router, Windows Server, Ubuntu Server, Kali, Windows PCs. Lab-Policy is linked at domain level; no GPO setting/script configured yet.

My Core Components list: 1) Virtualization manager: VirtualBox; 2) Windows Server (Domain Controller): Active Directory, DNS, DHCP (DHCP not yet installed on DC1); 3) Ubuntu Server: web apps, databases, or containers (e.g. Docker); 4) Firewall (pfSense Netgate): secures internal traffic, provides NAT; 5) Windows PCs for Sales, Audit, HR; 6) Kali Linux; 7) Router: connects LAN to internet; 8) Client Devices: Windows and Ubuntu desktops/laptops. Client departments: Sales, Audit, HR. Any Windows client version works (7, 8, 10 or 11); I use Windows 11 Pro ISO (Pro needed for domain join).

## Step-by-step build order
1. Download Windows 11 ISO (Microsoft official page, multi-edition x64, English, 64-bit Download) for Sales/Audit/HR client VMs; install Windows Pro (Home cannot join a domain)
2. Download Kali Linux ISO — my "pirate" attacker machine
3. Download Ubuntu Server ISO
4. Download pfSense (Netgate) ISO for the firewall VM
5. Build client VMs (Sales, Audit, HR), join to homelab.local, test users + Lab-Policy; connect physical Dell, HP laptop (on charger), MacBook and printer on the network
6. Build Kali attacker VM, Ubuntu Server VM, pfSense firewall; connect operations + IT subnets through switch/router/firewall

Downloads (December 20, 2026): ubuntu-26.10-live-server-amd64.iso (168 MB of 2.7 GB, 13 mins left — note 26.10 is interim, not LTS); netgate-installer-26.10-BETA-amd64-20261214-2139.img.gz (55.2 MB of 637 MB, 5 hours left at 33.6 KB/s — beta Netgate installer image, not a plain ISO); kali-linux-2026.3-virtualbox-amd64.7z (1.3 GB of 3.6 GB, 1 hour left). Windows11InstallationAssistant.exe was downloaded by mistake and Removed (do not open — it upgrades the Dell). Update 23:05 EST: Windows11_Client_x64_en-us_26300_9457.iso downloading (247 MB of 8.4 GB, 15 mins left); ubuntu-26.10-live-server-amd64.iso done (Open file); netgate installer 135 MB of 637 MB, 5 mins left; Kali 2.4 GB of 3.6 GB, 1 min left. SERVER_EVAL_x64FRE_en-us.iso already downloaded.

My lab topology: Internet cloud → OPNsense Next-Gen Firewall → Virtual L2 Switch. Virtual Servers on the switch: Email Server, AD/DC/DNS, Ubuntu Server, Elastic Monitoring. Virtual Clients: Windows 10 Client, Kali attack machine. Note: my topology shows OPNsense; I also downloaded the pfSense/Netgate installer — I will pick one firewall before building.

## How to start working on it (build plan, December 20, 2026)
Downloads: Ubuntu Server ISO done, Kali VirtualBox .7z done, pfSense/Netgate installer .img.gz done, Windows 11 ISO done. I build in this order, one VM at a time, screenshot each stage:
1. Sales-PC (Windows 11 Pro VM, 4 GB RAM, 2 CPUs, 60 GB disk, Adapter 1 Host-only). Install Pro, set DNS to 192.168.56.10, join homelab.local, sign in as jsmith, test Lab-Policy.
2. Clone/copy for Audit-PC and HR-PC (rename, rejoin domain each).
3. Kali attacker VM: extract kali-linux-2026.3-virtualbox-amd64.7z with 7-Zip, VirtualBox → Machine → Add → .vbox file, Adapter Host-only and sign in, then change the default password.
4. Ubuntu Server VM (2–4 GB RAM, 2 CPUs, 40 GB, Host-only + NAT if updates needed): install from ubuntu-26.10-live-server-amd64.iso; later Docker for Email (mailcow) and Elastic Monitoring.
5. pfSense firewall VM (2 GB RAM, 2 CPUs, 20 GB): extract netgate installer .img.gz, Adapter 1 NAT (WAN), Adapter 2 Host-only (LAN); or OPNsense dvd ISO per my topology — I decide one firewall only.
6. Physical network: Dell (main) + HP laptop on charger + MacBook + printer on same home Wi-Fi/LAN; test ping between them, share printer.
7. Verify DC1: ipconfig + nslookup homelab.local screenshot; configure one real Lab-Policy setting (no script needed); account unlock + Log On To practice. RAM rule: host 32 GB — run DC1 (8 GB) + 2–3 client VMs at a time, not everything at once.

Sales-PC VM created December 20, 2026, 23:21 EST (screenshots): Windows 11 Pro ISO (Windows11_Client_x64_en-us_26300_9457.iso), 4096 MB RAM, 2 CPUs, Use EFI, 80 GB VDI, unattended installation unchecked. I changed Adapter 1 NAT → Host-only Adapter and clicked OK. Not started yet. Next: start Sales-PC, install Windows 11 Pro, then start DC1, set client DNS 192.168.56.10, join homelab.local.

I documented this build on my GitHub portfolio on December 20, 2026.

## December 22–26, 2026 — clients joined
- December 22, 2026: I verified DC1 from Server Manager (AD DS/DNS healthy), `ipconfig` showed Ethernet 2 at 192.168.56.10, and `nslookup homelab.local` resolved to 192.168.56.10.
- December 25, 2026: Sales-PC would not boot to Setup at 2 CPUs (black screen). I raised it to 3 CPUs and it booted. Video memory maximum on this VM is 128 MB, so I left it there. I installed Windows 11 Pro, completed setup with a local account, installed VirtualBox Guest Additions from the Guest Additions CD, set DNS to 192.168.56.10, joined homelab.local, restarted, and verified sign-in as HOMELAB\jsmith.
- December 25, 2026: I configured a Desktop Wallpaper setting in Lab-Policy, but I do **not** claim GPO enforcement from it — that wallpaper was already the default before the policy, so it proved nothing. I will retest with a visibly different setting.
- December 25–26, 2026: I powered Sales-PC off, then created Audit-PC (6144 MB RAM, 3 CPUs, 80 GB, Host-only, unattended installation unticked) and installed Windows 11 Pro. I completed setup with a local account, installed Guest Additions (the reboot hung once; Machine → Reset recovered it), set DNS to 192.168.56.10, and joined homelab.local — "Welcome to the homelab.local domain."
- December 26, 2026: Marry Johnson's first domain sign-in on Audit-PC failed because her password had never been reset. I reset it in Active Directory Users and Computers under the Staff OU with must-change-at-next-logon; she signed in as mjohnson@homelab.local, set a new password, and reached her desktop. Audit-PC is complete, and I powered it off before the next build. DC1 stays running.
- December 26, 2026: I created HR-PC (6144 MB RAM, 3 CPUs, 80 GB disk, Adapter 1 Host-only) and installed Windows 11 Pro. I installed Guest Additions 7.2.22, set DNS to 192.168.56.10, and joined homelab.local — "Welcome to the homelab.local domain." I verified sign-in as John Smith (jsmith@homelab.local). HR-PC joined December 26, 2026.
- All three Windows clients are now domain-joined: Sales-PC (December 25, 2026), Audit-PC (December 26, 2026) and HR-PC (December 26, 2026).
- December 26, 2026: I extracted the Kali Linux 2026.3 VirtualBox image from its .7z archive and added it as a Debian 64-bit VM with 2048 MB RAM, 2 CPUs, 128 MB video memory and an 80.09 GB disk. For the first boot I kept Adapter 1 on NAT. I verified the Kali desktop from a screenshot and adjusted the display to fit full screen. I then ran `sudo apt update`, which completed and reported that 1487 packages can be upgraded. I confirmed the full upgrade, which finished on December 26, 2026, and the prompt returned (1401 upgrading, 77 installing, 2823 MB to download). This is authorized practice in my own lab for cybersecurity defence. December 26, 2026 (evening): I raised Kali RAM from 2048 MB to 4096 MB and added Adapter 2 as Host-only while keeping Adapter 1 NAT. I started Kali and ran ping -c 4 192.168.56.10: 4 packets transmitted, 4 received, 0% packet loss — Kali can reach DC1 on my Host-only lab network. Next I will shut Kali down, then build Ubuntu Server.
- My goal is a complete organisation-style environment: department PCs talking to each other through DC1, then Kali, Ubuntu Server, a firewall and my physical devices, with Wazuh monitoring/logging across the PCs so I can practise security analysis and attack hunting.

- December 26, 2026 late evening: I installed Ubuntu Server 26.10 in VirtualBox (4096 MB RAM, 2 CPUs, EFI, 40.37 GB VDI, Adapter 1 NAT + Adapter 2 Host-only) and completed the installation. My exact username is `ab_cyber`. I recovered access with a GRUB root-shell password reset, then verified normal login. `enp0s3` is 10.0.2.15 (NAT) and `enp0s8` is 192.168.56.106 (Host-only). I ran `ping -c 4 192.168.56.10` to DC1: 4 transmitted, 4 received, 0% loss, ttl=128. Next is the firewall VM; physical devices and Wazuh monitoring of Ubuntu remain goals only.

- December 27, 2026 early morning: I installed pfSense 26.10 (RC) in VirtualBox (FreeBSD 64-bit, 2048 MB RAM, 2 CPUs, EFI off, 16 GB VDI, ISO netgate-installer-26.10-RC-amd64-20261218-1846.iso). Netgate Installer v26.10-RC, install with latest updates, connectivity check passed, GPT/ZFS Stripe on ada0 16G; installation complete, ISO force-unmounted, rebooted into the installed system. WAN em0 is NAT/DHCP 10.0.2.15/24; LAN em1 is Host-only static 192.168.56.2/24, no LAN gateway, no IPv6, DHCP server disabled, HTTPS webConfigurator kept. I changed the admin password myself (not recorded). Ping from pfSense to DC1 192.168.56.10: 3 transmitted, 3 received, 0.0% packet loss, ttl=128. I then signed in to the web GUI at https://192.168.56.2/ (proceeding past the self-signed certificate warning for my own lab), completed the setup wizard with America/Toronto time, and verified the dashboard for pfSense 26.10-RC with WAN 10.0.2.15 and LAN 192.168.56.2/24 up. On WAN I kept no pass rule except Block bogon networks. On LAN I kept the defaults and added a logged Pass IPv4 ICMP rule from LAN subnets to LAN address, then applied changes successfully. From my Dell host, `ping 192.168.56.2` returned Sent 4, Received 4, Lost 0 (0% loss), TTL=64. I do not claim NAT routing for clients, DHCP service, or Wazuh monitoring of pfSense as done.

## Physical devices stage - December 27, 2026

- My Dell host is 10.0.0.68 on Wi-Fi (lab Host-only 192.168.56.1, gateway 10.0.0.1). My HP laptop is 10.0.0.107; I cleared its BIOS Administrator and Power-On passwords myself and verified it boots with no BIOS password prompt. After enabling File and Printer Sharing rules on the Dell (`Updated 32 rule(s). Ok.`), HP `ping 10.0.0.68` returned 4/4, 0% loss, TTL=128, average 3ms.
- My MacBook Pro is 10.0.0.84 (`ipconfig getifaddr en0`); `ping -c 4 10.0.0.68` returned 4/4, 0.0% loss, ttl=128, average 31.353ms.
- My HP printer first showed wireless Status OFF with an old SSID. I reconnected it with Wireless Setup Wizard to Naomi, the Wi-Fi network my PCs use, entering the passphrase myself. It showed Connection established on Naomi, Channel 1 (2.4 GHz), Status Ready, Wireless ON, IPv4 10.0.0.20. Dell `ping 10.0.0.20` returned 4/4, 0% loss, TTL=255, average 24ms.
- Physical devices stage complete. Next: DC1 ping 192.168.56.107, then DC1 agent enrollment.

## Wazuh lab-network stage - December 27, 2026

- I first reached my Wazuh 4.14.11 dashboard on its Bridged adapter at 10.0.0.235; Agents Summary showed 0 active / 1 disconnected. pfSense was powered off and DC1 stayed running.
- I shut Wazuh down and moved Adapter 1 to my lab network: after briefly setting Internal Network by mistake, I corrected it to Host-only Adapter (VirtualBox Host-Only Ethernet Adapter, Virtual Cable Connected). After restart and console login, `ip -br a` showed eth0 UP 192.168.56.107/24.
- I opened https://192.168.56.107 (http was refused), signed in to the dashboard, and verified API Connections: default, Cluster Disabled, Manager wazuh-server, Host https://127.0.0.1, Port 55000, Status Online, Version v4.14.11.
- Next: ping 192.168.56.107 from DC1, then enroll the DC1 agent first. I do not claim DC1 agent enrollment or Wazuh monitoring of my lab PCs as done yet.

## Not yet done
- NAT routing for clients and DHCP service on pfSense (pfSense installed December 27, 2026; see above)
- One visibly different Lab-Policy setting, tested before/after (wallpaper test did not prove enforcement)
- Account unlock practice with a locked account; Log On To restrictions; DHCP on DC1
- Wazuh agents/logging on the department clients

Passwords are not recorded in this file.


- December 28, 2026 (night): I enrolled DC1 (Windows Server 2022, homelab.local, 192.168.56.10, ID 002) in Wazuh v4.14.11 after fixing "Invalid group: Default" to "default" in ossec.conf and restarting WazuhSvc; DC1 went pending, then active. I also reconnected abiola-pc (my main Dell, ID 001) by correcting its manager address from 10.0.0.234 to 192.168.56.107. My dashboard now shows Agents (2), Active (2), Disconnected (0). On DC1 I can see about 360 events, vulnerability findings (122 Critical, 2,751 High, 1,015 Medium, 10 Low), a CIS Windows Server 2022 assessment (99 passed, 260 failed, 27%), and MITRE ATT&CK activity (Defense Evasion 5, Initial Access 4, Persistence 4, Privilege Escalation 4). Next: I will analyse the DC1 logs, then enrol Sales-PC, Audit-PC, HR-PC, Ubuntu and Kali one by one; those systems are not yet monitored.

- December 29, 2026 (night): I gave my Wazuh VM a second network adapter — Bridged on Wi-Fi (10.0.0.78) alongside the lab Host-only network (192.168.56.107) — so my physical MacBook can reach the same manager as my lab VMs. Ping from the MacBook: 4/4, 0% loss. I installed the Intel Wazuh agent 4.14.11 on macOS 12.7.6; it first failed because `ossec.conf` still had the placeholder `MANAGER_IP`. I fixed the manager address, restarted the agent, and all services came up running. My dashboard now shows Agents (4), Active (2) — my main Dell and my MacBook Pro (ID 004). DC1 and Sales-PC show disconnected only because those VMs are off; they are enrolled and reconnect when powered on. I now have Windows and macOS endpoints reporting to one SIEM. Next: Audit-PC, HR-PC, Ubuntu and Kali, one by one.
- December 30, 2026 (12:01 a.m. EST): After all my Wazuh agents showed disconnected, I restarted my Wazuh VM and changed my MacBook agent's manager address back to 10.0.0.78. The dashboard recovered step by step — Active (2), then Active (3), then Active (4). Final dashboard verified: Agents (4), Active (4), Disconnected (0) — abiola-pc ID 001, DC1 ID 002, Sales-PC ID 003 and my MacBook ID 004, all group default, v4.14.11 (screenshot-verified). Next: Audit-PC, HR-PC, Ubuntu and Kali agents one by one — not claimed yet.

## Wazuh Audit-PC stage — December 30–31, 2026

- On December 30–31, 2026, I enrolled **Audit-PC** as Wazuh agent **ID 005**. I now have 5 agents enrolled, all on v4.14.11 in the default group: abiola-pc, DC1, Sales-PC, MacBook and Audit-PC.
- I shut Audit-PC down and enabled Adapter 2 NAT.
- My first attempt to start the Wazuh service failed with System error 1067. I verified the manager, agent and group in the configuration, and the service then started successfully.
- On the dashboard at 12:01 a.m. EST on December 31, 2026, I verified Active (4) and Disconnected (1), with Audit-PC Active. Sales-PC was the disconnected agent because it was powered off.
- My next Wazuh enrolments are HR-PC, Ubuntu and Kali; I have not enrolled them yet.

- December 31, 2026 (4:45 p.m. EST): I removed Marry Johnson's temporary Domain Admins membership that I had added for the Audit-PC Wazuh install, and screenshot-verified her Member Of showed only AllStaff and Domain Users. Temporary admin access is closed. My Wazuh dashboard at 4:34 p.m. showed Agents (5), Active (3) — abiola-pc ID 001, DC1 ID 002, Audit-PC ID 005 — and Disconnected (2) — Sales-PC ID 003 and my MacBook ID 004 — because those machines were off. Next: HR-PC, Ubuntu and Kali agents one by one — not claimed yet.

- On January 1, 2027, all 5 of my Wazuh agents were Active together for the first time — abiola-pc, DC1, Sales-PC, my MacBook and Audit-PC, Active (5), Disconnected (0), screenshot-verified. Next: HR-PC, Ubuntu and Kali one by one.
