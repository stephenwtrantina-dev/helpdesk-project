# RB-002: MFA Re-enrollment (New Phone / Authenticator Issues)

## Common Scenarios
- User replaced phone and cannot approve MFA
- Authenticator codes fail due to time drift
- MFA app not configured after reinstall

## Steps (General)
1. **Verify identity**
   - Document method

2. **Confirm what changed**
   - New phone number?
   - New device?
   - App reinstalled?
   - Traveling / time zone changes?

3. **Quick fixes**
   - Ensure device time is set to automatic + correct time zone
   - Reopen Authenticator and retry
   - Confirm correct account is selected in the MFA prompt

4. **Re-enroll workflow (admin action may vary by org)**
   - Reset MFA methods (if allowed)
   - Remove old device method
   - Require re-registration
   - Provide user steps:
     - Sign in to the MFA setup page per org instructions
     - Add account in Authenticator
     - Complete verification prompt

5. **Validation**
   - Trigger a test sign-in and confirm MFA prompt works
   - Confirm user can access target app (email/VPN/etc.)

## Escalate If
- “MFA number matching” policy failures you can’t change
- Conditional Access blocks
- Device compliance required
- User repeatedly cannot register (policy-related errors)

## Completion Criteria
- MFA works for at least one successful authentication attempt
- Ticket notes include: what changed, what reset, and how user re-registered