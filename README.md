# Home SOC Lab

A segmented company network behind a pfSense firewall, with an Active Directory domain controller, two SIEMs and an attacker machine. SOC stands for Security Operations Centre, and SIEM for Security Information and Event Management.

I built it to run attacks against my own systems, see what each one leaves behind in the logs, and practise working from an alert back to its cause.

## What the lab does

There are five virtual machines in VMware Workstation. Each one sits alone in its own network zone, and pfSense is the only path between zones. When one machine talks to another, a firewall rule decides whether it is allowed and a log line records it.

The Windows machines send their logs to Microsoft Sentinel and to Splunk. The firewall and its intrusion detection system send theirs to Splunk. That gives me the same attack from two sides, what happened on the machine and what crossed the network.

```mermaid
flowchart TB
    NET((Internet)) --- WAN
    subgraph FW[pfSense firewall with Suricata]
        WAN[WAN]
    end
    FW --- LAN[LAN<br/>192.168.1.0/24<br/>WS01, Windows 11]
    FW --- SRV[SERVERS<br/>192.168.10.0/24<br/>DC01, domain controller]
    FW --- SIEM[SIEM<br/>192.168.20.0/24<br/>Ubuntu, Splunk]
    FW --- ATK[ATTACK<br/>192.168.66.0/24<br/>Kali Linux]
    LAN -. Windows logs .-> AZ[(Microsoft Sentinel)]
    SRV -. Windows logs .-> AZ
```

| Machine | Role | Zone | Address |
|---|---|---|---|
| pfSense | Firewall and router, with Suricata watching the traffic | All of them | The .1 address in each |
| WS01, Windows 11 | Workstation and the only admin PC | LAN | 192.168.1.50 |
| DC01, Windows Server 2022 | Domain controller for corp.local | SERVERS | 192.168.10.10 |
| Ubuntu Server | Splunk | SIEM | 192.168.20.20 |
| Kali Linux | Attacker, used only for tests | ATTACK | 192.168.66.100 to 199 |

These are private lab addresses and are not reachable from the internet.

## Where to look

| Folder | What is in it |
|---|---|
| [01-network-design](01-network-design) | The zones, and how I made sure nothing could go around the firewall |
| [02-machine-builds](02-machine-builds) | How each machine was built |
| [03-pfsense-firewall](03-pfsense-firewall) | Aliases, rules, Suricata, admin lock down and testing |
| [04-domain-controller](04-domain-controller) | Promoting DC01 and turning on the logging the detections need |
| [05-microsoft-sentinel](05-microsoft-sentinel) | Collecting the logs in Azure and writing three detections |
| [06-splunk](06-splunk) | Building the Splunk server and bringing in Windows and firewall logs |
| [07-attack-and-detection](07-attack-and-detection) | Four attack drills followed through both SIEMs |
| [08-issues-and-fixes](08-issues-and-fixes) | The problems I hit, how I traced each cause and what I changed |

For the short version, read folders 07 and 08.

## What I took from it

- **Segmentation helps with detection as well as control.** With each machine in its own zone, every attempt to reach another one left a line in the firewall log.
- **One SIEM did not see everything.** Sentinel raised alerts for the three Windows attacks and nothing for the network scan. The scan only appeared in the firewall logs in Splunk.
- **A quiet log is not proof that nothing happened.** The Sysmon log from WS01 was missing at one point and no tool raised a warning.

## Safety precautions

| Level | What I did |
|---|---|
| Host | My own computer has no network adapter in any inside zone, so the lab has no way around the firewall |
| Internet | The WAN has no pass rules, so nothing outside can start a connection in |
| Between zones | Every rule list ends in a deny that is logged. Servers cannot start connections to PCs, and Splunk cannot start connections to any inside machine |
| Firewall | Only WS01 can manage it. The default admin account is disabled and SSH is off |
| Splunk server | It has its own firewall behind pfSense, and Splunk runs as a limited user and not as root |
| Attacks | Fake accounts and harmless commands only, against machines I own. The test account was deleted afterwards |
| Recovery | A snapshot of all five machines after each phase, and an encrypted copy of the firewall configuration |
| This repository | Passwords, keys, account IDs and my public address are shaded or left out. The firewall configuration is not here, because it holds password hashes and certificates |
