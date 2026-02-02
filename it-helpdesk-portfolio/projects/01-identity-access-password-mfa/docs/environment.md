# Environment

This project can be completed in either:
1) A homelab Windows Server domain, or
2) A conceptual environment (documentation-only)

## Example Homelab Setup (Optional)
- 1x Domain Controller: Windows Server 2019/2022
- 1x Client VM: Windows 10/11 joined to domain
- DNS via DC
- (Optional) MFA via Microsoft Entra ID (if you have access), otherwise simulate the workflow steps

## Accounts
- Test user: `jdoe`
- Test admin/helpdesk: `helpdesk-admin`

## Logging
- Domain Controller:
  - Security logs for authentication events
  - Lockout events (if configured)
- Client:
  - Credential Manager / saved credentials
  - VPN/RDP apps that can cause repeated lockouts