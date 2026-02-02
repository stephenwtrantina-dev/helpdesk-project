# INC-1002 — MFA Failure After New Phone (Re-enroll Completed)

## Summary
User reports MFA prompts failing after switching to a new phone. Cannot access email portal due to MFA.

## User / Contact
- User: asmith (Accounting)
- Contact: Teams call + phone backup

## Impact
- User blocked from email and internal apps requiring MFA

## Identity Verification
- Verified via Teams video + manager confirmation (per policy)

## Triage Notes
- User replaced phone and reinstalled Authenticator
- Device time settings were manual and incorrect time zone

## Actions Taken
1. Had user set phone Date & Time to automatic and correct time zone.
2. Retested sign-in; MFA still failed due to old device method being primary.
3. Initiated MFA re-enrollment workflow (org process):
   - Removed old Authenticator method
   - Required user to re-register MFA methods
4. Walked user through adding account back into Authenticator and completing verification.

## Validation
- Successful sign-in completed with MFA approval.
- Confirmed access to email portal and one additional internal app.

## Root Cause
Old MFA method tied to previous device + phone time misconfiguration contributed to failed verification.

## Prevention / User Education
- Keep phone time on automatic
- If replacing phones, plan MFA migration prior to wiping old device if possible
- Contact help desk immediately if locked out rather than repeated attempts

## Resolution Code
- Resolved — MFA restored (re-enroll + time sync correction)