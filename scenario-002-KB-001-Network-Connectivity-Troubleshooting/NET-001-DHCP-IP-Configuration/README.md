# NET-001 – DHCP / IP Configuration Problem

**Category:** Network Connectivity  
**Level:** Tier 1 Help Desk  
**Scenario type:** Guided troubleshooting  
**Priority:** Medium  
**Status:** Escalated

## 1. Scenario Overview

A user reported that their computer could not access the internet or company network resources. A colleague working nearby had no connectivity issues.

The objective was to investigate the affected computer's IP configuration and determine why it could not obtain normal network connectivity.

## 2. Initial Symptoms

- User unable to access network resources.
- Colleague's computer working normally.
- Computer connected to the network but unable to communicate.
- Restarting did not resolve the issue.

## 3. Troubleshooting Performed

### Step 1 – Compare IP configuration

Command:

`ipconfig /all`

**Affected computer:**
- IPv4 address: `169.254.87.32`
- No default gateway assigned.
- No normal DHCP lease obtained.

**Working colleague's computer:**
- IPv4 address: `192.168.10.45`
- Default gateway: `192.168.10.1`
- DHCP server: `192.168.10.10`
- DNS servers: `192.168.10.10`, `192.168.10.11`

The affected computer had an APIPA address (`169.254.x.x`), indicating that it had not obtained a normal IPv4 configuration from DHCP.

### Step 2 – Attempt DHCP renewal

Commands:

`ipconfig /release`

`ipconfig /renew`

The DHCP renewal attempt timed out. The computer could not obtain a valid lease.

### Step 3 – Test connectivity

Additional tests were performed to investigate communication with the network and external destinations.

The results supported the finding that normal network connectivity had not been established.

### Step 4 – Check network adapter and system events

- Device Manager showed no warning on the network adapter.
- Event Viewer showed DHCP Client events indicating a DHCP timeout and lease expiration.
- An Ethernet link-established event was also observed.

## 4. Findings

The affected computer had an APIPA address instead of a valid DHCP-assigned address.

The DHCP renewal attempt failed, and Event Viewer contained related DHCP errors.

The evidence suggested a DHCP communication or infrastructure problem. The exact root cause was not confirmed.

## 5. Resolution / Escalation

**Decision:** Escalated to the Network Team.

The issue required further investigation of DHCP services or network infrastructure beyond the available Tier 1 scope.

No unauthorised infrastructure changes were made.

## 6. Key Learning Points

- APIPA addresses (`169.254.x.x`) indicate that a normal DHCP configuration was not obtained.
- DHCP automatically provides IP configuration to clients.
- `ipconfig /all` helps identify IP, gateway, DHCP and DNS configuration.
- `ipconfig /release` and `/renew` can help refresh a DHCP lease.
- Event Viewer can provide useful evidence of DHCP failures.
- Tier 1 should document findings and escalate infrastructure problems beyond their permissions.
