HD-010 – Outlook Keeps Asking for Password
Category: Outlook / Email
Level: Tier 1 Help Desk
Scenario type: Guided troubleshooting
Priority: Medium
Status: Resolved
1. Scenario Overview
A user reported that desktop Outlook repeatedly prompted for their password, even though they could still access their mailbox and use email.

The objective was to determine whether the issue affected the account itself or the local Outlook authentication state.
2. Initial Symptoms
- Outlook repeatedly displayed password prompts.
- The user could still read, send and receive emails.
- The issue began the previous afternoon.
- The user had not changed their password.
- Restarting the computer did not resolve the issue.
3. Troubleshooting Performed
Step 1 – Compare desktop Outlook with Outlook on the web
The user signed in to Outlook on the web.
- Outlook on the web worked normally.
- The repeated prompts occurred in desktop Outlook.
This suggested a problem with the desktop application's authentication rather than an incorrect account password.
Step 2 – Inspect Windows Credential Manager
Outlook was closed, and the user opened:

Control Panel → Credential Manager → Windows Credentials

Relevant Microsoft Office authentication entries were present.

No credentials were removed until the applicable company procedure and authorization had been checked.
Step 3 – Clear the relevant saved Office credential
Under the simulation's authorized procedure, the relevant saved Microsoft Office credential was removed.

This did not change the user's account password.
Step 4 – Reauthenticate and verify
The user reopened Outlook, entered their existing password and completed the required Microsoft Authenticator multi-factor authentication.

Outlook connected successfully and remained usable without another password prompt during the verification period.
4. Findings
The issue was consistent with a stale or corrupted saved Microsoft Office authentication credential.

Clearing the relevant saved credential and signing in again resolved the repeated prompts. The exact underlying cause of the credential problem was not independently established.
5. Resolution / Escalation
Decision: Resolved under the authorized troubleshooting procedure.

The relevant saved Office credential was cleared, and the user authenticated again using their existing password and MFA.

No escalation was required.
6. Key Learning Points
- Compare desktop Outlook with Outlook on the web when investigating repeated password prompts.
- Windows Credential Manager stores saved credentials used by applications.
- Follow company procedures before removing saved credentials.
- Clearing a saved credential does not change the user's account password.
- The user may need to authenticate again, including MFA.
- Removing Office credentials can affect other Microsoft 365 applications, such as Teams or OneDrive; consider the impact before proceeding.
