# INC-1001 — User Locked Out + Password Reset Completed

## Summary
User unable to sign into workstation and email. Error: "The referenced account is currently locked out."

## User / Contact
- User: jdoe (Sales)
- Contact: Phone call (callback to number on file)

## Impact
- User blocked from Windows sign-in and email access

## Identity Verification
- Verified via callback to known number + employee ID check (per policy)

## Initial Triage Questions + Answers
- Last successful login: Earlier same day
- Any password changes recently: Yes (yesterday)
- Signed in on multiple devices: Yes (work laptop + phone mail)

## Actions Taken
1. Opened ADUC and confirmed account lockout status.
2. Unlocked account.
3. Reset password to temporary value.
4. Set "User must change password at next logon".
5. Instructed user to sign in to workstation and update password immediately.
6. Guided user to update password in phone email app (old password likely causing lockout).

## Validation
- User successfully logged into workstation
- User successfully accessed email after updating password
- No lockout reoccurred during call (10+ minutes monitoring)

## Root Cause (Most Likely)
Stale password saved in phone email app repeatedly attempting authentication after password change.

## Prevention / Next Steps
- User advised to update saved credentials on all devices whenever password changes.
- If lockouts reoccur, use RB-003 to identify remaining stale credential sources (VPN, mapped drives, Credential Manager).

## Resolution Code
- Resolved — Access restored (unlock + reset + user education)