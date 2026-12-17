KB-002: Outlook / Email Troubleshooting
Tier 1 Help Desk – Practical Troubleshooting Labs
Overview
This collection contains seven simulated Tier 1 Help Desk scenarios focused on diagnosing and troubleshooting Microsoft Outlook and business email issues in a Windows environment.

Each scenario is based on a realistic support ticket. The objective is to practise gathering information, performing diagnostic tests, interpreting results, identifying potential causes, documenting findings, and deciding when to escalate an issue.

The simulations follow a practical troubleshooting approach, with an emphasis on understanding the reasoning behind each diagnostic step rather than simply following instructions. The scenarios use a typical Windows 11 and Microsoft 365 business environment, with Outlook as the email client and Exchange Online providing the mailbox service.
Learning Objectives
- Distinguish issues affecting the Outlook desktop application from issues affecting the mailbox or email service.
- Troubleshoot common sending, receiving, authentication, attachment, and search problems.
- Investigate Outlook application crashes and messages disappearing from the Inbox.
- Compare Outlook desktop with Outlook on the web to help isolate problems.
- Use built-in Outlook and Windows diagnostic tools.
- Understand how mailbox rules and other connected devices can affect email.
- Recognise the limits of Tier 1 support and when escalation is required.
- Document troubleshooting steps, findings, and outcomes clearly.
Lab Scenarios
Lab	Scenario	Main Topics
HD-008	Outlook Emails Stuck in Outbox	Work Offline, Exchange connectivity, verification
HD-009	Outlook Not Receiving Emails	Mailbox storage quota, delivery, retention policies
HD-010	Outlook Repeatedly Asking for Password	Windows Credential Manager, saved credentials, MFA
HD-011	Outlook Attachments Not Sending	Outlook on the web, Safe Mode, profiles, Office repair
HD-012	Outlook Search Not Working	Search scope, Windows Search, indexing
HD-013	Outlook Crashes When Opening	Event Viewer, application errors, Safe Mode, SFC
HD-014	Outlook Emails Disappearing from Inbox	Deleted Items, Archive, mailbox rules, mobile mail apps
Tools and Features Practised
- Outlook desktop and Outlook on the web
- Outlook Send / Receive and Work Offline
- Outlook rules and mailbox folders
- Microsoft 365 mailbox storage settings
- Windows Credential Manager
- Outlook Safe Mode (outlook.exe /safe)
- Outlook profile creation
- Outlook Search and Indexing Status
- Control Panel – Indexing Options
- Windows Search service (services.msc)
- Windows Update history
- Windows Security – Protection history
- Event Viewer – Windows Logs / Application
- Microsoft 365 Quick Repair
- System File Checker (sfc /scannow)
- Apple Mail connected to a Microsoft Exchange account
Troubleshooting Methodology
The scenarios follow a structured troubleshooting process:
1. Identify the problem and gather information from the user.
2. Establish the scope and compare Outlook desktop with Outlook on the web.
3. Check account, mailbox, application, and Windows-related conditions as appropriate.
4. Perform targeted diagnostic tests.
5. Interpret results and identify possible causes without treating correlation as proof.
6. Apply an authorised fix or escalate when necessary.
7. Verify the outcome, document findings, and monitor when appropriate.
Tier 1 Support Principles
Throughout these labs, particular attention is given to:
- Making one change at a time and testing the result.
- Avoiding unauthorised account, application, or system changes.
- Protecting user data and following mailbox retention policies.
- Never requesting or handling a user's password or MFA code.
- Distinguishing symptoms, probable causes, and confirmed root causes.
- Recording diagnostic results accurately.
- Escalating issues that require higher permissions or specialist investigation, with useful evidence and recommended next steps.
- Verifying that the user can successfully perform the affected task before closing a ticket.
Disclaimer
These are educational simulations created for practical learning and portfolio development. The scenarios and ticket details are fictional and do not represent actual company incidents. Procedures may vary between organisations; always follow the applicable company policies, security requirements, and escalation processes.
