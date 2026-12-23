# 03 pfSense firewall and Suricata

With each machine in its own zone, the firewall decides what they can do to each other. I worked on least privilege, which means each zone gets the traffic it needs to do its job and everything else is blocked and logged.

Two facts about pfSense shaped every list below. A rule belongs to the zone the traffic **comes from**, and pfSense stops at the **first rule that matches**. The order therefore matters as much as the rules.

## Aliases

An alias is a name that stands for a set of addresses or ports. I created twelve before writing any rules, six for addresses and six for ports.

<img src="screenshots/01-aliases-addresses.png" alt="The six address aliases" width="640">

<img src="screenshots/02-aliases-ports.png" alt="The six port aliases" width="640">

There are two reasons to do it this way. If the Splunk server ever moves, I change one alias and every rule follows. A rule that says ADMIN_HOSTS to SIEM_HOST on SPLUNK_WEB can also be checked by reading it, while a row of numbers cannot.

PRIVATE_NETS does the most work. It covers every private address range, so one block rule stops a zone from reaching any other inside network, including any I add later.

## LAN rules, for WS01

<img src="screenshots/03-rules-lan.png" alt="The LAN rule list" width="680">

The list works from most specific to most general:

1. **Protect the firewall.** WS01 can open the pfSense page and use it for names and time. Every other connection to the firewall itself is blocked.
2. **Allow the exceptions.** WS01 may use domain services on DC01, send logs to Splunk, open the Splunk page, and manage the servers by SSH and Remote Desktop.
3. **Block the rest of the inside.** Any other connection to a private address stops here.
4. **Allow the internet.** Web browsing and ping.
5. **Deny everything else**, and log it.

Step 3 has to come before step 4. The web rule allows ports 80 and 443 to any address, and that includes inside ones. If it came first, WS01 could use it to open web pages on the servers.

One rule is there only for the lab. WS01 can connect to Kali, so I can test a compromised machine calling back to an attacker. It is labelled LAB ONLY, and a real company would not have it.

The two faded rules at the top are the ones pfSense ships with. They allow the LAN to go anywhere, so I disabled them. [Folder 08](../08-issues-and-fixes) covers what they were hiding.

## SERVERS rules, for DC01

<img src="screenshots/04-rules-servers.png" alt="The SERVERS rule list" width="680">

The idea behind this list is that **servers answer, they do not ask**. A workstation connects to a domain controller all day. A domain controller has very little reason to open a connection to a workstation, so if it tries, that is a warning sign in itself. The fourth rule blocks it and logs it.

The rule that lets DC01 send logs to Splunk sits just above that block. Splunk is on a private address too, so with the order reversed the logs would never arrive.

## SIEM rules, for Splunk

<img src="screenshots/05-rules-siem.png" alt="The SIEM rule list" width="680">

Splunk receives logs and has no need to contact any other machine in the lab, so all inside connections from it are blocked. If the server were ever compromised, the attacker would be stuck there. Outbound web access stays open for updates.

## ATTACK rules, for Kali

<img src="screenshots/06-rules-attack.png" alt="The ATTACK rule list" width="680">

The third rule is open on purpose. It lets Kali reach the whole lab and logs every connection. I am working from the assumption that the attacker is already inside, because the question I want to answer is what I would see. The rule above it keeps Kali away from the firewall itself.

## WAN rules

<img src="screenshots/07-rules-wan.png" alt="No rules on the WAN" width="600">

There are none. pfSense blocks all incoming connections on an interface with no pass rules, which is exactly what I want on the outside.

## Suricata

The firewall rules work on addresses and ports. They cannot tell an ordinary web page from an attack that arrives on the same port. Suricata is an IDS (Intrusion Detection System), and it reads the traffic itself and compares it with known attack patterns.

I used three free sources that update every 12 hours: Emerging Threats Open for attack patterns, Feodo Tracker for known botnet servers, and the ABUSE.ch list of bad certificates.

### Telling it which side is home

This setting matters more than any other here. Many attack patterns only match traffic going from outside to home. By default pfSense counts every network attached to it as home, and that would include Kali. The attacker would be treated as a trusted machine and much of what it did would be ignored.

I made a list called HOME_LAB that contains only the three company networks, and set it as Home Net:

<img src="screenshots/08-suricata-home-net.png" alt="Home Net set to my own list" width="620">

Kali is not on the list, so Suricata treats it as an outsider.

### Where it runs

<img src="screenshots/09-suricata-interfaces.png" alt="Suricata running on three interfaces" width="640">

It watches the ATTACK, LAN and WAN interfaces. Blocking is disabled, so it raises an alert and lets the traffic continue. I chose that because I want to see each drill from start to finish. In production I would tune it in this mode first, then turn blocking on once the false alarms were under control.

## Locking down the firewall itself

A firewall is only as strong as its own login.

| Change | Why |
|---|---|
| My own administrator account, with the default one disabled | admin exists on every pfSense, so an attacker already knows half the login |
| Session ends after 30 minutes idle | The default is 4 hours, which is a long time to leave a firewall open |
| Console asks for a password | Access to the machine should not mean access to the settings |
| SSH switched off | I do not use it, so it is one less way in |
| Anti lockout rule switched off | It lets any LAN machine reach the login page, whatever my own rules say |

<img src="screenshots/10-default-admin-disabled.png" alt="The default admin account disabled" width="620">

The anti lockout rule needed some care. It exists to stop administrators from shutting themselves out. I made sure my own rule for WS01 was working before I turned it off.

I then took an encrypted backup of the configuration. That file holds password hashes and certificates, so it is stored away from the lab and is not in this repository.

## Keeping the clocks together

An investigation depends on putting events from different machines in the right order, and that only works if the clocks agree. pfSense gets its time from the internet, and the other machines get theirs from pfSense.

<img src="screenshots/11-ws01-time-source.png" alt="WS01 taking its time from pfSense" width="540">

The source is 192.168.1.1, which is pfSense. DC01 shows its own gateway in the same way. Ubuntu took more work, which is covered in [folder 08](../08-issues-and-fixes). Kali is left out on purpose, because its rules do not allow time requests.

## Testing the rules

A rule list that looks right can still be wrong, so I tested connections that should work and connections that should fail, then found each one in the firewall log.

| From | Test | Expected | Result |
|---|---|---|---|
| WS01 | Open a website | Allowed | Passed by Web Out |
| WS01 | Ask Google's name server directly | Blocked | Timed out, Default Deny |
| WS01 | DC01 on port 445 | Allowed | Passed by Domain Services |
| WS01 | Splunk server on port 22 | Allowed | Passed by Remote Desktop and SSH |
| DC01 | WS01 on port 3389 | Blocked | Failed, Servers never start connections to PCs |
| Kali | The pfSense page | Blocked | Never loaded, Kali may not touch pfsense |

### The two that should work

<img src="screenshots/12-allowed-tests.png" alt="WS01 reaching DC01 and Splunk" width="600">

Both report `TcpTestSucceeded : True`. The admin PC can reach the servers on the ports I allowed.

### The server that should not reach a PC

<img src="screenshots/13-blocked-test.png" alt="DC01 failing to reach WS01" width="600">

DC01 tried Remote Desktop to WS01 and failed. A failure on its own proves little, because WS01 could simply have been switched off. The firewall log gives the actual reason:

<img src="screenshots/14-log-server-blocked.png" alt="The firewall log naming the rule that blocked DC01" width="640">

Each attempt on port 3389 was stopped by the rule named "Servers never start connections to PCs". If this were not a test, these lines would be the start of an investigation into DC01.

### What normal traffic looks like

<img src="screenshots/15-log-normal-traffic.png" alt="Web traffic passing and being denied" width="640">

At first glance it looks as if some web traffic is failing. The blocked lines are all UDP on port 443. Modern browsers try a faster protocol over UDP first, called QUIC, and my rule allows web traffic over TCP only. The browser falls back to TCP and the page still opens. It is a useful example of a block that is not an attack.

### The attacker scanning the lab

I scanned the LAN and SERVERS zones from Kali:

```
sudo nmap -sS 192.168.1.0/24 192.168.10.0/24
```

<img src="screenshots/16-first-scan.png" alt="The first nmap scan" width="560">

It checked 512 addresses in 13 seconds and found DC01 with 12 open ports. WS01 did not appear, because its own Windows Firewall ignored the probes. The firewall log recorded the same scan:

<img src="screenshots/17-log-scan.png" alt="One source, many ports, one second" width="640">

All of these share one second, one source and one target, and only the port changes. That is a tool at work, not a person. Suricata reached the same conclusion from the traffic:

<img src="screenshots/18-suricata-scan-alerts.png" alt="Suricata alerts from the scan" width="660">

It named the services Kali was probing for, which were Oracle, Microsoft SQL, PostgreSQL, MySQL and VNC. The alerts at the bottom are worth noticing too. Suricata had already flagged Kali before the scan, when it asked for an address and gave its hostname as kali.

## Snapshots

<img src="screenshots/19-snapshots.png" alt="Restore points for pfSense" width="480">

I took a restore point before the build, before the pfSense upgrade, and once everything here had passed its tests.

## References

- [pfSense documentation: firewall fundamentals](https://docs.netgate.com/pfsense/en/latest/firewall/fundamentals.html)
- [pfSense documentation: rule methodology, including the anti lockout rule](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html)
- [pfSense documentation: alias configuration](https://docs.netgate.com/pfsense/en/latest/firewall/aliases-config.html)
- [pfSense documentation: isolating internal networks](https://docs.netgate.com/pfsense/en/latest/recipes/example-basic-configuration.html)
- [pfSense documentation: admin access](https://docs.netgate.com/pfsense/en/latest/config/advanced-admin.html)
- [Suricata documentation: suricata.yaml, including HOME_NET](https://docs.suricata.io/en/latest/configuration/suricata-yaml.html)
- [Suricata documentation: rules format](https://docs.suricata.io/en/latest/rules/intro.html)
- [Netgate forum: Home Net and Pass Lists in Suricata](https://forum.netgate.com/post/810830)
- [NIST: protecting information systems with firewalls](https://csrc.nist.gov/csrc/media/publications/shared/documents/itl-bulletin/itlbul2009-10.pdf)
