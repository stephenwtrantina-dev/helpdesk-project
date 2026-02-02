# Runbook: DNS Troubleshooting

## Purpose
Used when a user reports partial internet access, such as some websites loading
while others fail.

## Symptoms
- Can access some websites (e.g., Google)
- Other websites fail to load
- Error messages indicate "site not found"

## Questions to Ask the User
- Are you connected via Wi-Fi or Ethernet?
- Are other users affected?
- Are you connected to a VPN?
- Did this start suddenly?

## Troubleshooting Steps
1. Check IP configuration:
   - ipconfig /all
2. Test connectivity to an IP address:
   - ping 8.8.8.8
3. Test DNS resolution:
   - nslookup google.com
4. Verify DNS server settings.
5. Flush DNS cache if needed:
   - ipconfig /flushdns

## Resolution
Correct DNS server settings to use DHCP-provided DNS.

## Verification
- nslookup returns valid results
- User can access previously failing websites

## Escalation Criteria
Escalate if:
- Multiple users are affected
- DNS server is unreachable