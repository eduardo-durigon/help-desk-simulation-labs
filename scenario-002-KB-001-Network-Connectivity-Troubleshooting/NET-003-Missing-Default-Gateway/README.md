# NET-003 – Missing Default Gateway

**Category:** Network Connectivity  
**Level:** Tier 1 Help Desk  
**Scenario type:** Guided troubleshooting  
**Priority:** Medium  
**Status:** Escalated

## 1. Scenario Overview

A user reported that their computer could communicate with some devices but could not access external networks.

A colleague working on the same network had no issues.

The objective was to compare network configurations and investigate the missing connectivity.

## 2. Initial Symptoms

- User unable to access external resources.
- Local network communication was possible.
- Colleague's computer worked normally.
- The issue appeared isolated to one computer.

## 3. Troubleshooting Performed

### Step 1 – Compare IP configuration

Command:

`ipconfig /all`

**Affected computer:**
- IPv4 address: `192.168.10.78`
- Subnet mask: `255.255.255.0`
- Default gateway: Missing
- DHCP server: `192.168.10.10`
- DNS servers: `192.168.10.10`, `192.168.10.11`

**Working colleague's computer:**
- IPv4 address: `192.168.10.65`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.10.1`
- Same DHCP and DNS servers.

The key difference was the missing default gateway on the affected computer.

### Step 2 – Review routing information

Command:

`route print`

The IPv4 routing table can be used to identify the default route:

`0.0.0.0  0.0.0.0  <gateway>`

The default route tells Windows where to send traffic when no more specific route exists.

A missing default route is consistent with the missing gateway shown in `ipconfig /all`.

## 4. Findings

The affected computer had a valid IP address and subnet mask but no default gateway.

Devices on the same subnet may still communicate directly without a default gateway.

However, communication with destinations outside the local subnet normally requires a default gateway.

## 5. Resolution / Escalation

**Decision:** Escalated to the Network Team.

The missing gateway could be related to DHCP configuration or another network configuration issue.

No manual gateway changes were made without authorisation.

## 6. Key Learning Points

- The default gateway provides a route to other networks.
- Devices on the same subnet can communicate without using the default gateway.
- `ipconfig /all` helps identify missing network configuration.
- `route print` displays the Windows routing table.
- The default IPv4 route is represented by `0.0.0.0`.
- Comparing an affected computer with a working computer can quickly reveal configuration differences.
