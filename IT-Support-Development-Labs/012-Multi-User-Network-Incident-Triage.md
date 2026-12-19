# Skill Lab 012 — Multi-User Network Incident Triage

**Status:** Resolved | **Type:** Simulated multi-ticket exercise

## Summary
A 120-employee company received four reports: Sarah (Finance) could not sign in; Daniel (Operations) could not access shared folders; Priya (HR) received repeated Outlook password prompts; Marcus (Marketing) reported a slow but usable workstation.

## Investigation
- Prioritized based on impact and urgency rather than technical complexity.
- Daniel's workstation had valid-looking IPv4 settings and could ping its gateway and an external IP.
- `nslookup FS-02` timed out. Two other Operations employees reported similar symptoms.
- DNS server `192.168.10.5` responded to ping, but DNS queries timed out when using it. A query to `1.1.1.1` succeeded.
- The administrator confirmed a firewall policy deployed around 8:55 AM unintentionally blocked DNS traffic from the Operations subnet while allowing ICMP.
- Sarah's sign-in and Priya's Outlook symptoms also cleared after the policy correction. Marcus's performance issue was investigated separately and was unrelated.

## Resolution and verification
The network administrator corrected the firewall policy through the approved change process. DNS resolution and Operations shared-folder access were restored. Sarah could sign in and Priya could authenticate to Outlook.

## Lessons
A shared infrastructure change can produce different user-facing symptoms. Communicate confirmed facts carefully; don't declare a common cause before evidence supports it.

**Skills:** Ticket prioritization, scope assessment, DNS diagnostics, affected-user comparison, escalation, user communication.

*Simulated training incident; not a real-world client engagement.*
