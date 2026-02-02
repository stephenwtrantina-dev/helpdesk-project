# RB-003: Account Lockout Triage (Tier 1)

## Goal
Identify common causes of repeated lockouts and either remediate or escalate with evidence.

## Symptoms
- Account repeatedly locks shortly after being unlocked/reset
- Multiple failed password attempts

## Checks
1. **Ask user**
   - Are they signed in on multiple devices? (PC, laptop, phone)
   - Any mapped drives / scheduled tasks / old VPN credentials?
   - Recently changed password?

2. **Most common causes**
   - Phone email app still using old password
   - Old password saved in Windows Credential Manager
   - Mapped network drive reconnecting with old creds
   - VPN client saved credentials
   - RDP saved credentials / Remote Desktop Manager
   - Scheduled task or service running under the user account

3. **Tier 1 Remediation**
   - Update password on phone mail app
   - Clear saved credentials:
     - Windows Credential Manager -> Windows Credentials -> remove stale entries
   - Disconnect/reconnect mapped drives and re-enter credentials
   - Update VPN saved credentials
   - Log out everywhere (if applicable policy/tools exist)

4. **Evidence to capture**
   - Timestamp of lockouts
   - Affected device(s)
   - Error messages
   - Any relevant logs/screenshot notes (no sensitive info)

## Escalation Criteria (Tier 2)
- Lockout persists after clearing likely stale credentials
- Lockout source appears to be a server/service you can’t access
- Suspected malicious attempts (unusual patterns, many attempts, unknown device)

## Completion Criteria
- Root cause identified or a clean escalation package created