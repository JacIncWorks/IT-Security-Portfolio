# Skill Lab 013 — Windows User Accounts and Permissions

**Incident:** INC-013 | **Status:** Resolved | **Type:** Simulated

## Summary
Alex Morgan transferred from Sales to Marketing. Alex could sign in to Windows but received Access Denied opening `\\FS-02\Marketing`.

## Investigation
- Distinguished authentication (sign-in) from authorization (permission to access a resource).
- Used `whoami` and `whoami /groups` to inspect the signed-in identity and group memberships.
- Alex belonged to Domain Users and Sales, but not Marketing or Marketing-Shared.
- Policy required Marketing employees needing the shared folder to belong to Marketing-Shared; membership required manager approval.
- The manager confirmed the transfer and read/write requirement. Formal approval was obtained.
- Marketing-Shared granted Read access, but Alex also required Modify access. The access manager and manager approved Marketing-Editors membership.

## Resolution and verification
The administrator added Alex to the approved groups. Alex opened the folder and an existing document, created a test document, modified and saved it, then reopened it to confirm the changes persisted.

## Lessons
Access was granted according to the approved job requirement. The incident reinforced least privilege, role-based group access, and the distinction between Read and Modify permissions.

**Skills:** `whoami`, `whoami /groups`, authentication versus authorization, group-based access, approvals, read/write verification.

*Simulated training incident; not a real-world client engagement.*
