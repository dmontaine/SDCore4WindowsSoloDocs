Title: Changes in WS2.0-2 (SD Core Solo for Windows)
Subtitle: What was changed in SD Core Solo for Windows since WS2.0-1 (6 December 2026).
Columns: 23 11 66

**This is the list of what changed between WS2.0-1 (6 December 2026) and WS2.0-2 of SD Core Solo for Windows.** The
release changelog (`sdsys/changelog`) has the full story of each change: what it does, why, and what it does not do.
This document is the short form. WS2.0-2 is a bug-fix release of 2.0 for Windows only, released together with SD Core
for Windows WC2.0-2. An installed WS2.0-1 is upgraded in place: run the new installer. The manuals are those of WS2.0-1.

## Changes

| Name | Change | What |
|---|---|---|
| `phantom` | Changed | a phantom started by typing `phantom` in an SD window no longer stays attached to that window, and neither do the programs it runs with `os.execute`. Such a program (PowerShell, cmd) could freeze the window and take minutes to return, or never return, and closing the window ended the phantom. Its output still goes to its `como` file |
