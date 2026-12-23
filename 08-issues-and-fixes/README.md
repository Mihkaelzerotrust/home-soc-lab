# 08 Issues and fixes

The main problems from this build. For each one I have set down what I saw, how I worked out the cause, what I changed, and a page that covers it.

| # | Issue | Cause |
|---|---|---|
| 1 | Sysmon logs missing from one machine | The forwarder had no permission to read them |
| 2 | Firewall traffic missing from the logs | Default rules matched first and did not log |
| 3 | Suricata would not install | pfSense was a version behind its package repository |
| 4 | Splunk server would not trust its time source | Unreachable preferred servers were blocking the good one |
| 5 | Late and duplicate alerts in Sentinel | Logs arrive after a delay, and overlapping search windows |
| 6 | The Suricata test site had gone | The domain had expired |
| 7 | The same event looked hours apart | Machines were set to different time zones |
| 8 | Splunk ran out of disk space twice | A small temporary area, then an unused half of the disk |
| 9 | IPv6 failed on the new zones | The address block was too small to divide |

## 1. Sysmon logs missing from one machine

**What I saw.** Two machines sending to two indexes should give four rows. I had three, and WS01 had no Sysmon data.

```
index=wineventlog OR index=sysmon | stats count by index, host
```

<img src="screenshots/01-three-rows.png" alt="Sysmon missing for WS01" width="660">

**Working it out.** The Security log from WS01 was arriving. That one fact ruled out the network, the firewall, the port and the forwarder service, because they were all working for the other log. The fault had to be specific to Sysmon on that machine, so I went to the forwarder's own log:

<img src="screenshots/02-error-code-5.png" alt="The forwarder reporting errorCode=5" width="640">

Error 5 in Windows is access denied. The forwarder runs under its own limited account, and that account was not allowed to read the Sysmon log.

**The fix.** One suggested fix for missing events was to reinstall the forwarder as Local System. That would have worked, but Local System has full control of the machine, and a program that only reads logs does not need it. If an attacker took over the forwarder, they would take over the workstation. I added its account to Event Log Readers, a group that can read logs and do nothing else:

<img src="screenshots/03-permission-fix.png" alt="Giving the forwarder read access" width="620">

**The result.** All four rows appeared.

<img src="screenshots/04-four-rows.png" alt="All four rows present" width="660">

DC01 did not need this change.

**What I took from it.** No tool raised a warning. The machine looked healthy while its most useful log was missing, and I only found out because I knew how many rows to expect. In a real company I would want an alert for any source that goes quiet.

*Covered in:* [Splunk Community: Sysmon events not getting indexed](https://community.splunk.com/t5/Getting-Data-In/Sysmon-events-not-getting-indexed/m-p/658386) and [Splunk documentation: the least privileged user](https://docs.splunk.com/Documentation/Forwarder/9.4.2/Forwarder/InstallaWindowsuniversalforwarderfromaninstaller)

## 2. Firewall traffic missing from the logs

**What I saw.** WS01 was browsing the internet through pfSense, and the firewall log had almost no trace of it.

**Working it out.** I looked at the rule list as it came:

<img src="screenshots/05-default-rules.png" alt="The default LAN rules" width="660">

The States column answers it. The default rule had passed 113 MB of traffic. It allows the LAN to go anywhere and it does not log. pfSense stops at the first match, so any rule I added below it would never have been reached.

**The fix.** I disabled both default rules, wrote my own list, and turned on logging for the rules that matter.

**The result.** Every allowed and blocked connection now names the rule that decided it. The counters in a rule list are worth reading along with the rules, because a rule with no traffic may be one that can never match.

*Covered in:* [pfSense documentation: rule methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html)

## 3. Suricata would not install

**What I saw.** The package failed within seconds:

<img src="screenshots/06-install-failed.png" alt="The Suricata installation failing" width="620">

**Working it out.** The message gives the reason. The online package repository had moved to a newer version of PHP, the language the pfSense pages are written in. My firewall was still on 2.6.0. The packages on offer were built for a version I did not have, so pfSense refused, which was the right thing to do.

**The fix.** The firewall had to be upgraded first. It is the one machine every other machine depends on, so I saved the configuration and took a snapshot before I touched it. Then I moved it from 2.6.0 to 2.7.0:

<img src="screenshots/07-upgrade.png" alt="Upgrading pfSense to 2.7.0" width="600">

**The result.** The same installation then completed.

<img src="screenshots/08-installed.png" alt="Suricata installed" width="620">

*Covered in:* [Netgate forum: packages fail with a new PHP major version](https://forum.netgate.com/post/1146838)

## 4. Splunk server would not trust its time source

**What I saw.** I had pointed Ubuntu at pfSense for the time, and it still reported that it was not synchronised:

<img src="screenshots/09-not-synchronised.png" alt="Ubuntu not synchronised" width="520">

**Working it out.** The first column of the source list explains it. The line for `_gateway`, which is pfSense, has a reach of 377, so it was answering every time. The mark beside it is a minus sign, which means the server was heard and then not used.

All the other lines are Ubuntu's own time servers, with a reach of 0. They use a secured version of the time protocol that needs port 4460, and my firewall does not allow it. Ubuntu also marks them as preferred. So the machine was holding out for servers it could never reach and passing over the one that worked.

**The fix.** Opening another port would have been one answer, but the design is for this server to take its time from the firewall. I removed the outside servers from Ubuntu's list instead:

```
sudo mv /etc/chrony/sources.d/ubuntu-ntp-pools.sources /etc/chrony/ubuntu-ntp-pools.sources.disabled
sudo systemctl restart chrony
```

**The result.** pfSense is now marked with a star, which means selected, and the clock is within a few millionths of a second of it.

<img src="screenshots/10-synchronised.png" alt="Ubuntu synchronised to pfSense" width="520">

This one matters more than it looks. This is the server that stores the logs, and if its clock drifts, every timeline built from it is wrong.

*Covered in:* [Ubuntu: synchronise time using chrony](https://ubuntu.com/server/docs/how-to/networking/chrony-client/)

## 5. Late and duplicate alerts in Sentinel

**What I saw.** I ran my attack drills and no alerts appeared. When password guessing did arrive, it was about half an hour late, and it came twice for the same six attempts.

**Working it out.** I ran the rule's query by hand and it found the failures, so the logic was sound and the events were there. That left timing. The rule ran every 5 minutes and looked back 5 minutes. It goes by when an event **happened**, and events take time to reach the cloud. One that takes 7 minutes to arrive is already too old when the rule next runs, so it is missed.

**What I changed.** I made the password guessing rule look back 30 minutes:

<img src="screenshots/11-lookback.png" alt="The rule looking back 30 minutes" width="560">

**The result, stated carefully.** The alerts came through, but I cannot say this change is what did it. The other two rules still had their original setting and they fired as well, only sooner. The delay alone could explain what I saw.

The change also has a cost. With a 30 minute window checked every 5 minutes, the same event is examined several times, and that is the likely reason for the duplicate.

**What I would do next.** Filter on the time an event arrived as well as the time it happened. Late events are then caught, and each one is only examined once.

*Covered in:* [Microsoft: handle ingestion delay in scheduled analytics rules](https://learn.microsoft.com/azure/sentinel/ingestion-delay)

## 6. The Suricata test site had gone

**What I saw.** A common way to test Suricata is to open a page on testmynids.org, which returns text that looks like a hacked server answering. I opened it and no alert came.

**Working it out.** Before blaming Suricata, I looked at what the site had actually sent back:

<img src="screenshots/12-domain-for-sale.png" alt="The test domain is now for sale" width="640">

The domain had expired and was for sale. The text that should trigger the alert was not there, so Suricata was right to stay quiet.

**The fix.** I built the same test inside the lab. Kali served a page with the text the signature looks for:

<img src="screenshots/13-test-page.png" alt="Creating the test page on Kali" width="560">

That line is what Linux prints when the root user asks who they are. Seeing it cross a network suggests that someone is running commands on a server they have taken over. I requested the page from WS01, so that it had to pass through the firewall:

```
curl.exe -v http://192.168.66.100/index.html
```

**The result.**

<img src="screenshots/14-test-alert.png" alt="The alert raised by the test" width="660">

The first line is the alert I was after, **GPL ATTACK_RESPONSE id check returned root**. The test no longer depends on someone else's website, and I can repeat it after any change.

It also showed me why the firewall and Suricata are both needed. The firewall passed this traffic, because a rule allows it. Suricata looked inside and flagged it.

*Covered in:* [Security Onion documentation: testing Suricata](https://docs.securityonion.net/en/3/main/suricata/) and [Suricata documentation: rules format](https://docs.suricata.io/en/latest/rules/intro.html)

## 7. The same event looked hours apart

**What I saw.** When I lined up logs from different machines, the times did not match.

**Working it out.** The clocks were correct, but the time zones were different. DC01 was set to Pacific time:

<img src="screenshots/15-pacific-time.png" alt="DC01 set to Pacific time" width="520">

It reads 8:54 in the morning when it was 16:54 in the UK. Kali was on New York time. My first scan shows the effect: nmap says it began at 19:18 on 18 November, while pfSense and Suricata recorded it just after midnight on the 19th. Read quickly, that looks like two scans on two different days.

**The fix.** One standard for every machine:

```
Set-TimeZone -Id "GMT Standard Time"
sudo timedatectl set-timezone Europe/London
```

**The result.** Times can be compared directly. Sentinel stores everything in UTC, so I still write the time zone on any timeline I produce.

*Covered in:* [NIST: log management publications, including SP 800-92](https://csrc.nist.gov/Projects/log-management/publications)

## 8. Splunk ran out of disk space twice

**What I saw.** The download stopped at 42 percent with "Disk quota exceeded":

<img src="screenshots/16-download-failed.png" alt="The download failing" width="620">

**Working it out, part one.** I had been saving to `/tmp`. The output shows it is a `tmpfs`, which means it lives in memory, and it was only 798 MB. The file is 1.5 GB, so it was never going to fit. I downloaded it to my home folder and that worked.

**Working it out, part two.** The installation then failed with no space left. The machine had been given 24 GB, and the system could see only 11 GB. The rest was there but had never been assigned:

<img src="screenshots/17-unused-space.png" alt="11 GB used and 11 GB free" width="600">

The Ubuntu installer had put half of the space in the root volume and left the other half free.

**The fix.** Because the disk used LVM, I could extend it while the server was running:

<img src="screenshots/18-volume-extended.png" alt="The volume extended to 22 GB" width="640">

The `-r` option resizes the file system in the same step. The root volume went from 11 GB to 22 GB and Splunk installed. A log server only ever needs more space, so storage is worth checking before anything goes on one.

*Covered in:* [Ubuntu: managing logical volumes](https://ubuntu.com/server/docs/how-to/storage/manage-logical-volumes/) and [Ubuntu bug report: /tmp held in memory](https://bugs.launchpad.net/ubuntu/+source/systemd/+bug/2069834)

## 9. IPv6 failed on the new zones

**What I saw.** pfSense rejected the settings when I set up the first new zone:

<img src="screenshots/19-ipv6-error.png" alt="IPv6 Prefix ID is out of range" width="580">

**Working it out.** Each zone needs its own slice of the IPv6 block that pfSense receives on the WAN, and the Prefix ID is the number of the slice. "Out of range" meant I was asking for a slice that did not exist, because the block was too small to be divided.

**The fix.** I set the WAN to request a larger block, size 56, which can be split into 256 networks. Each zone then takes its own.

*Covered in:* [Netgate forum: prefix delegation to multiple interfaces](https://forum.netgate.com/topic/168650/prefix-delegation-to-multiple-interfaces)

## What these had in common

- **Use what works to narrow down what does not.** One log arriving from WS01 ruled out most of the possible causes in a minute.
- **Read the tool's own log or status first.** The answer to issues 1, 3 and 4 was already on the screen.
- **Choose the smaller permission.** Twice the easy fix was to give more access, and twice there was a better one.
- **Say what is proven and what is not.** The alerts in issue 5 now arrive, and I have only claimed what the evidence supports.
