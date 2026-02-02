# RB-001: Password Reset and Account Unlock (Tier 1)

## Goal
Restore user access quickly and securely by unlocking the account and resetting the password.

## Preconditions
- Ticket created and assigned
- Identity verified per policy
- Confirm user impact and urgency

## Steps
1. **Verify user identity**
   - Follow company policy (employee ID, manager confirmation, callback to known number, etc.)
   - Document verification method in ticket

2. **Check account status in ADUC**
   - Find user -> open properties
   - Confirm:
     - Account is enabled
     - Account is locked (if applicable)
     - Password expiry/age

3. **Unlock account (if locked)**
   - In ADUC: user properties -> Account tab -> check “Unlock account”
   - Apply changes

4. **Reset password**
   - Right-click user -> Reset Password
   - Set temporary password
   - Check “User must change password at next logon” (recommended)

5. **Validation**
   - Ask user to sign in to a known endpoint (Windows login, O365, VPN—whatever matches the issue)
   - Confirm successful sign-in
   - If login fails, capture error message and move to RB-003 lockout triage or escalate

6. **Prevention tips (quick)**
   - Update saved credentials (phone mail app, VPN client, mapped drive, Outlook, mobile device)
   - If lockout repeats, proceed to RB-003

## Completion Criteria
- User successfully authenticates
- Ticket contains: symptoms, actions taken, validation, and prevention notes