# pfSense Network Lab

A pfSense firewall at the edge of my home lab, used to practise network segmentation and the core services every support technician ends up troubleshooting: firewall rules, DNS, and DHCP.

## Goal

Build a lab network with a real firewall in front of it — separate segments for different systems, explicit rules for what traffic may pass, and working DNS/DHCP — then use it to understand how connectivity problems actually present.

## Setup

- **Firewall:** pfSense running in the home lab
- **Segments:** separate networks for lab systems so traffic between them passes through the firewall
- **Services:** DNS resolution and DHCP addressing provided to lab clients

## What I configured

- Installed pfSense and configured its interfaces for the lab segments
- Built firewall rules controlling which traffic is allowed between segments and out to the internet, defaulting to deny and opening only what is needed
- Configured DHCP scopes so lab systems receive addresses, gateway, and DNS settings automatically
- Configured DNS so internal lab names resolve alongside external names
- Tested rules by generating traffic between segments and confirming allowed and blocked flows behave as intended
- Used the firewall logs to diagnose why a connection failed — rule, routing, or name resolution — which is the same first question in real network troubleshooting

## Skills demonstrated

- Firewall installation and rule design
- Network segmentation
- DHCP scope configuration
- DNS configuration and troubleshooting
- Reading firewall logs to diagnose connectivity issues

*Home-lab practice environment — not a production network.*
