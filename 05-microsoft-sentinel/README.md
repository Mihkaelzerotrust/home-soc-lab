# 05 Microsoft Sentinel

Sentinel is Microsoft's cloud SIEM (Security Information and Event Management). I used it for the Windows side of the lab, collecting the logs, writing detections on top of them, and handling the incidents they raise.

## Getting the logs to Azure

WS01 and DC01 run on my own hardware, so Azure does not know they exist. Four parts connect them:

| Part | Its job |
|---|---|
| Azure Arc | Gives each machine an identity in Azure |
| Azure Monitor Agent | Runs on the machine and sends the logs |
| Data collection rule | Decides which logs from which machines |
| Log Analytics workspace | Stores the logs, with Sentinel working on top |

I onboarded both machines with Azure Arc first:

<img src="screenshots/01-azure-arc.png" alt="Both machines connected through Azure Arc" width="720">

Two columns matter here. **Connected** means Arc is working. **Installed**, under Monitoring extension, means the agent that sends the logs is on the machine too. A machine can be connected and still send nothing if that second part is missing.

## Choosing what to collect

I wrote two data collection rules. The first takes the full Windows Security log from both machines:

<img src="screenshots/02-dcr-machines.png" alt="Both machines selected in the rule" width="380">

The second takes Sysmon, and from the PowerShell log only event 4104:

<img src="screenshots/03-dcr-sysmon.png" alt="Sysmon and PowerShell 4104 selected" width="420">

Sentinel charges by the amount of data stored, so I collected what a detection or an investigation would use. The PowerShell log is a good example. Most of it is routine, and 4104 is the part that shows the code.

## Checking the data before trusting it

A detection on an empty table never fires. So I confirmed that data was arriving before I relied on any rule.

The Heartbeat table shows whether each agent is alive:

```kusto
Heartbeat | take 10
```

<img src="screenshots/04-heartbeat.png" alt="Both agents reporting" width="680">

Both machines report about once a minute. The shaded columns hold machine identifiers and my public address.

Next I checked that the Sysmon events were there, because the third detection depends on them:

```kusto
WindowsEvent | where Provider == "Microsoft-Windows-Sysmon" | take 10
```

<img src="screenshots/05-sysmon-events.png" alt="Sysmon events from both machines" width="680">

The results include WS01 and DC01, with event 1 for programs starting and event 22 for name lookups.

## The three detections

Each rule runs every 5 minutes and raises an alert if its query returns any result. I chose three that cover different stages of an attack: getting in, gaining control, and running code.

### 1. Password guessing (Medium)

```kusto
SecurityEvent
| where EventID == 4625
| summarize Attempts = count() by IpAddress, Computer, bin(TimeGenerated, 5m)
| where Attempts >= 5
```

It counts failed sign ins from each address, against each computer, in 5 minute blocks. Someone who has forgotten a password fails two or three times. Five failures in five minutes is where I start to take an interest.

Its weakness is a patient attacker. One guess every ten minutes would stay under the limit.

### 2. New local administrator (High)

```kusto
SecurityEvent
| where EventID == 4732 and TargetSid == "S-1-5-32-544"
| project TimeGenerated, Computer, SubjectAccount, MemberSid
```

Event 4732 fires for any local group, so on its own it would be noisy. `S-1-5-32-544` is the fixed identifier of the Administrators group and it is the same on every Windows machine. Matching on the identifier also means the rule still works where Windows runs in another language and the group has a different name.

It is the only one rated High. It should be rare, and if it is not approved, the attacker already has full control of that machine.

### 3. Encoded PowerShell (Medium)

```kusto
WindowsEvent
| where Provider == "Microsoft-Windows-Sysmon" and EventID == 1
| extend CommandLine = tostring(EventData.CommandLine), User = tostring(EventData.User)
| where CommandLine matches regex @"(?i)powershell.*\s-e(nc|ncodedcommand)?\s"
| project TimeGenerated, Computer, User, CommandLine
```

PowerShell accepts commands in an encoded form. Some administration tools use this for good reasons, and attackers use it so that nobody can read the command at a glance. The pattern covers the short forms `-e` and `-enc` as well as the full word, because an attacker will not always type it out.

It is Medium because the encoding is a reason to look and not proof of an attack.

<img src="screenshots/06-encoded-powershell-rule.png" alt="The encoded PowerShell rule before saving" width="600">

All three are enabled:

<img src="screenshots/07-rules-enabled.png" alt="The three rules enabled" width="680">

I then tested each rule with a real drill, which is in [folder 07](../07-attack-and-detection).

## References

- [Microsoft: Azure Arc enabled servers](https://learn.microsoft.com/en-us/azure/azure-arc/servers/overview)
- [Microsoft: collect Windows events with the Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection-windows-events)
- [Microsoft: Windows Security Events through the agent and Azure Arc](https://learn.microsoft.com/en-us/training/modules/connect-windows-hosts-to-azure-sentinel/2a-configure-data-collection-rules)
- [Microsoft: Heartbeat table](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/heartbeat)
- [Microsoft: scheduled analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/scheduled-rules-overview)
- [Microsoft: event 4625, an account failed to log on](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625)
- [Microsoft: event 4732, a member was added to a local group](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4732)
- [Microsoft: security identifiers, including S-1-5-32-544](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)
