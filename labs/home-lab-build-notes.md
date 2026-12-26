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
- Promotion prerequisites passed; signed in as homelab.local domain administrator
- IP address (host-only): 192.168.56.10, subnet 255.255.255.0, DNS points to itself (192.168.56.10) — set in DC1 (static IP) so clients can find the domain
- NAT adapter (192.168.122.15, gateway 192.168.122.1) for internet/updates

## Build plan
I plan to build in this order:
1. Windows Server → Active Directory (DNS, users/groups) — this server is the DNS server, and it works as one because it uses its own IP address (192.168.56.10) as its DNS server
2. Sales, Audit, HR client PCs, then join them to the domain and add users to groups (I plan to join the HR, Sales and Audit PCs, create users and add them to groups, and practise Group Policy, permission structures and troubleshooting)
3. Kali Linux attacker VM (I downloaded Kali VirtualBox .7z, about 3.5 GB, and have extracted it; I add it in VirtualBox via Machine → Add, and set its network to Host-only so it can reach the domain network)
4. Ubuntu Server (web, database, Docker, email, monitoring)
5. Firewall (pfSense/OPNsense)
6. Physical devices (router, managed switch) integrated with the lab

My goal: security monitoring and detection with Wazuh — collecting logs from the Windows clients and the domain controller and practising detection and response, like a Wazuh detection setup across my physical and virtual devices.

## Done so far
- I installed VirtualBox and created the Windows Server VM (DC1); I installed the OS and set the computer name to DC1.
- I promoted DC1 to a domain controller and created the forest/domain homelab.local (NetBIOS: HOMELAB); I verified with `Get-ADDomain` that the forest is homelab.local, DomainMode is Windows2016Domain, and the PDC emulator is DC1.homelab.local.
- I set DC1's static host-only IP to 192.168.56.10 with DNS pointing to itself.
- I created department OUs (Sales, HR, IT, Audit) under Homelab Users, a Homelab Computers OU, and security groups: Sales Users, HR Users, Audit Users, IT Admins.
- I created users John Smith (HR, jsmith@homelab.local), Jane Doe (Sales, jdoe@homelab.local) and Admin User (IT, admin@homelab.local), each added to their department group; passwords set to never expire (lab only, to avoid lockouts while learning — production would use strong passwords with expiry).
- I created the "Department Wallpaper" GPO (desktop wallpaper via a UNC path, with Prevent Changing Desktop Background enabled) and linked it to the Homelab Users OU; enforcement is not yet verified on a client.
- December 25, 2026: I created Sales-PC (6144 MB RAM, 3 CPUs, 80 GB disk, Adapter 1 Host-only) and installed Windows 11 Pro using an offline local account during setup. I set DNS to 192.168.56.10 and joined **homelab.local** — "Welcome to the homelab.local domain." I verified sign-in as Jane Doe (**jdoe@homelab.local**).
- December 26, 2026: I created Audit-PC (6144 MB RAM, 3 CPUs, 80 GB disk, Adapter 1 Host-only) and installed Windows 11 Pro. I installed Guest Additions 7.2.22, set DNS to 192.168.56.10, and joined **homelab.local** — "Welcome to the homelab.local domain." I verified sign-in as Jane Doe (**jdoe@homelab.local**).
- December 26, 2026: I created HR-PC (6144 MB RAM, 3 CPUs, 80 GB disk, Adapter 1 Host-only) and installed Windows 11 Pro. I installed Guest Additions 7.2.22, set DNS to 192.168.56.10, and joined **homelab.local** — "Welcome to the homelab.local domain." I verified sign-in as John Smith (**jsmith@homelab.local**). HR-PC joined December 26, 2026.
- All three Windows clients are now domain-joined: Sales-PC (December 25, 2026), Audit-PC (December 26, 2026) and HR-PC (December 26, 2026).
- I run one client at a time with DC1 to keep host RAM manageable.

## Not yet done
- Kali attacker VM (extract .7z, VirtualBox → Machine → Add, Host-only)
- Ubuntu Server
- Firewall (pfSense/OPNsense)
- Physical devices integrated with the lab
- Wazuh monitoring goal: log collection, alerting and security monitoring across the lab

## Where the live evidence is
I record the step-by-step build, with screenshots, in [Active Directory Lab](active-directory-lab.md); this file is my running log, and that file is the polished lab write-up.
