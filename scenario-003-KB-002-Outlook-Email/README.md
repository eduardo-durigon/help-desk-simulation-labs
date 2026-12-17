KB-002 – Outlook / Email Troubleshooting

Overview
This knowledge base contains seven realistic Tier 1 Help Desk simulations focused on Microsoft Outlook and business email troubleshooting.

The scenarios are designed to practise structured investigation, clear communication with end users, appropriate use of diagnostic tools, verification, documentation, and escalation.

The simulations use a typical Windows 11 and Microsoft 365 business environment. Outlook is the email client; Exchange Online provides the underlying mailbox and email service in the scenarios unless otherwise stated.

Learning Objectives
By completing these scenarios, I practised how to:
- Identify whether an email issue is limited to the Outlook desktop client or affects the mailbox/service.
- Compare Outlook desktop with Outlook on the web.
- Investigate sending, receiving, authentication, attachments, search, application crashes, and messages moved out of the Inbox.
- Use built-in Windows and Outlook troubleshooting tools.
- Interpret diagnostic findings without treating correlation as proof of causation.
- Protect user data and follow authorization and company procedures.
- Verify a resolution and decide when to monitor, escalate, or close a ticket.
- 
Lab Structure
Stage	Format	Scenarios
Stage 1	Guided	HD-008, HD-009, HD-010
Stage 2	Independent	HD-011, HD-012
Stage 3	No Cheat Sheet	HD-013, HD-014

Scenarios
Ticket	Scenario	Outcome
[HD-008](HD-008-Outlook-Email-Issue.md)	Outlook emails stuck in Outbox	Resolved – Work Offline was enabled
[HD-009](HD-009-Outlook-Not-Receiving-Emails.md)	Outlook not receiving emails	Resolved – mailbox storage quota reached
[HD-010](HD-010-Outlook-Repeated-Password-Prompts.md)	Outlook repeatedly asks for password	Resolved – relevant saved Office credential cleared and user reauthenticated
[HD-011](HD-011-Outlook-Attachments-Not-Sending.md)	Outlook attachments not sending	Diagnosed – desktop Outlook issue; repair/escalation recommended
[HD-012](HD-012-Outlook-Search-Not-Working.md)	Outlook search not working	Resolved – Windows Search index rebuilt
[HD-013](HD-013-Outlook-Crashes-When-Opening.md)	Outlook crashes during startup	Resolved – SFC repaired system files; Outlook then worked
[HD-014](HD-014-Outlook-Emails-Disappearing.md)	Emails disappearing from Inbox	Likely cause identified – accidental actions in Apple Mail; final monitoring pending

Key Troubleshooting Principles
1. Compare Outlook desktop with Outlook on the web
This is a useful early isolation step.
- If Outlook on the web works but desktop Outlook does not, focus on the local Outlook profile, installation, add-ins, cached credentials, indexing, or Windows environment.
- If both clients show the same issue, investigate the mailbox, account, service, rules, or another connected device.
This comparison helps narrow the scope; it does not by itself identify the root cause.
2. Investigate before making changes
Collect symptoms, scope, timing, error messages, recent changes, and examples. Use diagnostic results to build and test hypotheses instead of jumping to a fix.
3. Protect user data and credentials
- Do not delete emails, attachments, or mailbox content without user authorization and in accordance with retention policies.
- Do not ask users to share passwords or MFA codes.
- Follow company procedures before clearing saved credentials, repairing Office, changing settings, or modifying accounts.
- Do not restore quarantined files or allow detected applications without an approved security process.
4. Verify the outcome
A change is not a confirmed resolution until the user can complete the affected task. Test the relevant function, confirm the user's experience, and monitor when appropriate.
5. Escalate with useful evidence
When Tier 1 permissions or procedures prevent further action, document what was tested, the results, the likely scope, and the next recommended action. Escalation should include investigation, not just a statement that the issue persists.

Tools and Features Practised
- Outlook desktop and Outlook on the web
- Outlook Send / Receive and Work Offline
- Outlook rules and mailbox folders
- Microsoft 365 mailbox storage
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
- Windows System File Checker (sfc /scannow)
- Apple Mail connected to a Microsoft Exchange account
  
Important Notes
- These are simulated support tickets created for learning and portfolio purposes. They do not represent access to a real company's tenant or user devices.
- Ticket details and user names are fictional.
- The scenarios demonstrate investigation and decision-making, not a universal procedure for every organization. Always follow the organization's policies, change controls, and escalation paths.
- Some outcomes are probable diagnoses rather than proven root causes. The documentation distinguishes confirmed results from assumptions and remaining verification.
Final Reflection
This collection strengthened my ability to troubleshoot Outlook systematically instead of treating every email issue as an Outlook application problem.

A key lesson was to establish whether a fault belongs to the desktop client, the Windows environment, the mailbox, or another connected device. I also practised interpreting logs and diagnostic results, respecting user data, and continuing an investigation far enough to provide a useful escalation when a repair is outside Tier 1 scope.

The most important habit reinforced throughout the lab was to verify each conclusion with evidence and confirm the user's issue is actually resolved.
