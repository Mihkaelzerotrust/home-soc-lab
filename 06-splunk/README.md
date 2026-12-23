# 06 Splunk

Sentinel shows me what happened on the Windows machines. It does not receive the firewall logs, so it cannot show me what crossed the network. Splunk fills that gap. It takes the same Windows logs and adds the firewall and Suricata.

| Source | How it arrives | Port | Goes to |
|---|---|---|---|
| WS01 and DC01, Security, System and PowerShell 4104 | Splunk Universal Forwarder | 9997 TCP | `wineventlog` |
| WS01 and DC01, Sysmon | Splunk Universal Forwarder | 9997 TCP | `sysmon` |
| pfSense and Suricata | Syslog | 5514 UDP | `pfsense` |

## The server

Splunk runs on Ubuntu, alone in the SIEM zone. It runs as its own limited user and not as root, so a flaw in Splunk would not hand over the whole server. I also registered it as a service:

<img src="screenshots/01-service-running.png" alt="Splunk running as a service" width="680">

It is active, and enabled so that it starts at every boot.

### A second firewall

pfSense already filters traffic to this machine. I turned on Ubuntu's own firewall, ufw (Uncomplicated Firewall), as well, so that one wrong rule on pfSense would not expose the logs.

<img src="screenshots/02-server-firewall.png" alt="Four ports open on the server" width="480">

| Port | Reason |
|---|---|
| 22 | Managing the server |
| 8000 | The Splunk web page |
| 9997 | Logs from the Windows forwarders |
| 5514 UDP | Logs from pfSense |

Port 22 went in first. I was connected through it, so turning the firewall on without that rule would have cut me off.

## Keeping the logs apart

I made one index for each kind of log. A search that names its index reads only that data, which keeps it fast. It also means each kind of log can be kept for a different length of time later. Sysmon produces far more than the Security log, for example.

I installed the Splunk add ons for Windows and Sysmon at the same stage. They split each event into named fields, so I can search for a user or a command line and not for loose text.

## Windows logs

The forwarder is a small agent on each Windows machine. It sends nothing until `inputs.conf` tells it what to read:

<img src="screenshots/03-inputs-conf.png" alt="What the forwarder reads and where each log goes" width="560">

The whitelist line keeps only event 4104 from the PowerShell log, for the same reason as in Sentinel.

WS01 sent its Security log straight away, and its Sysmon log did not arrive at all. The cause and the fix are the first issue in [folder 08](../08-issues-and-fixes).

## Firewall logs

pfSense cannot run a forwarder, so it sends its logs as syslog. I opened a UDP input on Splunk and pointed pfSense at it:

<img src="screenshots/04-pfsense-remote-logging.png" alt="pfSense sending its logs to Splunk" width="580">

The standard syslog port is 514. Linux only lets root use ports below 1024, and Splunk does not run as root, so I used 5514.

Then I checked what was arriving:

```
index=pfsense | head 20
```

<img src="screenshots/05-firewall-logs.png" alt="Firewall log lines in Splunk" width="680">

Each filterlog line is a list of values separated by commas. Reading along one, I can find the interface, whether it was passed or blocked, the protocol, then the source and destination with their ports.

One limitation is worth knowing. UDP does not check that a message arrived. If Splunk is down, the firewall logs from that time are lost, while the Windows forwarders wait and catch up. So a gap in the firewall logs does not mean the network was quiet.

## A first look at what runs on a machine

```
index=sysmon EventCode=1
| table _time host User Image CommandLine
```

<img src="screenshots/06-programs-started.png" alt="Programs started, with their command lines" width="680">

This is where I start when I want to know what a machine has been doing. Most of it is routine, such as updaters and scheduled tasks. Learning what routine looks like is what makes an unusual entry stand out. The User column is shaded.

## References

- [Splunk documentation: install a Windows universal forwarder](https://docs.splunk.com/Documentation/Forwarder/latest/Forwarder/InstallaWindowsuniversalforwarderfromaninstaller)
- [Splunk documentation: monitor Windows event log data](https://docs.splunk.com/Documentation/Splunk/latest/Data/MonitorWindowseventlogdata)
- [Splunk documentation: get data from TCP and UDP ports](https://docs.splunk.com/Documentation/Splunk/latest/Data/Monitornetworkports)
- [Splunk documentation: run Splunk as a non root user](https://docs.splunk.com/Documentation/Splunk/9.3.2/Installation/RunSplunkasadifferentornon-rootuser)
- [Ubuntu: firewall (ufw)](https://ubuntu.com/server/docs/how-to/security/firewalls/)
- [NIST: log management publications, including SP 800-92](https://csrc.nist.gov/Projects/log-management/publications)
