# Mini-Simulation 015 — Windows Print Queue Triage

**Incident:** INC-015 | **Status:** Narrowed; not fully resolved | **Type:** Simulated

## Summary
David could not print from his workstation. The printer appeared in Windows, internet access worked, and a nearby colleague could print using the same office printer. David's `Quarterly_Report.pdf` remained stuck in the print queue.

## Investigation
- Treated the issue as likely isolated to David's workstation or print job, while keeping the scope open.
- Confirmed the print job remained in the queue with status Printing.
- Checked the Print Spooler service; it was running with Automatic startup.
- Chose a controlled comparison test rather than immediately restarting the service or reinstalling the driver.
- A small test PDF printed successfully from David's workstation, and the colleague's documents printed normally.

## Outcome
Evidence pointed toward the original PDF or its processing path rather than a general printer outage or stopped Print Spooler. The exercise ended with the issue narrowed but not fully resolved; no confirmed root cause or repair was established.

## Lessons
A running service does not prove every job will process successfully. When one document fails and another prints through the same path, compare documents before making broad system changes.

**Skills:** Scope assessment, print queue inspection, Print Spooler basics, controlled comparison testing, evidence-based conclusions.

*Simulated training incident; not a real-world client engagement.*
