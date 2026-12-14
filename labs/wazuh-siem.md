# Wazuh SIEM Lab

A security monitoring setup in my home lab: Wazuh collecting logs from lab systems so I can practise the alert triage work behind SOC and junior security analyst roles.

## Goal

Stand up a working SIEM, get real log data flowing from lab endpoints, and practise reviewing, triaging, and documenting alerts the way an analyst would — what fired, why, whether it matters, and what to do next.

## Setup

- **SIEM:** Wazuh manager running in the home lab
- **Endpoints:** Wazuh agents deployed on lab systems (Windows and Linux)
- **Data:** operating-system and security logs collected centrally from agent systems

## What I configured and practised

- Installed the Wazuh manager and enrolled agents on lab endpoints
- Verified log collection end to end — events from agent systems arriving and indexing in the manager
- Reviewed the alert stream and learned to separate routine noise from events worth investigating
- Triaged alerts by checking the source host, the user and process involved, and surrounding events for context
- Documented investigations: what the alert was, what I checked, what I concluded, and any follow-up action
- Used the lab to see how common activity — logons, failed logons, service changes, file changes — appears in security telemetry

## Skills demonstrated

- SIEM deployment and agent management
- Log collection and verification
- Alert triage and basic incident investigation
- Security event documentation
- Understanding of Windows/Linux security telemetry

*Home-lab practice environment monitoring my own systems — not a production SOC.*
