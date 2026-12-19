# Skill Lab 016 — DNS Configuration Troubleshooting

**Incident:** INC-016 | **Status:** Resolved | **Type:** Simulated

## Summary
Olivia could sign in to Windows and browse public websites but could not access the internal HR portal or shared folders. A nearby colleague could access the same resources.

## Investigation
- Compared Olivia's workstation with a working colleague's.
- Both used DNS server `192.168.10.5`, gateway `192.168.10.1`, and the same subnet.
- Olivia's browser reported `DNS_PROBE_FINISHED_NXDOMAIN` for the internal portal.
- `nslookup google.com` succeeded, while `nslookup hr-portal.company.local` returned a non-existent-domain response on Olivia's workstation.
- The colleague successfully resolved the same internal hostname to `192.168.10.80`.
- `ipconfig /all` showed Olivia's connection-specific DNS suffix was blank, while the colleague's was `company.local`.
- Treated the suffix difference as a lead, not proof. Because the failing lookup used a fully qualified hostname, the missing suffix alone did not explain the failure.

## Resolution and verification
The administrator found that Olivia's workstation had received an incorrect network configuration profile. The profile omitted the connection-specific DNS suffix and assigned an inappropriate internal DNS resolution policy. The administrator corrected the profile through the approved process. Internal DNS lookup, HR portal access, and shared-folder access were restored.

## Lessons
The configuration discrepancy was a useful clue, but the administrator's investigation established the incorrect profile and DNS resolution policy as the cause. The technician documented the evidence and escalated rather than changing managed network settings without authorization.

**Skills:** `ipconfig`, `ipconfig /all`, `nslookup`, DNS resolution, configuration comparison, evidence-based escalation.

*Simulated training incident; not a real-world client engagement.*
