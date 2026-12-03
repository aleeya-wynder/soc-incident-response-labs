# soc-incident-response-labs
Hands-on SOC incident response labs: Investigating SIEM alerts and documenting detection, containment, eradication, recovery and lessons learned 
# Ransomware on File Server: Incident Response

## Scenario
A SIEM alert flagged ransomware activity on a company file server. I investigated the alert and worked through the incident response lifecycle (NIST SP 800-61).

## Tools Used
- SIEM (alert triage and log analysis)
- VirusTotal (threat intelligence)

## Detection
- The source IP was on the internal network, so I pivoted to internal logs
- Logs showed Remote Desktop scanning activity
- VirusTotal confirmed the file was malicious (31/60 security engines flagged it)

## Containment
- Isolated the affected laptop from the network
- Disabled the compromised account and resetits password
- Blocked the malicious IP address

## Eradication
- Removed the ransomware and the attackers-created account
- Closed Remote Desktop access to the internet

## Recovery
- Restored files from the last known good backup
- Verified that the restored files open correctly

## Root Cause
- Remote Desktop was exposed to the internet
- The user's password was reused from another site

## Recommendations
- Require MFA for all remote access
- Allow RDP only through a VPN
- Enforce passowrd policy and check forbreached passwords
- Test backups regularly

## Skills Demonstrated 
SIEM, log analysis, incident response, threat intelligence, NIST 800-61
