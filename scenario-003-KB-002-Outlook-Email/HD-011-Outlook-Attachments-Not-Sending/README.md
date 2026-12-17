HD-011 – Outlook Attachments Not Sending
Category: Outlook / Email
Level: Tier 1 Help Desk
Scenario type: Independent troubleshooting
Priority: Medium
Status: Escalated
1. Scenario Overview
A user reported that emails containing attachments remained in the desktop Outlook Outbox. Messages without attachments could be sent successfully.

The objective was to isolate the problem, investigate the desktop Outlook environment and determine an appropriate next step within Tier 1 permissions.
2. Initial Symptoms
- Emails with attachments remained in the Outbox.
- Emails without attachments sent successfully.
- A PowerPoint presentation of approximately 28 MB and a PDF of approximately 4 MB both failed.
- Outlook showed a progress indicator but no clear error.
- The user had successfully sent attachments the previous day.
3. Troubleshooting Performed
Step 1 – Test Outlook on the web
The user sent the same attachment through Outlook on the web.
- The attachment sent successfully.
- The recipient confirmed receipt.
This suggested that the mailbox and mail service could send the attachment, focusing the investigation on desktop Outlook.
Step 2 – Check connection status and attachment size
- Outlook showed Connected to Microsoft Exchange.
- A small JPG attachment of approximately 100 KB also failed from desktop Outlook.
The small attachment failure made a simple file-size limit less likely as the explanation.
Step 3 – Review recent changes and security events
The user reported recent Windows and Microsoft Defender updates.

Windows Update history showed:
- Windows 11 cumulative update KB5072033.
- Microsoft Defender security intelligence update KB2267602.
Windows Security Protection History also showed a quarantined detection:
- Threat: PUA:Win32/Presenoker
- Status: Quarantined
- Affected item: Browser-related application
- No direct connection to Outlook or the affected attachments was identified.
The timing was recorded as a possible correlation, not proof that either update or detection caused the issue.
Step 4 – Test Outlook in Safe Mode
Outlook was launched using:

outlook.exe /safe

Attachments still failed to send.

This made add-in interference less likely, although it did not completely rule it out.
Step 5 – Check Outlook sending errors
The Send/Receive Progress window was inspected.
- The Errors tab was empty.
- No specific sending error was displayed.
Step 6 – Test a new Outlook profile
A new Outlook profile was created and configured for the user.

Attachments still failed to send.

This made corruption limited to the original Outlook profile less likely.
4. Findings
Outlook on the web could send the same attachments, while desktop Outlook could not send even a small attachment.

The issue persisted in Safe Mode and with a new Outlook profile. Outlook showed a connected status, and no specific Send/Receive error was recorded.

The evidence pointed toward a problem with the local Office installation or desktop environment. The exact root cause was not confirmed.
5. Resolution / Escalation
Decision: Escalated for further investigation and authorized repair.

Microsoft 365 Quick Repair was identified as a reasonable next troubleshooting step, followed by Online Repair if necessary. These repairs were not performed during the scenario.

The findings were documented for the appropriate support team. No unauthorized repair or security changes were made.
6. Key Learning Points
- Test the same attachment through Outlook on the web to isolate desktop Outlook.
- Test a small attachment before assuming a file-size limit is responsible.
- Check Outlook's connection status.
- Safe Mode helps investigate add-in interference.
- A new Outlook profile helps determine whether the original profile is involved.
- Review security detections carefully; timing alone does not prove causation.
- Consider Office repair when evidence points to the local installation, but follow authorization procedures.
- Escalate when the next step requires permissions or repair actions outside Tier 1 scope.
