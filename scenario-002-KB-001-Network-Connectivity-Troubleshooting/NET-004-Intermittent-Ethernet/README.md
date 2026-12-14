# NET-004 – Intermittent Ethernet Disconnections

**Category:** Network Connectivity  
**Level:** Tier 1 Help Desk  
**Scenario type:** Independent troubleshooting  
**Priority:** Medium  
**Status:** Escalated

## 1. Scenario Overview

A user reported intermittent Ethernet disconnections. During these interruptions, internet access and shared network resources became unavailable.

A colleague's computer was working normally.

The objective was to investigate whether the issue was related to cabling, network configuration, the adapter, drivers or other hardware.

## 2. Initial Symptoms

- Ethernet connection disconnected intermittently.
- Internet and shared resources became unavailable during interruptions.
- Restarting did not resolve the issue.
- A Windows/Intel network driver update had been installed recently.
- The user first noticed the problem after the update.

## 3. Troubleshooting Performed

### Step 1 – Test the Ethernet cable

The original Ethernet cable was replaced with a known-good cable.

The issue continued, making the cable itself less likely to be the cause.

### Step 2 – Check IP configuration

Command:

`ipconfig /all`

The computer had normal network configuration:
- IPv4 address: `192.168.10.92`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.10.1`
- DHCP server: `192.168.10.10`
- DNS servers: `192.168.10.10`, `192.168.10.11`

### Step 3 – Check Device Manager

The Intel Ethernet adapter appeared normally in Device Manager.

No warning icon was displayed, and Windows reported that the device was working properly.

### Step 4 – Review Event Viewer

The System log contained relevant network adapter events:

- **e1dexpress Event ID 27:** Network link disconnected.
- **e1dexpress Event ID 32:** Network link established at 1 Gbps.

These events were consistent with the reported intermittent connection.

### Step 5 – Review driver and update history

The installed Intel network driver version was `12.19.2.50`.

Windows Update history showed that the driver had been installed on December 11.

The user reported that the connection had continued working on December 11 and 12, with the issue first noticed on December 13.

The recent driver update was a possible lead, but the evidence did not prove that it caused the disconnections.

## 4. Findings

- Replacing the Ethernet cable did not resolve the issue.
- IP configuration was normal.
- Device Manager showed no adapter warning.
- Event Viewer recorded repeated link disconnections and reconnections.
- A recent driver update was identified, but a direct causal relationship was not confirmed.

Possible causes included the network adapter, its driver, Ethernet port, wall outlet, switch port or power-management settings.

## 5. Resolution / Escalation

**Decision:** Escalated for further investigation.

The issue required additional hardware and network diagnostics.

The driver was not rolled back because this would require checking company procedures and obtaining appropriate authorisation.

No unauthorised driver or hardware changes were made.

## 6. Key Learning Points

- Replacing a cable with a known-good cable helps isolate cabling problems.
- Device Manager can identify visible adapter problems.
- Event Viewer helps identify repeated network link failures.
- Driver installation dates should be checked in Windows Update history, not inferred from the driver date alone.
- A recent update may be related to a problem without being its confirmed cause.
- Tier 1 does not need to prove every hardware fault before escalating it.
