# Tier 1 Help Desk Project: Password Reset + MFA Re-enroll + Account Unlock

This repo is a completed Tier 1 incident-response project that documents common identity and access tickets:
- Password reset + account unlock (AD)
- MFA re-enrollment (new phone / authenticator issues)
- Lockout triage (why the account keeps locking)

## Skills Demonstrated
- Ticket intake, identity verification, and documentation
- Active Directory Users & Computers (ADUC): unlock, reset, force password change
- MFA troubleshooting workflow (re-enroll, time sync, device migration)
- Root-cause thinking and prevention recommendations
- Clear runbooks and repeatable steps

## Repo Map
- `runbooks/` – step-by-step procedures used to resolve incidents
- `tickets/` – two completed incidents with full write-ups
- `evidence/` – notes and (optional) screenshots per incident
- `docs/` – lab assumptions, environment, glossary
- `templates/` – ticket + KB templates

## How to Use This Repo
1. Read the runbooks first (`runbooks/`).
2. Review the completed tickets (`tickets/INC-1001...` and `tickets/INC-1002...`).
3. Recreate the scenario in your homelab (optional) and add your own screenshots to `evidence/`.
4. Use the templates to create new Tier 1 practice tickets.

## Tools (Typical)
- Windows Server (AD DS) + ADUC
- Event Viewer
- (Optional) Microsoft Entra ID / Azure AD portal for MFA workflows
- Client PC (Windows 10/11)

## Notes
This is written in a lab-safe way and avoids sensitive information.