# Brute-Force / Logon Failure Detection with Wazuh

## Objective
Deploy a Wazuh SIEM, enroll a Windows endpoint, simulate failed network logons, and investigate the resulting alerts in Threat Hunting.

## Lab setup
- Wazuh 4.14.11 all-in-one VM (VirtualBox OVA), dashboard on the home LAN
- Windows 11 endpoint with Wazuh agent 4.14.11, enrolled as `abiola-pc` (agent 001, status Active)
- Agent service started with `NET START WazuhSvc`

![Wazuh agent active](wazuh-agent-active.jpg)

## Simulation
Failed SMB network logons against the local IPC$ share with non-existent users:

```powershell
foreach($i in 1..10){ $u="attacker$i"; net use \\127.0.0.1\IPC$ /user:$u WrongPass123! }
```

Each attempt returned System error 1326 (user name or password incorrect).

## Detection
- Wazuh Threat Hunting, Authentication failure filter: 11 hits
- Single failures: rule 60122, level 5, "Logon Failure - Unknown user or bad password"
- Correlation alert: "Multiple Windows Logon Failures" after repeated failures in a short window

![Threat Hunting dashboard - 11 authentication failures](threat-hunting-dashboard.jpg)
![Authentication failure events in Wazuh Threat Hunting](brute-force-events.jpg)

## Investigation (example event)
- targetUserName: attacker7
- Source ipAddress: 127.0.0.1 (localhost — controlled simulation, not an external attacker)
- logonType: 3 (network logon), authentication package NTLM, logon process NtLmSsp
- status 0xc000006d, subStatus 0xc0000064 (user does not exist)
- Workstation: ABIOLA, channel: Security
- MITRE ATT&CK mapping on rule 60122: T1531

![Logon failure document details](logon-failure-details.jpg)

## What I learned
- How a SIEM agent enrolls and forwards Windows Security events to a manager
- How failed logons (Event ID 4625 pattern) become SIEM alerts
- Reading investigation fields: target user, source IP, logon type, status/subStatus codes
- Difference between a single logon failure and a correlated multiple-failure (brute-force pattern) alert
- A real attack would show an external source IP instead of 127.0.0.1

## Next steps
- Custom frequency rule (e.g. 5+ failures in 5 minutes, higher level)
- Successful logon after failures (4624) correlation
- Account lockout / response actions

*Home-lab practice on my own systems — not a production SOC.*
