# Skill Lab 010 — Windows Services: Print Spooler

**Incident:** INC-010 | **Status:** Resolved; exact trigger unconfirmed | **Type:** Simulated

## Summary
Emily Carter could not print. Jobs remained stuck in the queue, while the physical printer and coworkers' printing appeared normal.

## Investigation
- Found the Print Spooler service stopped, with startup type Automatic.
- Event Viewer showed unexpected spooler termination (Events 7031/7034) and Event ID 1000 involving `spoolsv.exe` and `PrintIsolationHost.exe`, exception `0xc0000005`.
- Compared Emily's setup with a coworker's: same HP LaserJet M608, HP Universal Printing PCL 6 driver version 7.1.0, and TCP/IP port.
- Identified three queued jobs. The first was an 86 MB `Quarterly_Report.pdf`; the spooler crashed shortly after it was submitted.

## Resolution and verification
After preserving relevant event details and job information, the suspect PDF was isolated and removed through the approved process. The administrator restarted the spooler. It remained running, and two small known-good documents printed successfully.

## Lessons
Printing was restored, but the PDF was not conclusively established as the root cause. The trigger could have involved the document, application rendering, driver interaction, or another component.

**Skills:** Windows Services, print queues, Event Viewer, evidence preservation, controlled testing.

*Simulated training incident; not a real-world client engagement.*
