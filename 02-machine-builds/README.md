# 02 Machine builds

How each of the five machines was built. The zones they sit in are in [folder 01](../01-network-design).

| Machine | Memory | Disk | Built from |
|---|---|---|---|
| pfSense | 4 GB | 20 GB | pfSense CE, later upgraded to 2.7.0 |
| WS01 | 4 GB | 64 GB | Windows 11 |
| DC01 | 4 GB | 60 GB | Windows Server 2022 evaluation |
| Ubuntu | 2 GB | 24 GB | Ubuntu Server 26.04 |
| Kali | 4 GB | 80 GB | The ready made VMware image |

## pfSense

pfSense went in first, because every other machine depends on it for addresses, names and internet access.

### Assigning the interfaces

pfSense makes its own guess at which card is the WAN and which is the LAN. I set the two myself from the console, so the outside and the trusted side were the right way round before I wrote any rules:

<img src="screenshots/01-interfaces-assigned.png" alt="WAN on em1 with an address, LAN on em0" width="480">

The WAN then received its address from VMware. The order matters for security as well as for internet access. With the cards reversed, the rules meant for the trusted side would apply to the outside.

### First sign in

<img src="screenshots/02-dashboard.png" alt="The pfSense dashboard with both interfaces up" width="600">

Both interfaces show as up, and from here I could manage the firewall from a browser. A new install has one administrator, called admin, which is the first name an attacker would try. I replaced it later, as covered in [folder 03](../03-pfsense-firewall).

## Windows 11 (WS01)

<img src="screenshots/03-windows-11-settings.png" alt="Windows 11 virtual machine settings" width="480">

This is the workstation a member of staff would use, and the machine I manage everything else from. Its only network card is on VMnet2, so it cannot reach the internet without going through pfSense. The virtual Trusted Platform Module is there because Windows 11 will not install without one.

## Windows Server 2022 (DC01)

<img src="screenshots/04-windows-server-first-boot.png" alt="Windows Server after installation" width="420">

I gave it a fixed address and the name DC01 before adding any roles, because changing either one on a working domain controller is a much bigger job. The promotion is in [folder 04](../04-domain-controller).

## Ubuntu Server (Splunk)

Ubuntu has no desktop. A server that only stores logs does not need one, and fewer programs means less to patch and less to attack.

I set the disk up with LVM (Logical Volume Manager), which lets a volume grow without rebuilding the machine:

<img src="screenshots/05-ubuntu-lvm.png" alt="LVM selected during installation" width="560">

I used this later to give Splunk more space, which is covered in [folder 08](../08-issues-and-fixes).

I manage the server over SSH (Secure Shell) from WS01, so I confirmed the service was running and listening on port 22:

<img src="screenshots/06-ubuntu-ssh.png" alt="The SSH service running" width="520">

The forwarders and the firewall both send to this server, so its address has to stay the same. This is its network file:

<img src="screenshots/07-ubuntu-network-file.png" alt="The fixed address and gateway for Ubuntu" width="460">

Its gateway and its name server are both pfSense, so it has no other route out. I applied changes with `netplan try`, which goes back to the old settings by itself if the new ones are not confirmed. That protects me from being locked out of a server I manage remotely.

## Kali Linux

Kali came as a ready made VMware image. Its only network card is on VMnet5, the ATTACK zone, so everything it does crosses the firewall.

## References

- [pfSense documentation: assign interfaces](https://docs.netgate.com/pfsense/en/latest/install/assign-interfaces.html)
- [pfSense documentation: console menu](https://docs.netgate.com/pfsense/en/latest/config/console-menu.html)
- [Microsoft: Windows 11 requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)
- [Ubuntu: configuring networks](https://ubuntu.com/server/docs/explanation/networking/configuring-networks/)
- [Ubuntu: OpenSSH server](https://ubuntu.com/server/docs/how-to/security/openssh-server/)
- [Ubuntu: managing logical volumes](https://ubuntu.com/server/docs/how-to/storage/manage-logical-volumes/)
- [Kali Linux: image overview](https://www.kali.org/docs/introduction/kali-linux-image-overview/)
