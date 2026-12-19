# Mini-Simulation 011 — Network Drive Mapping

**Status:** Resolved; underlying reason for stale mapping not established | **Type:** Simulated

## Summary
Michael's S: drive disappeared, while his H: drive and internet access worked. Finance colleagues could access the shared resource.

## Investigation
- Used `net use` to inspect mapped drives.
- S: was listed as Unavailable, mapped to `\\FS-02\Finance`; H: remained OK, mapped to `\\FS-02\Shared`.
- Confirmed `FS-02` responded, the Shared folder was accessible, and the Finance share could be reached directly.
- Confirmed Michael's account was active and he belonged to the Finance group.

## Resolution and verification
Re-established the mapping using the approved command:

```cmd
net use S: \\FS-02\Finance
```

S: then showed as OK, appeared in File Explorer, and allowed Michael to open a spreadsheet and save a test document.

## Lessons
The stale/unavailable mapping was restored, but the reason it became unavailable was not established.

**Skills:** `net use`, mapped-drive troubleshooting, distinguishing share access from drive mapping, read/write verification.

*Simulated training incident; not a real-world client engagement.*
