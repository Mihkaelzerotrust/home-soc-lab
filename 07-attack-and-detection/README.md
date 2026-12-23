# 07 Attack and detection

On 22 November 2026 I ran four attack drills and followed each one through both SIEMs. They were harmless tests on my own machines, and I treated what came back as if I did not know the cause. All times are UTC.

| Time | Event |
|---|---|
| 03:39 | Kali scans the LAN and SERVERS zones |
| 03:45 to 03:48 | Six wrong passwords against DC01 |
| 03:54 | New account created on WS01 and made an administrator |
| About 03:55 | Encoded PowerShell on WS01 |
| 04:01 | Sentinel alert: New local administrator |
| 04:03 | Sentinel alert: Encoded PowerShell |
| 04:14 and 04:19 | Sentinel alerts: Password guessing |
| 04:28 to 04:33 | All four incidents reviewed and closed |

## Drill 1: scanning the network

An attacker who has just got in needs to know what else is there. From Kali:

```
sudo nmap -sS 192.168.1.0/24 192.168.10.0/24
```

<img src="screenshots/01-scan-from-kali.png" alt="The scan and its results" width="560">

It found one machine, DC01, with 11 open ports. The combination of 88 (Kerberos), 389 (LDAP) and 445 (file sharing) gives it away as a domain controller, so in under a minute the attacker knows which machine matters most.

**What the firewall recorded**

```
index=pfsense filterlog "192.168.66.100,192.168.10.10" | head 20
```

<img src="screenshots/02-scan-in-splunk.png" alt="The scan in the firewall logs" width="680">

One address tried port after port on DC01 within the same second. That pattern is the detection. No single line here is suspicious, and together they can only be a scan.

**What Sentinel recorded:** nothing. It has no firewall logs, so this drill did not raise an alert there.

## Drill 2: guessing a password

I tried six wrong passwords against DC01 from WS01, with an account that does not exist:

<img src="screenshots/03-guessing-command.png" alt="Six wrong passwords in a loop" width="680">

The query behind my rule found them:

<img src="screenshots/04-failures-in-sentinel.png" alt="Six failures from WS01 against DC01" width="680">

One row answers the first questions an analyst would ask: where it came from (192.168.1.50), what it was aimed at (DC01), when, and how many times.

**A result in Splunk that could have misled me**

```
index=wineventlog EventCode=4625 | stats count by host, Account_Name
```

<img src="screenshots/05-failures-in-splunk.png" alt="Two rows of six" width="680">

This looks like twelve failures. There were six. Event 4625 holds two account names, the account making the request and the account being signed in to, and Splunk counts the event once under each. The row marked with a dash is the empty first name. The total above the table, 6 events, is the correct figure. I would report six.

## Drills 3 and 4: a new administrator and a hidden command

<img src="screenshots/06-admin-and-encoded.png" alt="Creating an administrator, then running encoded PowerShell" width="640">

**The new administrator.** I created an account called labtest and added it to Administrators. An attacker does this to keep a way in, so that changing the stolen password does not remove them. The password I used is shaded, and I deleted the account after the drill.

**The encoded command.** I converted a harmless line into Base64 and ran it with `-EncodedCommand`. All it does is print two words, but in the log the command is an unreadable string, which is the effect an attacker wants.

## What Sentinel caught

<img src="screenshots/07-four-alerts.png" alt="The four alerts" width="680">

All three detections fired. Password guessing fired twice for the same six attempts, and the reason is in [folder 08](../08-issues-and-fixes).

Each alert opened an incident:

<img src="screenshots/08-four-incidents.png" alt="The four incidents" width="680">

I took New local administrator first. It has the highest severity, and if it had been real, the attacker would have had full control of that machine while I read about failed sign ins.

For each one I confirmed what happened, matched it to the drill, and closed it with a note giving the cause and confirming the clean up:

<img src="screenshots/09-incident-closed.png" alt="The incident closed" width="640">

## What each tool could see

| Drill | Sentinel | Splunk |
|---|---|---|
| Network scan | Not seen, it has no firewall logs | Clear in the firewall logs |
| Password guessing | Alert | Found by search |
| New administrator | Alert | Logs collected, not searched in this test |
| Encoded PowerShell | Alert | Logs collected, not searched in this test |

The scan is the gap that matters most. It came six minutes before the first password attempt, so it was the earliest chance to stop the attack, and it was the one drill with no alert.

## Mapping to MITRE ATT&CK

| Drill | Technique |
|---|---|
| Network scan | [T1046 Network Service Discovery](https://attack.mitre.org/techniques/T1046/) |
| Password guessing | [T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/) |
| New local account | [T1136.001 Create Account: Local Account](https://attack.mitre.org/techniques/T1136/001/) |
| Added to Administrators | [T1098.007 Additional Local or Domain Groups](https://attack.mitre.org/techniques/T1098/007/) |
| Encoded PowerShell | [T1059.001 PowerShell](https://attack.mitre.org/techniques/T1059/001/) and [T1027.010 Command Obfuscation](https://attack.mitre.org/techniques/T1027/010/) |

## If these had been real

| Drill | First question | Response |
|---|---|---|
| Network scan | What is 192.168.66.100, and should it be on the network? | Isolate it, then check what it reached |
| Password guessing | Did any attempt succeed? | Look for a successful sign in after the failures, then investigate the source machine |
| New administrator | Who created it, and is there an approved change? | Disable the account, then find out how its creator had the rights |
| Encoded PowerShell | What does the command say once decoded? | Decode it, check which program started it, and isolate the machine if it is malicious |

## Next

- Write a port scan detection, to close the gap from drill 1.
- Tune the password guessing rule so that one burst of failures raises one alert.

## References

- [Nmap: port scanning techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [Microsoft: event 4625, an account failed to log on](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625)
- [Microsoft: event 4732, a member was added to a local group](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4732)
- [NIST: Special Publications, including SP 800-61 on incident response](https://csrc.nist.gov/publications/sp)
