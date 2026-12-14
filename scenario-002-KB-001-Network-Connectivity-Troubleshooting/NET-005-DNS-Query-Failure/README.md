# NET-005 – DNS Query Failure

**Category:** Network Connectivity  
**Level:** Tier 1 Help Desk  
**Scenario type:** Independent troubleshooting  
**Priority:** Medium  
**Status:** Escalated

## 1. Scenario Overview

A user reported intermittent access to websites and an internal accounting application.

Some websites loaded successfully while others failed. A colleague's computer was working normally.

The objective was to investigate DNS resolution and identify why the affected computer could not successfully query one of its configured DNS servers.

## 2. Initial Symptoms

- Some websites loaded while others failed.
- Accounting application connectivity was intermittent.
- Restarting did not resolve the issue.
- The computer used an Ethernet connection.
- Colleagues were not experiencing the same issue.

## 3. Troubleshooting Performed

### Step 1 – Compare IP configuration

Command:

`ipconfig /all`

**Rachel's computer:**
- IPv4 address: `192.168.20.45`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.20.1`
- DHCP server: `192.168.20.10`
- DNS servers: `192.168.20.10`, `192.168.20.11`

**James's computer:**
- IPv4 address: `192.168.20.52`
- Same gateway, DHCP and DNS servers.

Both computers had similar network configurations.

### Step 2 – Test physical connectivity

The Ethernet cable was reconnected and replaced with a known-good cable.

The issue continued.

Device Manager showed no warning on the Intel Ethernet adapter.

### Step 3 – Test DNS server connectivity

Both DNS servers responded successfully to ping from Rachel's computer and James's computer.

This confirmed ICMP connectivity but did not establish that DNS queries were working.

### Step 4 – Test DNS resolution individually

Commands:

`nslookup google.com 192.168.20.10`

Rachel's computer successfully resolved the hostname.

`nslookup google.com 192.168.20.11`

Rachel's computer timed out.

James's computer successfully queried DNS server `192.168.20.11`.

### Step 5 – Check routing and DNS cache

Command:

`route print`

The routing table contained a default route through `192.168.20.1`.

Command:

`ipconfig /flushdns`

The DNS cache was cleared, but the query to `192.168.20.11` continued to time out.

### Step 6 – Inspect Windows Firewall rules

Commands:

`Get-NetFirewallProfile | Format-Table Name, Enabled, DefaultOutboundAction`

`Get-NetFirewallRule -Enabled True -Action Block`

The firewall profiles were enabled.

Two enabled outbound blocking rules were identified:
- `Block_DNS_UDP_Out`
- `Block_Legacy_App`

The DNS-related rule was a possible explanation for the failed query, but its actual effect was not confirmed.

## 4. Findings

Rachel could successfully query DNS server `192.168.20.10`, but queries to `192.168.20.11` timed out.

James could successfully query both servers.

An outbound firewall rule named `Block_DNS_UDP_Out` was identified.

The evidence suggested a possible client-specific firewall or security policy issue. The exact cause was not confirmed.

## 5. Resolution / Escalation

**Decision:** Escalated to the Network/Security Team.

Firewall rules were not disabled or modified.

The team was provided with the DNS query results, comparison with the working computer and the relevant firewall rule information.

## 6. Key Learning Points

- Test each DNS server individually using `nslookup`.
- Ping success does not prove DNS service availability.
- `ipconfig /flushdns` clears the local DNS cache, not DNS server records.
- `route print` helps investigate routing configuration.
- Windows Firewall rules can affect specific network traffic.
- Never disable company firewall rules without authorisation.
- A suspected firewall rule is evidence for investigation, not automatic proof of root cause.
