# KB-002: Outlook / Email Troubleshooting

**Tier 1 Help Desk – Practical Troubleshooting Labs**

## Overview

This collection contains seven simulated Tier 1 Help Desk scenarios focused on diagnosing and troubleshooting common Microsoft Outlook and email issues in a Windows environment.

Each scenario is based on a realistic support ticket. The objective is to practise gathering information, performing diagnostic tests, interpreting results, identifying potential causes, documenting findings, and deciding when to escalate an issue.

The simulations follow a practical troubleshooting approach, with an emphasis on understanding the reasoning behind each diagnostic step rather than simply following instructions.

## Learning Objectives

- Troubleshoot common Outlook and email-related problems.
- Understand the relationship between Outlook, Exchange Online and Outlook on the web.
- Investigate email delivery, mailbox storage and authentication issues.
- Diagnose Outlook application problems, including crashes and search failures.
- Use Windows diagnostic tools to investigate application-related issues.
- Understand how connected devices and mail applications interact with Exchange mailboxes.
- Recognise the limits of Tier 1 support and when escalation is required.
- Document troubleshooting steps and findings clearly.

## Lab Scenarios

| Lab | Scenario | Main Topics |
| --- | --- | --- |
| HD-008 | Outlook Email Issue | Work Offline, Exchange connectivity |
| HD-009 | Outlook Not Receiving Emails | Mailbox storage, quotas, email delivery |
| HD-010 | Outlook Repeated Password Prompts | Credential Manager, authentication, MFA |
| HD-011 | Outlook Attachments Not Sending | Outlook on the web, Safe Mode, profiles, Office Repair |
| HD-012 | Outlook Search Not Working | Search scope, Windows Search, indexing |
| HD-013 | Outlook Crashes When Opening | Event Viewer, application errors, SFC |
| HD-014 | Outlook Emails Disappearing | Mailbox rules, Archive, Deleted Items, mobile mail apps |

## Tools and Commands Practised

- Microsoft Outlook desktop application
- Outlook on the web
- Microsoft Exchange Online
- Windows Credential Manager
- Outlook Safe Mode (`outlook.exe /safe`)
- Outlook profile management
- Windows Update History
- Windows Security – Protection History
- Windows Event Viewer
- Windows Services (`services.msc`)
- Control Panel – Indexing Options
- Microsoft 365 Quick Repair
- Windows System File Checker (`sfc /scannow`)
- iOS Mail settings and swipe options

## Troubleshooting Methodology

The scenarios follow a structured troubleshooting process:

1. Identify the problem and gather information.
2. Establish the scope and compare Outlook desktop with Outlook on the web.
3. Determine whether the issue is related to the application, mailbox or account.
4. Perform targeted diagnostic tests.
5. Interpret results and identify possible causes.
6. Apply an authorised fix or escalate when necessary.
7. Verify the outcome and document the resolution.

## Tier 1 Support Principles

Throughout these labs, particular attention is given to:

- Making one change at a time.
- Using Outlook on the web to help isolate desktop application issues.
- Avoiding unauthorised changes to user accounts, credentials or mailbox data.
- Protecting company emails and user information.
- Distinguishing symptoms from confirmed root causes.
- Recording diagnostic results accurately.
- Understanding when an issue requires administrator permissions or specialist investigation.
- Verifying that the issue is resolved before closing a ticket.

## Disclaimer

These are educational simulations created for practical learning and portfolio development. The scenarios are fictional and do not represent actual company incidents.
