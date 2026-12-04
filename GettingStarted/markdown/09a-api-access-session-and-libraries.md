Title: API access: the session, NETFILES and client libraries
Subtitle: An API session is you, request 29 with the NET gate and NETFILES, and the client libraries.

This page continues [API access](09-api-access.html).

## An API session is you

**It runs as your Windows user**, in the account `sduser`, with the same
rights as a session at the keyboard — including `sh` and `OS.EXECUTE` **when
the administrator has turned those switches on** (`set.os.access`; both are off
as delivered, and the API server reads them when it enters the account), which
a remote client can then use. The part of SD that handles the network
encryption runs on a restricted copy of your Windows token that cannot read
your files; the session itself is ordinary and unelevated.

**A session signed in with the global password is a server session**, with
the administrator commands unlocked. See [Managed mode](15-managed-mode.html).

### A session is held to its own account

| | |
|---|---|
| **Allowed** | everything inside its own account, and the shipped system files every account needs — messages, `syscom`, the dictionaries — which the account's VOC names. Ordinary programs are unaffected |
| **Not allowed** | opening, renaming, deleting or listing a file by a pathname outside the account |

**This is the account's `os` switch, the same one a session at the keyboard is held by.**
While it is off, as delivered, a refused `OPEN` takes the `ELSE` branch and
`STATUS()` is 3035, which means *not permitted* rather than *not found*: 3035 is a
containment refusal, not a missing file. Once the administrator has turned the `os`
switch on (`set.os.access os on`) the session has no such limit, which is why the
switch is the thing to weigh — see
[Operating system access](06b-operating-system-access.html).

**If your data lives outside the account**, name the directory in the
**`NETDIRS`** setting in `sd.conf`, separating several with a semicolon.
An entry that is not an absolute path, not an existing directory, a drive root, or that
overlaps the Solo folder or any account is ignored and named in the error log when SD starts
(see [The parameters](16c-the-parameters.html#netdirs-directories-outside-the-account)).
`config('NETDIRS')` does not read it: read the file. SD's password file, its program
catalog and its account register are never reachable from an API session,
and cannot be added to `NETDIRS`. A server session may reach `global.bp.out`.
`SDCLIENT` in `sd.conf` is the further control: any non-zero value stops files being
opened by an API session, and `2` also refuses a subroutine that is not compiled as
callable from a client (`0`, the default, allows everything).

## Request 29, the NET gate and `NETFILES`

**Request 29 opens an `account;file` file for a client** — the one door of SDNet
that is still in the server. **It is shut as delivered, and two things have to be
turned on, by the administrator, before it opens anything:** bit 2 of `NETFILES`
in `sd.conf` (`NETFILES=2`; the default is 0) and **the account's NET gate**,
which `set.net.access` turns on (`set.net.access on` after `admin`; with no
argument it shows where the gate stands). The gate is off as delivered, is kept in field
15 of the register record, is read when the request is asked (so a change reaches
a client that is already signed in), and only the word `yes` means on.

With both on, the request still refuses, with no file number and a line in the
audit trail that says why: when `SDCLIENT` is not 0 (as an ordinary open is);
when the account is named by a **path** (a path names no register record, so
nothing says who may enter it); when it names **another account or SDSYS** (the
one account a session may enter is its own); and when the account is
**suspended**. A refusal of the account rule is *User not allowed in requested
account*, whatever the reason, as for request 3.

**Where the file is.** The request asks the account's `os` switch
(`set.os.access os on`) as `dir`, `openseq`, `openpath` and the OSCOPY verbs do.
A file the account's VOC names with an F-pointer must lead **inside the account's
own folder**, with `..` and links resolved, unless the account has the `os` switch
on: a pointer at an absolute path outside the account, a relative path that climbs
out, a link to the outside, the folder next door whose name merely begins with the
account's own, a system folder, or a dictionary half that leads out (though its data
half is inside), is refused. The refusal is error ELSE with status 3035 (permission),
no file number comes back, and the audit trail gets
`api refused request=29 reason=os gate off user=... account=... path=...`. The switch
is read from the register record when the request is asked, so taking it off reaches a
client that is already signed in. The pointers SD itself puts in the VOC (`syscom`,
`newvoc` and the like) lead out of the account and are refused here too:
a client of request 29 has no use for them. A pointer that opened before and leads out
of an account whose `os` switch is off stops opening: turn the switch on if that was
intended. Solo has no SDSYS exemption, because SDSYS is never a target of the request.
**The `NETFILES` bit alone is not the gate**: without the `os` switch a VOC file in a
folder outside the account is not opened.
## Client libraries

| | |
|---|---|
| 64-bit | `sdclilib.dll`, in `%USERPROFILE%\SDCoreSolo\usr\clients\client64` |
| 32-bit | none; a 32-bit application must be rebuilt as 64-bit |

**The library must speak SCRAM.** A client library that sends the password in clear
is refused by the server — check which one your application is actually
loading. See [Client distribution](10-client-distribution.html).

**Programs using the `!sdclient` class** — SD BASIC reaching another SD over
the API — speak the same login, from this release at both ends.
