---
title: "Network Segmentation Under the Hood: Testing, Security and Lessons Learned"
date: 2026-11-20 12:00:00 -0500
categories: [Homelab, Networking]
tags: [unifi, vlan, network-segmentation, firewall, troubleshooting, homelab]
description: "Part 3 of 3 of my network segmentation series: how tagged frames and firewall zones work under the hood, how I tested the boundaries, the security angle, troubleshooting lessons, and how I gave my lab servers fixed addresses."
---

In Part 2, I split my home network into four VLANs and put firewall zones between them. This post covers how that works under the hood, how I tested it, and what I learned along the way.

*The address ranges in this series are examples that follow the same pattern as my real setup, not my actual ranges.*

![Roadmap tracker: Phase 1 Foundation is done, with section 1 Network segmentation marked You are here and Proxmox, TrueNAS and Tailscale done. Phase 2 Windows Server and Active Directory is next. Phase 3 Wazuh SIEM and Sysmon and Phase 4 Kali attack and detect are planned.](/assets/img/posts/network-segmentation/07-roadmap-tracker.png)
*My homelab roadmap: Phase 1, Foundation, is done (1 Network segmentation · 2 Proxmox · 3 TrueNAS · 4 Tailscale). Phase 2, Windows Server + AD, is next. Phases 3 (Wazuh SIEM + Sysmon) and 4 (Kali attack and detect) are planned.*

> **Part 3 of 3: Network segmentation**
>
> - **Part 1:** [Networking Basics in Plain English](/posts/networking-basics-plain-english/)
> - **Part 2:** [Segmenting My Home Network with UniFi](/posts/network-segmentation-unifi/)
> - **Part 3:** Network Segmentation Under the Hood (you are here)
{: .prompt-info }

> **Summary**
>
> - **What I explain:** how VLAN tags and stateful firewall rules control traffic between networks.
> - **What I tested:** connections in both directions, Guest Wi-Fi, DHCP reservations, and switch port assignments.
> - **What I fixed:** a conflict between two DHCP servers and a failed ping that was blocked by Windows Firewall.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **Firewall testing:** compared connections in both directions against expected results, including tests from Guest Wi-Fi.
> - **Network troubleshooting:** resolved a two-DHCP-server conflict by switching the old router to access point mode.
> - **Host firewall management:** traced a failed ping to Windows Firewall and added a rule allowing only ICMPv4 echo requests.
> - **DHCP administration:** reserved fixed addresses for Proxmox and TrueNAS.
> - **Security review:** checked my access ports, access point trunk, and guest isolation settings, and documented the gaps still left.
{: .prompt-tip }

## How it works under the hood

### A tagged frame from the U6+ to the gateway

Take a smart plug on the IoT Wi-Fi:

1. The plug sends a normal, untagged frame.
2. The U6+ knows that SSID is VLAN 20, adds an 802.1Q tag with VLAN ID 20, and sends the frame to the switch.
3. The switch reads the tag, keeps the frame in VLAN 20, and forwards it out the uplink port, still tagged.
4. The gateway reads the tag and applies the IoT zone's firewall policies.
5. Going the other way, the switch removes the tag before a frame reaches an ordinary device on an access port.

![Path of a frame from a smart plug on IoT Wi-Fi: the U6+ adds a VLAN 20 tag, the switch forwards it on the trunk, and the gateway applies the IoT zone policies](/assets/img/posts/network-segmentation/03-tagged-frame-path.png)
*One frame's trip from the IoT Wi-Fi to the gateway. The tag is what keeps it separate from the other networks on the same cables.*

The lab server is on an access port, so it never sees a tag. The switch handles VLAN 30 for it. That's why moving its cable to a port outside the lab VLAN made it unreachable: the port decides the network.

### An IoT device tries to reach the lab

Say a compromised smart plug on 10.0.20.x tries to open a connection to the lab server on 10.0.30.x:

1. The destination is in another subnet, so the plug sends the traffic to its default gateway.
2. The gateway checks its zone policies. IoT and Homelab are separate zones, and no policy lets IoT start connections to Homelab.
3. The traffic is dropped. The plug never gets a reply.

Now the other direction, my PC managing the lab:

1. My PC on Main opens the Proxmox web page on the lab server.
2. The **Internal to Homelab** policy allows it, and the firewall records the connection. That's what **stateful** means.
3. The server's replies match that record, so they're allowed back.
4. If the lab server tries to start a *new* connection to my PC, there's no record for it to belong to, and it's dropped.

One allow rule, one-way access.

## Testing

A firewall rule you never tested is a guess. These are the checks I ran:

| From | To | Expected | Result |
| --- | --- | --- | --- |
| Main PC | Lab machine | Reply | Passed, after fixing the host firewall |
| Lab machine | Main network | Timeout | Failed as intended |
| Lab machine | Internet | Reply | Passed |
| Guest Wi-Fi phone | Internet | Loads | Passed |
| Guest Wi-Fi phone | Main network | Blocked | Passed, internet only |

I also checked that the reservations hold. After rebooting the access point, it came back with the same address.

Moving the server cable to a port outside the lab VLAN made it unreachable, which confirmed the port assignment.

The ping tests, as they'd look in the terminal:

```console
# From my main PC to the lab machine: replies
ping 10.0.30.x

# From the lab machine to my main PC: times out, as intended
ping 10.0.1.x
Request timed out.

# From the lab machine to the internet: replies
ping 8.8.8.8
```

## The security angle

Here's what each piece actually protects against:

- **Access ports set to Block All.** If a port accepts tagged traffic, someone who plugs in could tag their own frames with another VLAN ID and land where they shouldn't. That's **VLAN hopping**. Block All means the port speaks one network only.
- **A limited AP trunk.** The U6+ only needs IoT and Guest tagged, so that's all its trunk carries. Least privilege, applied to a cable.
- **Separate zones with one-way policies.** IoT and the lab reach the internet and can be managed from Main, but can't start connections to Main or each other. Guest gets internet only.
- **Guest client isolation.** Even visitors on the same Wi-Fi can't reach each other.
- **No default passwords.** Default logins for network gear are public knowledge.

And here's where I'm honest about the gaps:

- **The allow policies are broad.** **Internal to Homelab** allows any source, destination and protocol. A tighter version would allow only my PC, and only my management ports: 22 (SSH), 445 (SMB) and 8006 (Proxmox).
- **The spare ports are still on Default (VLAN 1).** Anything plugged in there lands on my trusted network. Disabling unused ports, or moving them to an unused VLAN, closes that.
- **VLANs don't isolate anything by themselves.** Until I moved each network into its own zone, the gateway routed between all of them.

### What I'd monitor next

Right now I test the boundaries by hand. Next I want to watch them. Once Wazuh is running, I'll send UniFi's logs to it over syslog and look for:

- Repeated blocked connections from IoT or the lab toward Main, which could mean a compromised device probing.
- New or unknown devices, especially on the wrong VLAN.
- Changes to firewall policies or port settings that I didn't make.
- Failed logins to the UniFi, Proxmox or TrueNAS admin pages.

That's parked until the monitoring phase, so it's a plan, not something I've set up.

## Troubleshooting and lessons learned

- **Two DHCP servers.** When I added the new gateway, the old TP-Link was still handing out addresses too. Devices could end up with different gateways or subnets, and printers and casting break in ways that change after every reboot. Access point mode turned off the old router's DHCP, routing and firewall, leaving one DHCP server.

  ![Diagram comparing two DHCP servers handing out different subnets with one DHCP server and the old router in access point mode](/assets/img/posts/network-segmentation/01-dhcp-conflict-diagram.png)
  *Two DHCP servers on one network vs one. The example addresses have their last number masked.*

- **The ping that failed even though the rule allowed it.** My first ping from my PC to the lab timed out, and I assumed I'd broken the firewall policy. It wasn't UniFi. Windows Firewall on the lab machine blocks incoming ping by default. I added a rule that allows only ICMPv4 echo requests, and the test passed:

```console
netsh advfirewall firewall add rule name="Allow ICMPv4 In" protocol=icmpv4:8,any dir=in action=allow
```

  Turning Windows Firewall off would also have worked, but it removes a layer of defense. When something is blocked, find out which layer blocked it.

- **Wrong port, unreachable server.** If a lab machine suddenly can't be reached, check the port's native VLAN before touching the firewall.

- **Casting across VLANs.** Casting relies on mDNS, which only announces devices inside one local network, so it doesn't cross VLANs by default. I started on this in November.

## Fixed addresses for the lab servers

Servers should keep the same address, because firewall rules, bookmarks and logs depend on it. I pinned both lab servers, Proxmox and TrueNAS (a VM on Proxmox), with **UniFi DHCP reservations**:

- The gateway ties an address to each server's network card (its MAC address) and hands it the same one every time.
- Every address is managed in one place, the UniFi dashboard.
- The trade-off: if the gateway's DHCP service is down when a server boots, that server has no address until it comes back.

Why not just type an address into the server? Say the lab pool hands out .100 to .254, and I set TrueNAS by hand to .120. The gateway doesn't know .120 is taken, so weeks later it gives .120 to a new VM, and both machines start dropping connections. A reservation tells the gateway .120 belongs to TrueNAS, so nobody else gets it.

> **Reservation or static?** With a reservation, the server still asks DHCP and always gets the same answer. With a static IP, the address lives on the server, and DHCP doesn't know about it.
{: .prompt-tip }

Either way, four things must be right: the IP address, subnet mask, default gateway and DNS. With the wrong gateway or DNS, the server may reach other lab machines but not other networks, or reach IPs but fail to look up names.

These commands show the saved and live network settings on a Linux host like Proxmox. In `/etc/network/interfaces`, `inet dhcp` means the address comes from the gateway, and `inet static` means it's set by hand:

```console
cat /etc/network/interfaces
ip a
ip route
cat /etc/resolv.conf
```

## What's next

The rest of Phase 1 builds on this network:

- **Proxmox**, the hypervisor on the lab server: [Building my home SOC lab](https://abelkiros.github.io/posts/building-my-home-soc/)
- **TrueNAS** for storage and file sharing: [Running TrueNAS on Proxmox](https://abelkiros.github.io/posts/truenas-on-proxmox/) and [the TrueNAS fix follow-up](https://abelkiros.github.io/posts/truenas-on-proxmox-fixed/)
- **Tailscale** for remote access without opening ports: [Tailscale in a Proxmox LXC](https://abelkiros.github.io/posts/tailscale-lxc-proxmox/)

Next up is Phase 2, Windows Server and Active Directory, then Wazuh for monitoring.

## Sources

- [IEEE 802.1Q, Bridges and Bridged Networks](https://standards.ieee.org/ieee/802.1Q/10323/)
- [UniFi Help Center](https://help.ui.com/)
- [CIS Controls](https://www.cisecurity.org/controls)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

**Previous:** [Part 2: Segmenting My Home Network with UniFi](/posts/network-segmentation-unifi/)
