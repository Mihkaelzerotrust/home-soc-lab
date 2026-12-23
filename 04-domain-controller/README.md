# 04 Domain controller and Windows logging

DC01 runs the domain **corp.local**. A domain controller decides who can sign in and what they can reach, so controlling it means controlling the company. That makes it one of the main targets in an attack and one of the most valuable sources of logs.

## Installing the role

I added Active Directory Domain Services to Windows Server 2022:

<img src="screenshots/01-role-selected.png" alt="Active Directory Domain Services selected" width="520">

Installing the role only copies the software. The server is still an ordinary server at this point, and Server Manager says so with a warning that configuration is required:

<img src="screenshots/02-waiting-for-promotion.png" alt="Server Manager asking for the server to be configured" width="600">

The product ID is shaded. The address shown is a temporary one from the build, and the final address is 192.168.10.10.

## Promoting it

I created a new forest with corp.local as its first domain.

<img src="screenshots/03-new-forest-options.png" alt="Options for the new forest" width="520">

| Option | My choice | Reason |
|---|---|---|
| Functional level | Windows Server 2016 | The highest level this wizard offers |
| DNS server | Yes | Domain members find the domain controller through DNS (Domain Name System) |
| Global Catalog | Yes | The first domain controller in a forest must have it |
| Restore mode password | Set | The only way to sign in if Active Directory itself is broken |

The checks before installation passed with two warnings:

<img src="screenshots/04-prerequisites.png" alt="Prerequisites passed with warnings" width="480">

Neither one was a reason to stop. The first says Windows Server 2022 refuses old, weak encryption, and I have no old machines that need it. The second says no parent zone could be found for corp.local. That is expected, because the name is private and does not exist on the internet.

After the restart the sign in screen offered the domain account:

<img src="screenshots/05-domain-sign-in.png" alt="The domain administrator sign in" width="440">

`CORP\Administrator` confirms that the server is now a domain controller. I also asked it for corp.local from WS01 with `nslookup corp.local 192.168.10.10`, and it answered.

WS01 is not joined to the domain. I kept it standalone, so the local administrator drill in folder 07 works on a true local account.

## Turning on the right logs

A SIEM can only detect what Windows writes down, and by default Windows leaves out much of what an investigation needs. I set the same logging on DC01 and WS01 before connecting either one to a SIEM.

### Audit policy

<img src="screenshots/06-audit-policy.png" alt="Audit categories being turned on" width="600">

These choose which actions are recorded: sign ins and failures, account lockouts, changes to users and groups, programs starting, and changes to the audit policy itself. The last one matters because an attacker may turn logging off before doing anything else.

The first line stops the older style of audit setting from overriding these.

### Full command lines

By default, event 4688 says that a program started and leaves out how it was started. Knowing that PowerShell ran is not much help, because it runs all day. What it was told to do is the evidence. I turned that on, together with a record of the PowerShell code itself, which is event 4104:

<img src="screenshots/07-command-line-logging.png" alt="Command line and script logging enabled" width="620">

I opened Notepad and looked for its event to prove it was working:

<img src="screenshots/08-event-4688.png" alt="Event 4688 with the full command line" width="580">

The last field is the command line, which would have been empty before. It also shows that explorer.exe started it, which is normal when a person opens a program. Word starting PowerShell would need investigating.

### Sysmon

Sysmon is a free Microsoft tool that records far more than Windows does, including network connections and name lookups for each program. I used the SwiftOnSecurity configuration, a well known starting point that filters out routine activity.

<img src="screenshots/09-sysmon-running.png" alt="Sysmon installed and running" width="560">

### Bigger log files

When a Windows log is full, the oldest events are overwritten. With this much extra detail the default size would not last long, so I raised the Security log to 1 GB and the Sysmon and PowerShell logs to 256 MB each. If the connection to the SIEM fails, the events are still on the machine.

## The events I use most

| Event | Meaning | Why I look for it |
|---|---|---|
| 4625 | Failed sign in | Many in a short time suggests password guessing |
| 4732 | Member added to a local group | A new administrator should never be a surprise |
| 4688 and Sysmon 1 | A program started, with its command line | Shows what ran and what started it |
| Sysmon 3 | A program made a network connection | Connects a process to an address |
| 4104 | PowerShell code that ran | Shows the real code, even if the command was encoded |

## References

- [Microsoft: install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Microsoft: what each page of the promotion wizard means](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/ad-ds-installation-and-removal-wizard-page-descriptions)
- [Microsoft: advanced audit policy settings](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)
- [Microsoft: command line process auditing (event 4688)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/component-updates/command-line-process-auditing)
- [Microsoft: events to monitor](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)
- [Microsoft: Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [SwiftOnSecurity Sysmon configuration](https://github.com/SwiftOnSecurity/sysmon-config)
