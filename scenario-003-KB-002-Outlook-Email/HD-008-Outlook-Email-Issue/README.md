HD-008 – Outlook Email Issue
Category: Outlook / Email
Level: Tier 1 Help Desk
Scenario type: Guided troubleshooting
Priority: Medium
Status: Resolved
1. Scenario Overview
A user reported that Outlook could receive emails but could not send them. Several messages remained in the Outbox.

The objective was to determine whether the issue affected the mailbox or the desktop Outlook application and restore normal sending.
2. Initial Symptoms
- User could receive emails but could not send them.
- Several messages were stuck in the Outbox.
- Multiple recipients were affected.
- No recent changes were reported.
- Restarting Outlook did not resolve the issue.
3. Troubleshooting Performed
Step 1 – Gather information
The user was asked when the issue started, whether anything had changed, and whether they were using desktop Outlook.

The issue appeared to affect sending rather than receiving.
Step 2 – Compare desktop Outlook with Outlook on the web
The user signed in to Outlook on the web and sent a test email.
- Outlook on the web sent the test successfully.
- Desktop Outlook still had messages stuck in the Outbox.
This indicated that the mailbox and mail service were likely working, while the issue was isolated to desktop Outlook.
Step 3 – Check Outlook connection status
The desktop Outlook status bar showed Working Offline.
Step 4 – Disable Work Offline
The user selected:

Send / Receive → Work Offline

The status changed to Connected to Microsoft Exchange, and the queued message was sent.
4. Findings
Desktop Outlook had been placed in Work Offline mode. While this mode was enabled, Outlook was disconnected from the mail server and could not send queued messages.

The exact reason Work Offline had been enabled was not established.
5. Resolution / Escalation
Decision: Resolved by Tier 1 Help Desk.

Work Offline was disabled. The user confirmed that the queued messages left the Outbox and that a new test email could be sent.

No escalation was required.
6. Key Learning Points
- Compare desktop Outlook with Outlook on the web to help isolate client-side problems.
- Work Offline disconnects desktop Outlook from the mail server.
- Messages may remain queued in the Outbox while Outlook is offline.
- Check the Outlook status bar before investigating more complex causes.
- Verify sending with a new test message after applying a fix.
