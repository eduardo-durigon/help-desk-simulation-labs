HD-009 – Outlook Not Receiving Emails
Category: Outlook / Email
Level: Tier 1 Help Desk
Scenario type: Guided troubleshooting
Priority: Medium
Status: Resolved
1. Scenario Overview
A user reported that Outlook could send emails but was not receiving new messages. The problem affected messages from all senders.

The objective was to determine whether the issue was related to the desktop application or the user's mailbox.
2. Initial Symptoms
- User could send emails successfully.
- No new emails were arriving.
- No messages were stuck in the Outbox.
- Older emails were still visible.
- The issue affected all senders.
3. Troubleshooting Performed
Step 1 – Compare desktop Outlook with Outlook on the web
The user signed in to Outlook on the web.
- New emails were not appearing in Outlook on the web either.
- Colleagues reported that their messages had been sent successfully.
- No delivery failure or bounce notification had been received.
Because both desktop Outlook and Outlook on the web showed the same issue, the problem was unlikely to be limited to the local Outlook application.
Step 2 – Check mailbox storage
The user checked mailbox storage in Outlook on the web.

Storage usage:
- Used: Approximately 49.9 GB
- Mailbox quota: 50 GB
The mailbox was effectively full.
Step 3 – Review safe options for freeing space
The user was advised to review unnecessary emails and large attachments.

Deletion was not performed without the user's permission. The company's retention requirements were also considered.
Step 4 – Free mailbox space and verify
With the manager's approval, the user removed unnecessary content and freed mailbox space.

New incoming messages began appearing.
4. Findings
The mailbox had reached its storage quota. A full mailbox can prevent new incoming messages from being delivered.

The issue affected both desktop Outlook and Outlook on the web, supporting a mailbox-level cause rather than a local application problem.
5. Resolution / Escalation
Decision: Resolved after the user freed mailbox space with approval.

The user confirmed that new messages were arriving. Senders were asked to resend any important messages that might not have been delivered while the mailbox was full.

No escalation was required for this incident. Further quota or retention-policy issues would need the Microsoft 365 administrator.
6. Key Learning Points
- Compare desktop Outlook with Outlook on the web to identify whether a problem is client-side or mailbox-level.
- A full mailbox can prevent incoming email delivery.
- Check mailbox storage usage against the assigned quota.
- Never delete user data without permission.
- Consider company retention policies before removing emails.
- Do not assume messages sent while a mailbox was full will automatically arrive later; ask senders to resend important messages.
