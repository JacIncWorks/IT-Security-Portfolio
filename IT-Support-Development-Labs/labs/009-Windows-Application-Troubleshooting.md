# Skill Lab 009 — Windows Application Troubleshooting

**Incident:** INC-009 | **Status:** Resolved | **Type:** Simulated

## Summary
Rebecca's document-management application displayed its loading screen and then closed. Other applications and internet access worked, a coworker's application worked, and restarting did not resolve the issue.

## Investigation
- Inspected Event Viewer → Windows Logs → Application around the failure time.
- Found Event ID 1000 for `DocumentManager.exe`, naming `VCRUNTIME140.dll` as the faulting module, with exception `0xc0000005`; also found Event ID 1002 (Application Hang).
- Compared the workstation with a working coworker's setup.
- Rebecca had Microsoft Visual C++ 2015–2022 Redistributable x64 version 14.29, older than the vendor-supported version. The issue began after a recent workstation software update.

## Resolution and verification
The administrator verified vendor compatibility requirements and installed the approved runtime update. Rebecca reopened the application, loaded documents, and confirmed it remained open without another observed failure.

## Lessons
The runtime configuration was the likely cause and the approved update resolved the symptoms. The exception code alone did not prove the cause; a faulting module identifies where a failure was reported, not necessarily the original cause.

**Skills:** Event Viewer, application crash interpretation, dependency comparison, escalation, verification.

*Simulated training incident; not a real-world client engagement.*
