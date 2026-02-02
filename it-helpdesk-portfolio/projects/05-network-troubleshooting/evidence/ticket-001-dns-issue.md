# Ticket Evidence – DNS Issue

## User Reported Issue
"Google works but other websites do not load."

## Commands Used
- ipconfig /all
- ping 8.8.8.8
- nslookup example.com

## Findings
- Valid IP address and gateway
- DNS server misconfigured manually

## Resolution
Reset DNS configuration to automatic via DHCP.

## Verification
User confirmed access to previously inaccessible websites.