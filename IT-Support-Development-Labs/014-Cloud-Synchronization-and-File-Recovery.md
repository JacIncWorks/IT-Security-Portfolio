# Skill Lab 014 — Cloud Synchronization and File Recovery

**Incident:** INC-014 | **Status:** Resolved | **Type:** Simulated

## Summary
Jessica reported two missing documents and another that appeared outdated. She had saved her work the previous day in a company-managed synchronized folder.

## Investigation
- Did not assume the documents had been deleted.
- Found the synchronization client paused and a prior notification that some files could not be synchronized.
- Local copies existed for all three documents, with modification times later than the last successful synchronization.
- Cloud copies were older, and version history was available.
- The administrator found an authentication error in the synchronization client beginning at 2:07 PM, after the last successful synchronization at 2:05 PM.
- Preserved the newer local files and existing cloud versions before recovery.

## Resolution and verification
The administrator compared local and cloud contents, retained older versions and history as recovery references, and uploaded the verified newer local versions through the approved process. The synchronization authentication issue was corrected. Jessica reopened all three documents and confirmed her revisions. A controlled test edit was saved, synchronized, and verified.

## Lessons
A locally saved file is not necessarily synchronized to cloud storage. Preserve and compare versions before attempting recovery or overwriting cloud copies.

**Skills:** Sync status investigation, local/cloud comparison, timestamps, version history, data preservation, controlled recovery.

*Simulated training incident; not a real-world client engagement.*
