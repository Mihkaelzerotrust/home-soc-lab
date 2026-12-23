# 01 Network design

## Why I segmented it

Machines on the same network talk to each other directly, so a firewall never sees that traffic. If an attacker took over the workstation and moved on to the domain controller, the firewall log would show nothing. That movement from one machine to the next is called lateral movement.

I wanted to be able to block it and to see it, so I gave each role its own zone and put pfSense between them.

## The zones

| Zone | VMware network | Range | Who is in it | Why it is separate |
|---|---|---|---|---|
| WAN | VMnet8 (NAT) | 192.168.19.0/24 | pfSense only | The way out to the internet |
| LAN | VMnet2 | 192.168.1.0/24 | WS01 | Where users work, and the most likely place for an attack to start |
| SERVERS | VMnet3 | 192.168.10.0/24 | DC01 | Holds the domain accounts, so it needs the tightest access |
| SIEM | VMnet4 | 192.168.20.0/24 | Splunk | An attacker who can reach the logs can delete the evidence |
| ATTACK | VMnet5 | 192.168.66.0/24 | Kali | Keeps the attacker away from everything until a rule allows it |

## Closing the ways around the firewall

Separate networks only help if there is no other route between them. I found three possible ones and closed each of them.

**The host computer.** VMware can give the host its own adapter inside a virtual network. That would place my own computer inside the zone, connected to every zone at once and on the wrong side of the firewall. I turned it off on VMnet2 to VMnet5.

**A second address server.** VMware can also hand out addresses itself. My firewall rules are written for specific addresses, so a machine that picked up an unplanned one would not match the rules meant for it. I turned that off as well and left pfSense as the only source.

<img src="screenshots/01-private-network-settings.png" alt="VMnet2 with the host adapter and VMware DHCP turned off" width="430">

Both boxes are clear on VMnet2, and the other inside networks are set the same way. The subnet shown at the bottom is not used, because pfSense decides the addresses.

**A second network card.** A machine with an extra card on the internet side could skip pfSense completely. Each machine has exactly one card, on its own network:

<img src="screenshots/02-one-network-per-machine.png" alt="Each machine attached to a single, different network" width="800">

pfSense is the only machine connected to all of them. It has five cards, one for each zone:

<img src="screenshots/03-pfsense-five-adapters.png" alt="pfSense with five network adapters" width="520">

## Matching the cards to the zones

Inside pfSense the cards appear only as em0 to em4, with nothing to say which zone each belongs to. Swapping two of them would put a machine behind the wrong set of rules, and everything might still look as if it worked. I matched each card by its hardware address before naming it:

<img src="screenshots/04-interface-assignments.png" alt="The five interfaces assigned and named in pfSense" width="600">

The hardware addresses are shaded.

## Giving each machine its address

My rules refer to machines by address, so the important ones must never change.

| Machine | How it gets its address | Reason |
|---|---|---|
| WS01 | pfSense always gives it 192.168.1.50 | The rules treat this address as the admin PC |
| DC01 and Ubuntu | Set by hand on the machine | Other machines rely on finding them in the same place |
| Kali | Any free address from 100 to 199 | The rules cover the whole ATTACK zone, so the exact address does not matter |

I released and renewed the address on WS01 to confirm that the reservation worked:

<img src="screenshots/05-ws01-reserved-address.png" alt="WS01 receiving its reserved address" width="520">

It moved to 192.168.1.50 with pfSense as its gateway, which means all its traffic now leaves through the firewall. Kali was the other one worth checking, because it must be inside its own zone and nowhere else:

<img src="screenshots/06-kali-in-attack-zone.png" alt="Kali with an address in the ATTACK zone" width="560">

Its only network address is 192.168.66.100, so the attacker has one way out and it goes through pfSense.

## References

- [MITRE ATT&CK: network segmentation (M1030)](https://attack.mitre.org/mitigations/M1030/)
- [NIST: protecting information systems with firewalls](https://csrc.nist.gov/csrc/media/publications/shared/documents/itl-bulletin/itlbul2009-10.pdf)
- [pfSense documentation: firewall fundamentals](https://docs.netgate.com/pfsense/en/latest/firewall/fundamentals.html)
- [pfSense documentation: interface configuration](https://docs.netgate.com/pfsense/en/latest/config/interface-configuration.html)
- [VMware: using the Virtual Network Editor](https://knowledge.broadcom.com/external/article/339371/)
- [VMware: add a host only network](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/workstation-pro/26H1/using-vmware-workstation-pro/using-the-virtual-network-editor/add-a-host-only-virtual-network.html)
