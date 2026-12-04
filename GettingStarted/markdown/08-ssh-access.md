Title: ssh access
Subtitle: Reaching SD Core Solo for Windows on this computer over ssh, on its own port, with your Windows account name and password.

**An ssh sign-in to port 4251 lands inside SD.** SD Core Solo for Windows runs an ssh server
of its own on port **4251**. You sign in with your Windows account name and its
Windows password, as you would to any computer; then, instead of a Windows
prompt, you get `sd-solo`, which asks for the SD account password.

```
ssh -p 4251 you@this-computer
you@this-computer's password:        <- your Windows password, ssh's own check
Password:                            <- SD's account password
:
```

**Your password is not sent in clear text.** ssh agrees a key exchange and a cipher with the
server first, and the password travels inside that encrypted channel; the server receives it
decrypted, as any ssh server does. **The first time you connect, ssh shows the server's host key
fingerprint: check it** against `C:\ProgramData\SDCoreSolo\ssh\ssh_host_ed25519_key.pub`
(`ssh-keygen -l -f` on that file), because that is what stops someone posing as your computer.
The API is different: it uses SCRAM, where the server never receives the password at all.

**There is no key to set up first.** A key is an optional extra (below), never
the only way in. The port is fixed: it is not a setting.

**ssh works while nobody is signed in to the computer**: the server is started
when Windows starts, by its own scheduled task, and SD is started at start-up by
its task.

**It does not touch port 22.** Port 22 is the computer's ordinary ssh port, the
one the Windows OpenSSH Server service listens on and the one SD Core (the
multi-user product) uses. ssh to 22 goes to whatever answers there; ssh to 4251
goes to SD Core Solo. **So SD Core Solo and SD Core can be installed on one
computer.**

## What the installer sets up

| | |
|---|---|
| **The ssh server** | the `sshd.exe` that Microsoft's OpenSSH package installs, started by a scheduled task, **SD Core Solo SSH**, as **SYSTEM**, when Windows starts, and again up to three times a minute apart if it stops |
| **Its folder** | `C:\ProgramData\SDCoreSolo\ssh`: the server's configuration (`sshd_config`) and its host key. Only administrators can change it, and **the installer reads the permissions back after setting them and stops if anyone else could write there** |
| **The key file** | `%USERPROFILE%\SDCoreSolo\ssh\authorized_keys`, in your own folder, for the optional keys |

The configuration allows **only your Windows user**, gives that user `sd-solo`
and nothing else, and takes a password or a key:

```
Port 4251
StrictModes yes
PasswordAuthentication yes
PubkeyAuthentication yes
AllowUsers you
DisableForwarding yes
MaxAuthTries 6
LoginGraceTime 30
ForceCommand "C:\Users\you\SDCoreSolo\usr\bin\sd-solo.exe"
```

`MaxAuthTries 6` and `LoginGraceTime 30` are written out, not left to the
server's defaults: they are the limits on wrong passwords tried from this
computer itself, which the lock-out cannot stop (see [the
lock-out](08a-ssh-access-network-and-session.html#the-lock-out-three-wrong-passwords-lock-the-address)). Every key a
client offers that the server does not know counts as one of the six tries.

**Why the server runs as SYSTEM.** A server run as an ordinary user can check
your Windows password but then cannot start your session: Windows refuses with
*"a required privilege is not held"* (error 1314). The
Windows OpenSSH Server service runs as SYSTEM too. **Because SYSTEM
trusts the configuration, the configuration and host key are in an
administrators-only folder, made by the installer's one administrator step,**
not in your own folder where a program of yours could change what runs as
SYSTEM. Your `sd-solo.exe` still runs as **you**: the server starts it under
your account after you sign in.

**Nothing in the Windows OpenSSH Server's own configuration, service or port 22
firewall rule is changed.** The OpenSSH package must be installed, because Solo
runs the `sshd.exe` it provides; the Windows service does not have to be
running, and need not be set to start.

**Which `sshd.exe`.** Microsoft's OpenSSH package is in
`C:\Program Files\OpenSSH`; the Windows feature "OpenSSH Server" is in
`C:\Windows\System32\OpenSSH`. A Windows update can add the feature beside the
package. When both are there, Solo uses the package's copy, because removing
the feature takes its copy away.

**If there is no OpenSSH package**, the installer offers to install Microsoft's
OpenSSH server from the release's `ssh-server` folder. See
[Installing](01-installation.html).

**Whether Solo has an ssh server at all is a choice**, made when installing —
**Provide Solo's ssh server** where an OpenSSH server is already installed,
**Install the OpenSSH server** where none is, or `ssh=` in the control file.
With it off there is no ssh to SD Core Solo, and nothing on this page applies.
The installer has no box for landing in SD: when the server is on, that is what
it does. The other choice it asks is who may reach the port ([on the next page](08a-ssh-access-network-and-session.html)).

## Warnings and things to know

**Anyone who can reach the port can try passwords for your Windows account, and
Windows can then lock you out of it.** Wrong passwords count against the
account like wrong passwords at the sign-in screen: if the computer has an
account lock-out policy (`net accounts` shows it), repeated wrong tries lock the
account, and that includes you. **Solo therefore has a
lock-out of its own** ([on the next page](08a-ssh-access-network-and-session.html#the-lock-out-three-wrong-passwords-lock-the-address)),
which cuts an address off after three wrong passwords, before that count is reached from one
address. **That lock covers the addresses of other computers only**: wrong passwords tried from this
computer itself are held only by the ssh server's own limits, because Windows Firewall does not filter
this computer's own address (see the lock-out on the next page). So **use `local` unless other computers need to reach SD**, and use a long
Windows password. (Windows OpenSSH
on port 22 has the same property, and no lock-out of Solo's.)

**A Windows account with no password cannot sign in over ssh**, because Windows
refuses a network sign-in for a blank password by default. Give the account a
password first.

## Keys, as an optional extra

**A key never replaces the password; it is another way in.** The SD Core for
Linux server adds its own key on a managed computer, through the API (see
[Managed mode](15-managed-mode.html)), and removes it again if it is asked to.

**No key works until you add one.** Solo's ssh server reads only its own key file, which the
installation creates empty, so nobody can sign in with a key you did not put there. A key
arrives only when you add it, by editing the file (below) or by the SD Core for Linux
server's request through the API, which runs `solo-sshkey.ps1` with `ADD`; a key you set up
elsewhere on this computer does not reach Solo.

**To sign in from your own computer with a key**, add your public key to
`%USERPROFILE%\SDCoreSolo\ssh\authorized_keys` as one line (the file is in your
own folder, so no administrator is needed):

```
ssh-ed25519 AAAA... you@your-computer
```

The server checks the file's permissions (`StrictModes yes`) and refuses a key
file that anyone but you, SYSTEM and the administrators may write to. A file in
your own profile folder has the right permissions as Windows creates it.

**Keys from an earlier version are moved.** Before this version, SD Core Solo
put the server's key in `%USERPROFILE%\.ssh\authorized_keys`. Installing moves
that key into the new file, keeps a copy of your old file beside it as
`authorized_keys.sdcoresolo-backup`, and leaves any key of your own in the old
file alone.

## The cost: no scp or general sftp, and no Windows prompt

**Your ssh sign-in cannot give you a Windows prompt or a general file copy.** The
command is forced, so there is no system file-transfer subsystem left to run and no
shell. That is the accepted cost of landing in SD.

**File transfer is the one way in, and it is closed as delivered.** SD has a small sftp
server of its own for plain-text files. You use it by typing `receive` (to bring files in) or
`send` (to take copies of records out) in your own SD session, then connecting an sftp client
with the same ssh login. It is off twice as delivered: `XFER` in `sd.conf` is 0, and the account's
switch is off (`set.xfer.access`). Turning both on lets a program that knows your Windows password
bring text into your account while you wait in `receive`, and take copies of records out, into one
folder each way and nothing else; there is no shell behind it. See *Moving Files In and Out* in the
User documentation.

**The cost is inbound only.** `scp` or WinSCP running **on** this computer,
connecting outward, is an ssh *client* and is not affected. So copy files by
pulling them from here.

**To reach Windows from an ssh session, use `sh`** inside SD, once the
administrator has turned it on (`set.os.access sh on`) — see
[Operating system access](06b-operating-system-access.html).

## Continued in

[ssh access: the network, the lock-out and the
session](08a-ssh-access-network-and-session.html) — the network, the lock-out,
the session and domain user names
