# NET-006 – Internal Resource Resolution Problem

**Category:** Network Connectivity  
**Level:** Tier 1 Help Desk  
**Scenario type:** No cheat sheet  
**Priority:** Medium  
**Status:** Escalated

## 1. Scenario Overview

A user from the HR department reported being unable to access an internal shared folder and HR management application.

External internet access and Outlook continued working normally. A colleague could access both internal resources without problems.

The objective was to investigate internal network connectivity and DNS resolution.

## 2. Initial Symptoms

- HR shared folder unavailable.
- Internal HR application unavailable.
- External websites and Outlook working.
- Colleague's computer working normally.
- No known recent changes.

## 3. Troubleshooting Performed

### Step 1 – Compare IP configuration

Command:

`ipconfig /all`

**Michael's computer:**
- IPv4 address: `192.168.30.45`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.30.1`
- DHCP server: `192.168.30.10`
- DNS servers: `192.168.30.10`, `192.168.30.11`
- DNS suffix: `acme.local`

**Sarah's computer:**
- IPv4 address: `192.168.30.62`
- Same subnet mask, gateway, DHCP server, DNS servers and DNS suffix.

The configurations appeared normal.

### Step 2 – Test basic connectivity

Michael successfully pinged:
- Default gateway: `192.168.30.1`
- Sarah's computer: `192.168.30.62`

Basic local network connectivity was working.

### Step 3 – Test internal DNS resolution

Command:

`nslookup acme.local`

The internal domain resolved successfully to `192.168.30.10`.

However, this did not prove that individual internal hostnames could be resolved.

### Step 4 – Identify affected resources

The user provided the following resource paths:

Shared folder:

`\\HR-FS01\HR-Shared`

Internal application:

`http://hr-app01.acme.local`

### Step 5 – Test hostname resolution

Commands:

`nslookup HR-FS01`

`nslookup hr-app01.acme.local`

Both queries returned NXDOMAIN on Michael's computer.

Sarah successfully resolved both hostnames using DNS server `192.168.30.10`.

### Step 6 – Test the alternate DNS server

Commands:

`nslookup HR-FS01.acme.local 192.168.30.11`

`nslookup hr-app01.acme.local 192.168.30.11`

Both queries successfully resolved:

- `HR-FS01` → `192.168.30.50`
- `hr-app01` → `192.168.30.60`

The same records failed to resolve through DNS server `192.168.30.10` on Michael's computer.

## 4. Findings

Michael had normal IP configuration and basic network connectivity.

DNS server `192.168.30.10` returned NXDOMAIN for the internal hostnames on Michael's computer, while `192.168.30.11` successfully resolved them.

Sarah could resolve the same hostnames through DNS server `192.168.30.10`.

This suggested a possible DNS inconsistency, client-specific DNS behaviour or policy-related issue.

The exact root cause was not confirmed.

## 5. Resolution / Escalation

**Decision:** Escalated to the Network/Systems Team.

The issue required further investigation of internal DNS behaviour and server responses.

No DNS configuration changes were made.

## 6. Key Learning Points

- External internet access does not guarantee access to internal company resources.
- Resolving a domain name does not prove that individual host records exist.
- NXDOMAIN means the DNS server responded that the requested name does not exist.
- `nslookup hostname DNS-server-IP` allows testing a specific DNS server.
- Comparing results between working and affected computers helps identify inconsistencies.
- Different DNS responses should be investigated before changing client configuration.
