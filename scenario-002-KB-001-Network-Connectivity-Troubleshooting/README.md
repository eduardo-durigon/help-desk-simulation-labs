# KB-001: Network Connectivity Troubleshooting

**Tier 1 Help Desk – Practical Troubleshooting Labs**

## Overview

This collection contains seven simulated Tier 1 Help Desk scenarios focused on diagnosing and troubleshooting network connectivity issues in a Windows environment.

Each scenario is based on a realistic support ticket. The objective is to practise gathering information, performing diagnostic tests, interpreting results, identifying potential causes, documenting findings, and deciding when to escalate an issue.

The simulations follow a practical troubleshooting approach, with an emphasis on understanding the reasoning behind each diagnostic step rather than simply following instructions.

## Learning Objectives

- Troubleshoot common IP configuration and connectivity problems.
- Understand DHCP, DNS, default gateways and subnetting in practical situations.
- Use Windows command-line tools to diagnose network issues.
- Compare affected and working computers to identify differences.
- Investigate Ethernet connectivity and internal network resources.
- Understand basic firewall troubleshooting.
- Recognise the limits of Tier 1 support and when escalation is required.
- Document troubleshooting steps and findings clearly.

## Lab Scenarios

| Lab | Scenario | Main Topics |
|---|---|---|
| NET-001 | DHCP / IP Configuration Problem | APIPA, DHCP, IP addressing |
| NET-002 | DNS Resolution Problem | DNS queries, name resolution |
| NET-003 | Missing Default Gateway | Routing, default gateway |
| NET-004 | Intermittent Ethernet Disconnections | Ethernet, drivers, Event Viewer |
| NET-005 | DNS Query Failure | DNS servers, firewall investigation |
| NET-006 | Internal Resource Resolution Problem | Internal DNS, hostnames, shared resources |
| NET-007 | Sales Shared Folder Inaccessible | SMB, TCP port 445, Windows Firewall |

## Tools and Commands Practised

- `ipconfig /all`
- `ipconfig /release`
- `ipconfig /renew`
- `ipconfig /flushdns`
- `ping`
- `nslookup`
- `route print`
- `netsh wlan show interfaces`
- `Test-NetConnection`
- `Get-NetFirewallProfile`
- `Get-NetFirewallRule`
- Windows Event Viewer
- Device Manager

## Troubleshooting Methodology

The scenarios follow a structured troubleshooting process:

1. Identify the problem and gather information.
2. Establish the scope and compare affected and working devices.
3. Check network configuration and basic connectivity.
4. Perform targeted diagnostic tests.
5. Interpret results and identify possible causes.
6. Apply an authorised fix or escalate when necessary.
7. Verify the outcome and document the resolution.

## Tier 1 Support Principles

Throughout these labs, particular attention is given to:

- Making one change at a time.
- Avoiding unauthorised configuration changes.
- Protecting company systems and user data.
- Distinguishing symptoms from confirmed root causes.
- Recording diagnostic results accurately.
- Escalating issues that require higher permissions or specialist investigation.

## Disclaimer

These are educational simulations created for practical learning and portfolio development. The scenarios are fictional and do not represent actual company incidents.
