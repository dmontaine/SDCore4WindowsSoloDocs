Title: Changes in WS2.0-1 (SD Core Solo for Windows)
Subtitle: What was added, changed and removed in SD Core Solo for Windows since WS2.0-0 (23 November 2026), by section and in alphabetical order.
Columns: 23 11 66

**This is the list of what changed between WS2.0-0 (23 November 2026) and WS2.0-1 of SD Core Solo for Windows.** The
release changelog (`sdsys/changelog`) has the full story of each change: what it does, why, and what it does not do.
This document is the short form. WS2.0-1 is a fix-up release of 2.0, released together with SD Core for Windows WC2.0-1
and the two Linux versions. An installed WS2.0-0 is upgraded in place: run the new installer.

## How to read it

- Every row is one thing that was **added**, **changed** or **removed**. A fix is a change.
- The rows are grouped into sections, and **within each section they are in alphabetical order**.
- A row is one or two lines. The User and Administrator manuals have the detail; so does the changelog.
- Names are in lower case as SD writes them.
- Everything that lets another computer in is **off as delivered**; you turn it on and can turn it off again.

## Read this first: changes that alter what an existing system does

| Name | Change | What |
|---|---|---|
| `delete` of a program | Changed | **also deletes its compiled program, its local catalog entries in the VOC and its private catalog entry**, each said; a program in the global catalog can be deleted only after `admin`, and that delete removes the global entry too |
| `delete.file` | Changed | **refuses `bp`, `bp.out`, `$hold` and `$savedlists`** (data and dictionary), by name or through another VOC entry pointing at them, as it refuses `voc`; the uninstaller's Delete still removes them with your data |
| "Provide Solo's ssh server" | Changed | on a computer that already has an OpenSSH server, the installer's box **starts unticked**, so Solo has no ssh server unless you tick it; an upgrade or a reload after Keep puts back the setting you had |
| Remote ssh and the remote API | Changed | turning either on also widens a firewall rule set to some types of network only (Private, Public, Domain) to all of them |
| `spooler` in `sd.conf` | Changed | is the print command a job is handed to, with SD Core Solo for Linux's arguments (`-n`, `-d`, `-t`, `-o`); empty is still the Windows default printer, and a value that is no command is still a printer name, so a WS2.0-0 setting keeps working |
| The confirm box of the full-screen pages | Changed | asked you to type a name, a word or a number after Run; now **Run in the box is the one step**. Cancel is still the default, so Enter alone never runs anything |
| `tool.remote` views | Changed | chosen with SD Core's digits: 1 doors, 3 servers, 4 connected, 5 TLS (they were 1 to 4) |

## Sections

[ADMIN](#admin) · [INSTALLER](#installer) · [TOOLS](#tools) · [REMOVED](#removed).

## ADMIN

| Name | Change | What |
|---|---|---|
| `remote.api`, `remote.ssh` | Changed | with no word, and `tool.remote`, say when a door is open on some types of network only, where Windows Firewall does not filter or blocks all incoming, and name a Block rule that wins over Solo's own |
| A firewall rule narrowed to some addresses | Changed | is kept through a reinstall that reloads kept data; `api-firewall.ps1 -Show` and `solo-ssh-firewall.ps1 -Show` report it as "ON for some addresses only" and name them |
| ssh sign-in | Changed | works whatever shell Windows' ssh setting names (cmd, PowerShell, bash), also for a Windows account name with a space; an upgrade writes Solo's ssh configuration again |
| Solo's ssh server beside two OpenSSH servers | Changed | where the Windows feature "OpenSSH Server" and the server from Microsoft's OpenSSH installer are both present, Solo's ssh server is set up from the installer's copy |
| `tool.bulk` undo file | Changed | `&bulk.undo&` is readable by your Windows user and SYSTEM only; every Windows administrator could read it |

## INSTALLER

| Name | Change | What |
|---|---|---|
| A reinstall that starts clean | Changed | makes a new ssh host key, as Delete does; only a reload keeps the old one |
| An uninstall that keeps your data | Changed | leaves the firewall rules for the API (4249) and Solo's ssh (4251), and the types of network they were closed on; the Keep or Delete question says so, and Delete still removes them |
| The permission prompt | Changed | Setup and the uninstaller bring their window to the front first, so Windows shows the prompt at once; a declined or unanswered prompt is logged as such |

## TOOLS

| Name | Change | What |
|---|---|---|
| `!tkconfirm` | Changed | its third argument (the name to type) is ignored; a program's seven-argument call is unchanged |
| The debugger | Changed | no longer stops with "Unassigned variable DBG.THEMED" (the editor running on to a marked line, a WATCH whose condition is not met, a program whose source is not found) |

## REMOVED

| Name | Change | What |
|---|---|---|
| Messages 12815 and 12818 | Removed | used only by the typed-name step of the confirm box |
| The typed-name step of the confirm box | Removed | the second box that asked for a name after Run; Run is the one step |
