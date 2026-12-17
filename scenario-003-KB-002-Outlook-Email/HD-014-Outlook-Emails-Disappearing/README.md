HD-014 – Outlook Emails Disappearing from Inbox
Category: Outlook / Email
Level: Tier 1 Help Desk
Scenario type: No cheat sheet
Priority: Medium
Status: Likely cause identified – verification pending
1. Scenario Overview
A user reported that emails were disappearing from the Inbox. The messages had previously been visible but could no longer be found in their original location.

The objective was to determine whether messages were being moved or deleted by Outlook rules, another connected device or user actions.
2. Initial Symptoms
- Emails had been disappearing from the Inbox over approximately one week.
- The user could no longer find some messages in the Inbox.
- No recent changes were initially reported.
- The issue was visible in both desktop Outlook and Outlook on the web.
3. Troubleshooting Performed
Step 1 – Establish the scope
The user confirmed that the missing messages appeared to be absent from both desktop Outlook and Outlook on the web.

Because both interfaces showed the same mailbox state, the issue was unlikely to be limited to the local Outlook application.
Step 2 – Check Deleted Items and Archive
The user checked the mailbox folders.
- Two missing emails were found in Deleted Items.
- Another missing email was found in Archive.
This showed that at least some messages had been moved rather than permanently lost.
Step 3 – Review Outlook rules
The user opened:

Outlook on the web → Settings → Mail → Rules

Three rules were present:
- Move Finance department emails to the Finance folder.
- Move newsletters to the Newsletters folder.
- Delete emails marked as spam.
The user recognized all three rules and confirmed that they were expected.
Step 4 – Ask about other devices and mail applications
The user confirmed that they also accessed the work mailbox from an iPhone using Apple Mail.

The iPhone account was configured as Microsoft Exchange. No separate mail rules were visible in the iPhone Mail settings.
Step 5 – Investigate mobile mail actions
The user explained that they sometimes swiped messages in Apple Mail to clean up the Inbox.

The missing messages in Deleted Items were compared with the user's recollection. The user recognized two of them as messages they had swiped away. The archived message may also have been moved accidentally through a swipe action.
Step 6 – Discuss preventive settings
The user was shown where to review swipe actions on the iPhone:

Settings → Apps → Mail → Swipe Options

The user agreed to review and change the settings to reduce accidental message movement.

The settings change and subsequent monitoring were not confirmed during the scenario.
4. Findings
The missing messages were visible in Deleted Items and Archive rather than being permanently unavailable.

The user confirmed that some messages had been moved through swipe actions in Apple Mail. Because the iPhone account used Microsoft Exchange, mailbox actions made through the mobile app synchronized with the mailbox and were reflected in Outlook.

The evidence suggested that accidental mobile swipe actions were the likely cause for at least some of the missing messages. The cause of every missing email was not conclusively established.
5. Resolution / Escalation
Decision: Likely cause identified; final verification pending.

The user was shown how to review Apple Mail swipe settings and agreed to adjust them. The settings change was not confirmed, and the issue had not yet been monitored after the proposed change.

Before closing the ticket, support should confirm the new settings, verify that new messages remain in the expected folders and check whether the problem recurs.
6. Key Learning Points
- If desktop Outlook and Outlook on the web show the same mailbox state, investigate the mailbox rather than only the local application.
- Check Deleted Items and Archive before assuming messages are lost.
- Review mailbox rules and confirm whether the user recognizes them.
- Ask about other devices and mail applications connected to the mailbox.
- Actions performed through a mobile Exchange mail app can synchronize with Outlook.
- Ask for specific examples of missing messages and compare them with the user's actions.
- Do not move or restore messages without the user's permission.
- Verify preventive changes and monitor the issue before closing the ticket.
