Title: ssh access: the network, the lock-out and the session
Subtitle: Reaching the computer from the network, the lock-out after three wrong passwords, what an ssh session is, and the user name for a domain user.

This page continues [ssh access](08-ssh-access.html).

## Reaching the computer from the network

| | |
|---|---|
| **`local`** | the listener is `127.0.0.1:4251` and `[::1]:4251`: `ssh -p 4251 you@localhost` works, nothing else can connect. Unticked, or `ssh=local` in the control file |
| **`open`** | the listener is `0.0.0.0:4251` (every IPv4 address) and `[::1]:4251` (IPv6 for this computer only), and the firewall rule lets other computers in, on every type of network. The box **Let other computers connect to this one over ssh (port 4251)**, or `ssh=open` |
| **A managed computer** | needs it open, because the SD Core for Linux server connects from elsewhere. Nothing opens it for you |

**Two walls, not one.** The listen address is the first: for `local` the server answers on
`127.0.0.1` and `::1` only, so another computer finds nothing on port 4251 whatever the firewall
says. The firewall rule for port 4251 is the second: limited to `127.0.0.1` for `local`, any
address for `open`. The listen addresses are the `ListenAddress` lines of
`C:\ProgramData\SDCoreSolo\ssh\sshd_config`. **An upgrade keeps what you had**: an ssh server that
was open stays open; one from an earlier release that answered every address behind a rule for this
computer only answers on `127.0.0.1` and `::1` after it.

**Why `::1` in both modes.** Windows' ssh client tries `localhost` at its IPv6 address, `::1`,
first, and when nothing answers there it gives up without trying `127.0.0.1`. So Solo's ssh server
listens on `::1` as well, and `ssh -p 4251 you@localhost` and `ssh -p 4251 you@127.0.0.1` both work
for `local` and `open`. It does not listen on any other IPv6 address, so `open` lets other computers
in over IPv4 only. (SD Core Solo for Linux has no `::1` listener; Linux's ssh client falls back.)

**The rule is Solo's own, named `SD-Solo-SSH-In-TCP`**, and creating it needs an
administrator: a firewall rule is machine-wide. An uninstall that keeps your data
leaves it as it is; one that deletes your data removes it.

**To change it afterwards from SD**, after `admin`: `remote.ssh open`, `remote.ssh local` or
`remote.ssh off` (or the S key of `tool.remote`: the word is chosen from a list that starts on
`off`, and the box for `open` says it lets other computers in; Run is the one step). With no word, `remote.ssh` reports what is
installed. A change asks for the administrator password again and is made by the doors helper the
installer set up, from any session and with no elevated window:
- off stops Solo's ssh server and keeps its folder and host key;
- local or open starts it, and sets it up first, as the installer would, if ssh was not chosen when
  installing;
- a move between local and open writes the new listen address and restarts Solo's ssh server, then sets the firewall rule to match.

The doors helper's trade is described on the API page (09).

**Or, from an elevated PowerShell:**

```
powershell -ExecutionPolicy Bypass -File "%USERPROFILE%\SDCoreSolo\solo-ssh-firewall.ps1" -Restrict
powershell -ExecutionPolicy Bypass -File "%USERPROFILE%\SDCoreSolo\solo-ssh-firewall.ps1" -Open
powershell -ExecutionPolicy Bypass -File "%USERPROFILE%\SDCoreSolo\solo-ssh-firewall.ps1" -Show
```

`-Restrict` limits the rule to this computer, `-Open` opens it to any address,
`-Remove` takes it away and `-Show` reports without changing anything. It exits
`0` applied, `1` failed, `2` refused (for example, not elevated). It scopes the
rule's remote address rather than disabling it, so the rule reads correctly in
`wf.msc`. **It changes the firewall rule only, the second wall**: with the server listening on
`127.0.0.1`, `-Open` lets nobody else in. To open ssh, use `remote.ssh open`, which changes both.

### Every network, and how to close some again

**Solo opens its port on every network.** `open` (the installer's box, `ssh=open` or
`remote.ssh open`) sets the rule to any address and to every type of network Windows knows —
Domain, Private and Public (the rule's Profile is `Any`) — so you reach Solo from wherever the
computer is. The API's door is the same (09).

**Security suggestion: close the port on networks that should not reach it.** If a type of
network should not reach Solo (Public, for a laptop on hotel or airport networks, say), take that type
off the rule yourself. See what type Windows calls the network now, and which types the rule
covers; then, in an elevated PowerShell, keep it off Public networks (the rule keeps the change
across restarts):

```
Get-NetConnectionProfile
Get-NetFirewallRule -Name SD-Solo-SSH-In-TCP | Format-List Name, Profile, Enabled
Set-NetFirewallRule -Name SD-Solo-SSH-In-TCP -Profile Domain,Private
```

Or in `wf.msc`: Inbound Rules, **SD Core Solo ssh (port 4251)**, Properties, Advanced, Profiles.
You may also narrow the rule to some remote addresses (Properties, Scope, Remote IP address):
`remote.ssh` still reports the door `open`, and `solo-ssh-firewall.ps1 -Show` reports "ON for some
addresses only" and names them. The uninstall that keeps your data leaves the rule as it is, and the
reinstall that reloads it keeps those addresses (2.0-1); only `remote.ssh open` opens every address
again.

**Solo keeps your choice.** `solo-ssh-firewall.ps1 -Show` (above) then reports "OFF on some
networks" and names the types on which other computers may still connect; it also says where
Windows Firewall does not filter a type at all or blocks all incoming connections. `remote.ssh`
with no word says so too (2.0-1): *ssh is open only while Windows calls the network Domain or
Private: on other types of network only this computer can connect*. An upgrade leaves the rule as it is. An uninstall that keeps your
data notes the types in `doors.saved`, and the reinstall that reloads the data puts the rule back on
those types (types that could not be read come back as every type).
**Only `remote.ssh open`, or `open` chosen again at an install (the box, or `ssh=open`), opens
every type of network again.**

**`open` lets the connection in at this computer only** (2.0-1): a router's port forward for 4251,
a cloud provider's firewall, or a firewall other than Windows Firewall can still stop it, and Solo
does not see them. Test from another network before you rely on it; see *API access* (09) for the
list.

## The lock-out: three wrong passwords lock the address

**Three wrong Windows passwords from one address within ten minutes lock that address for ten minutes.**
The connection that made the third wrong try is ended at once, and the lock lifts by itself. **This is
for the addresses of other computers**: a lock on this computer's own address is recorded and listed,
but the firewall does not stop it (see the end of this section).

| | |
|---|---|
| **Per address, not per account** | the lock-out never locks the Windows account, so someone guessing from elsewhere cannot lock **you** out of your own account with it, and the computer's own ssh server on port 22 is not touched. Windows' own account lock-out policy, if the computer has one, still counts the same wrong passwords against the account (see above); the guard cuts an address off at three, before that count |
| **Only a wrong password counts** | not a key the server does not know: an ssh client that offers several keys is not punished for it |
| **A sign-in forgets the failures** | a sign-in from the address clears its count |
| **Who is locked** | `powershell -ExecutionPolicy Bypass -File "%USERPROFILE%\SDCoreSolo\solo-sshguard.ps1" -List` lists the addresses, any that have wrong passwords counted and each lock's end time, from an ordinary prompt. `-Unlock ADDRESS` lets one address back in and `-Unlock all` every address; **`-Unlock` needs an elevated PowerShell**. `-List` ends `SOLO SSH GUARD LOCKED <n>` and `-Unlock` ends `SOLO SSH GUARD UNLOCKED <n>` |
| **How** | a scheduled task, **SD Core Solo SSH Guard**, runs as SYSTEM from Windows start (and again up to three times a minute apart if it stops) and reads Solo's ssh server's lines in the Windows event log, **OpenSSH/Operational** (Event Viewer: Applications and Services Logs, OpenSSH, Operational), where Solo's ssh server logs at level VERBOSE; those lines can be read by any signed-in user. A connection counts as Solo's only after the ssh server has logged that it arrived on port 4251, so wrong passwords at the computer's own ssh server on port 22 are not counted, and only a line written by Windows' own OpenSSH server process is counted (a line another program writes is dropped). A locked address of another computer gets a Windows Firewall block rule on port 4251, **`SD-Solo-SSH-Guard-<address>`**, for ten minutes, and the rule goes when the time is up; the firewall cannot enforce a lock on this computer's own address (below). The address is read from the end of the log line, where the ssh server puts the peer's address, never from the user name a client types. The guard's own log is `sshguard.log` in `C:\ProgramData\SDCoreSolo\ssh`, and its state is `guard.state`: anyone may read them, only an administrator may change them. `-List` also says what record of the event log the guard has read up to, or **NEVER READ** if it has read none; the installer fails if the guard has not read the event log once and seen Solo's ssh server start |
| **Where it is set up** | wherever Solo's ssh server is set up: the installer, an upgrade and `remote.ssh local` or `open`. It runs the copy in the administrators-only folder, never the one in your own folder. Turning ssh off or uninstalling takes the task and every lock-out rule away |

**What it does not stop:** wrong passwords tried **from this computer** (below), a guess spread over **many addresses** (each gets its three), and connections
already open when the lock engages: each of them is cut at its
next wrong password, so each gets one more guess. On a network where everyone shares one address (behind one NAT), they share the lock.

**On Windows a lock covers the addresses of other computers, not this one.** A lock cuts an
address off with a Windows Firewall rule, and Windows Firewall does not filter this computer's own
address (`127.0.0.1` and `::1`). After three wrong passwords from this computer the connection is
ended, but the lock cannot refuse the next one: **wrong passwords tried from this computer are not
stopped by a lock.** They are held only by the ssh server's own limits, `MaxAuthTries 6` (six
tries on one connection) and `LoginGraceTime 30` (thirty seconds to sign in), which are in the
server's configuration ([previous page](08-ssh-access.html)). `-List` marks such a lock **(this computer: not stopped by the
firewall)**. Someone at the computer is not kept out by the lock; what keeps them out is the
Windows password.

## What an ssh session is

**It is you**: the same account, `sduser`, and the same rights as a session at
the keyboard. SD drops administrator rights for an ssh session as it does for
itself, so it runs on an ordinary, unelevated token even when your Windows
account is an administrator.

**On a computer installed from a control file**, before the account password
has been chosen at the keyboard, an ssh session is told:

```
This account has no password yet. Set it at this computer's keyboard first; until then only the global password is accepted.
```

## The user name for a domain user

The configuration names a local user by the lower-case user name, and a domain
user as `name@domain`. On a domain-joined computer, check that your ssh sign-in
lands in SD before relying on it. See
[Known limits](19-features-the-developers-could-not-test.html).
