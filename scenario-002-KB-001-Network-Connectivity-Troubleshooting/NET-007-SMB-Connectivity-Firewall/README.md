# NET-007 – Sales Shared Folder Inaccessible

**Category:** Network Connectivity  
**Level:** Tier 1 Help Desk  
**Scenario type:** No cheat sheet  
**Priority:** Medium  
**Status:** Escalated

## 1. Scenario Overview

A Sales department user reported being unable to access the company's Sales shared folder.

Internet access and Outlook were working normally. A colleague sitting nearby could access the same shared folder.

The objective was to investigate network connectivity to the file server and identify a possible cause.

## 2. Initial Symptoms

- Sales shared folder unavailable.
- External websites and Outlook working.
- Computer connected through Ethernet.
- Restarting did not resolve the issue.
- Colleague could access the same shared folder.

Shared folder path:

`\\SALES-FS01\Sales-Shared`

## 3. Troubleshooting Performed

### Step 1 – Compare IP configuration

Command:

`ipconfig /all`

**David's computer:**
- IPv4 address: `192.168.40.35`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.40.1`
- DHCP server: `192.168.40.10`
- DNS servers: `192.168.40.10`, `192.168.40.11`
- DNS suffix: `acme.local`

**Sarah's computer:**
- IPv4 address: `192.168.40.42`
- Same subnet mask, gateway, DHCP server and DNS servers.

Both computers had similar network configurations.

### Step 2 – Test basic connectivity

Commands:

`ping 192.168.40.1`

`ping 192.168.40.42`

David successfully pinged both the default gateway and Sarah's computer.

This confirmed basic local network connectivity.

### Step 3 – Resolve the file server hostname

Commands:

`nslookup SALES-FS01 192.168.40.10`

`nslookup SALES-FS01 192.168.40.11`

Both DNS servers successfully resolved:

`SALES-FS01` → `192.168.40.50`

DNS resolution was working through both configured servers.

### Step 4 – Test file server connectivity

Command:

`ping 192.168.40.50`

David received four request timeouts.

Sarah successfully pinged the same server.

This showed a difference in connectivity between the affected and working computers, although ping failure alone could not establish that the server was unreachable.

### Step 5 – Test SMB connectivity

Command:

`Test-NetConnection 192.168.40.50 -Port 445`

**David's computer:**

`TcpTestSucceeded : False`

**Sarah's computer:**

`TcpTestSucceeded : True`

The test showed that David could not establish a TCP connection to port 445, while Sarah could.

TCP port 445 is commonly used by SMB for Windows file sharing.

### Step 6 – Inspect Windows Firewall profiles

Command:

`Get-NetFirewallProfile | Format-Table Name, Enabled, DefaultInboundAction, DefaultOutboundAction`

All three firewall profiles were enabled.

### Step 7 – Inspect enabled blocking rules

Command:

`Get-NetFirewallRule -Enabled True -Action Block`

Two enabled outbound blocking rules were identified:

- `Block_SMB_Out`
- `Block_Legacy_App`

The first rule was named **Block SMB Outbound Traffic**, with Direction set to Outbound, Action set to Block and Profile set to Domain.

This was a strong lead given the failed SMB connectivity test.

## 4. Findings

- IP configuration was normal.
- Basic local network connectivity worked.
- Both DNS servers resolved the file server correctly.
- David could not establish a TCP connection to port 445.
- Sarah could establish the same connection successfully.
- An enabled outbound firewall blocking rule named `Block_SMB_Out` was identified.

The firewall rule was a likely explanation for the issue, but its exact scope and effect were not independently confirmed.

## 5. Resolution / Escalation

**Decision:** Escalated to the Network/Security Team.

The team was provided with:
- IP configuration comparison.
- Successful gateway and colleague connectivity tests.
- DNS resolution results.
- Failed SMB connectivity test from David's computer.
- Successful SMB connectivity test from Sarah's computer.
- Details of the enabled outbound blocking rule.

No firewall rules were disabled or modified.

The Network/Security Team should verify the rule's intended scope and application to David's computer.

## 6. Key Learning Points

- DNS resolution does not guarantee that a server is reachable.
- Ping tests ICMP connectivity, not SMB availability.
- `Test-NetConnection` can test whether a specific TCP port is reachable.
- SMB file sharing commonly uses TCP port 445.
- Windows Firewall can block specific outbound traffic.
- An enabled blocking rule is a lead to investigate, not automatic proof of the root cause.
- Tier 1 should not modify company firewall policies without authorisation.
