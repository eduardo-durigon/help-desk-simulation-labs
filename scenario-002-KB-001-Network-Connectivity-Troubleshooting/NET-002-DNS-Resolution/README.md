# NET-002 – DNS Resolution Problem

**Category:** Network Connectivity  
**Level:** Tier 1 Help Desk  
**Scenario type:** Guided troubleshooting  
**Priority:** Medium  
**Status:** Escalated

## 1. Scenario Overview

A user reported being unable to access external websites using their domain names. Internal resources continued to work, and a colleague could access websites normally.

The objective was to investigate whether DNS name resolution was causing the problem.

## 2. Initial Symptoms

- External websites failed when accessed by hostname.
- Internal resources and shared folders were accessible.
- A colleague's computer worked normally.
- The issue persisted after basic troubleshooting.

## 3. Troubleshooting Performed

### Step 1 – Compare network configuration

Command:

`ipconfig /all`

The affected computer had a valid IP configuration, including:
- IPv4 address.
- Default gateway.
- DHCP server.
- Two configured internal DNS servers.

The configuration appeared normal.

### Step 2 – Test DNS server connectivity

The user tested connectivity to both DNS server IP addresses using `ping`.

Both DNS servers responded successfully.

This confirmed ICMP connectivity but did not prove that their DNS services were functioning correctly.

### Step 3 – Test external connectivity by IP

A public IP address was tested directly in the browser.

The page loaded successfully, while accessing the same type of resource by hostname failed.

This suggested that general external connectivity was available, but name resolution could be involved.

### Step 4 – Test DNS resolution

Commands:

`nslookup google.com 192.168.10.10`

`nslookup google.com 192.168.10.11`

Both DNS queries timed out.

## 4. Findings

The computer had valid IP configuration and could successfully ping both DNS servers.

However, DNS queries to both configured servers timed out.

This indicated a possible DNS service, filtering or network communication issue.

Successful ping responses did not establish that DNS traffic was working.

## 5. Resolution / Escalation

**Decision:** Escalated to the Network Team.

The issue appeared to involve DNS communication or infrastructure beyond Tier 1 permissions.

No DNS settings were changed, and public DNS servers were not configured as a workaround.

## 6. Key Learning Points

- DNS translates hostnames into IP addresses.
- A successful ping to a DNS server does not prove that DNS queries work.
- `nslookup` tests DNS name resolution.
- DNS commonly uses UDP port 53 and can also use TCP port 53.
- Testing each configured DNS server separately helps isolate possible problems.
- Do not replace company DNS settings with public DNS without authorisation.
