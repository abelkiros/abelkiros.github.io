---
title: "Networking Basics in Plain English: IPs, DHCP, DNS, NAT and the OSI Model"
date: 2026-10-03 12:00:00 -0500
categories: [Homelab, Networking]
tags: [networking, ip-addressing, dhcp, dns, nat, osi-model, subnetting, homelab]
description: "Part 1 of 3 of my network segmentation series: the networking basics I learned before segmenting my home network, explained in plain English with everyday analogies, plus private address ranges and the /24 math."
---

Before I split my home network into separate VLANs, I had to really understand the basics: addresses, DHCP, DNS, NAT, and how data moves across a network. This post is those basics in plain English, and it's the foundation for the segmentation build in Part 2.

![Roadmap tracker: Phase 1 Foundation is done, with section 1 Network segmentation marked You are here and Proxmox, TrueNAS and Tailscale done. Phase 2 Windows Server and Active Directory is next. Phase 3 Wazuh SIEM and Sysmon and Phase 4 Kali attack and detect are planned.](/assets/img/posts/network-segmentation/07-roadmap-tracker.png)
*My homelab roadmap: Phase 1, Foundation, is done (1 Network segmentation · 2 Proxmox · 3 TrueNAS · 4 Tailscale). Phase 2, Windows Server + AD, is next. Phases 3 (Wazuh SIEM + Sysmon) and 4 (Kali attack and detect) are planned.*

> **Part 1 of 3: Network segmentation**
>
> - **Part 1:** Networking Basics in Plain English (you are here)
> - **Part 2:** [Segmenting My Home Network with UniFi](/posts/network-segmentation-unifi/)
> - **Part 3:** [Network Segmentation Under the Hood](/posts/network-segmentation-under-the-hood/)
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **IPv4 addressing:** explained private address ranges and planned a consistent address layout inside each /24.
> - **Subnetting:** worked through a /24 example, from 256 total addresses to 254 usable host addresses.
> - **VLANs:** compared a flat network with segmented networks and explained access ports, trunk ports, and 802.1Q tags.
> - **Network fundamentals:** explained DHCP, DNS, and NAT using the jobs my UniFi gateway does for each VLAN.
> - **OSI model and technical writing:** traced an IoT device's packet across three layers to show where my network would drop it.
{: .prompt-tip }

## Key concepts

- **Flat network.** One network where every device can reach every other device. If one gets compromised, nothing stops it reaching the rest.
- **VLAN (virtual LAN).** A way to split one physical switch into several separate networks, each with a number (its VLAN ID). Devices in different VLANs can't talk to each other directly, even on the same switch.
- **802.1Q tag.** A small 4-byte label on an Ethernet frame that says which VLAN it belongs to. Switches and access points add tags for devices that don't.
- **Access port vs trunk port.**

    - An *access port* carries one VLAN. The device sends untagged frames, and the switch puts them on the port's VLAN (its *native VLAN*).
    - A *trunk port* carries several VLANs over one cable, each frame tagged. Untagged frames on a trunk belong to its native VLAN.

- **Subnet and /24.** A subnet is the range of addresses in one network. /24 means the first 24 bits identify the network, leaving 256 addresses, 254 usable. Each of my VLANs got its own /24.
- **DHCP, static IP and reservation.**

    - *DHCP* gives a device its address, mask, gateway and DNS automatically.
    - A *static IP* is typed into the device itself.
    - A *reservation* on the DHCP server always gives a device the same address.

- **Zone-based firewall.** Group networks into zones, then decide what each zone may do to every other zone. UniFi shows this as a grid called the zone matrix.

## The basics, in plain English

New to networking? Start here.

### IP addresses

- An IP address is a device's mailing address on the network, like `10.0.1.57`.
- It's four numbers from 0 to 255. The first part is the neighborhood (network), the last part is the house (device).
- `10.0.30.12` and `10.0.30.40` are neighbors on the lab network. `10.0.1.57` is in a different neighborhood, so traffic between them goes through the gateway, where I put the security checks.

### DHCP, DNS and NAT

![DHCP hands out addresses like a hotel front desk, DNS looks up names like phone contacts, and NAT lets every device share one public address like an office building's mailroom](/assets/img/posts/network-segmentation/04-dhcp-dns-nat.png)

- **DHCP is the front desk.** A new phone joins the Wi-Fi and asks for an address. The gateway gives it one, plus where the exit is and who to ask for names.
- **DNS is the contacts app.** You type `google.com`, and DNS finds the number behind the name, like tapping "Mom" to dial her. Computers only talk in numbers.
- **NAT is the office mailroom.** Every device at home has a private address, but the internet only sees the gateway's one public address. The gateway remembers who asked for what and delivers each reply to the right device.
- My UniFi gateway does all three for every VLAN. That's why lab machines must be allowed to reach it: block it, and they can't get an address or look up a name.

### The OSI model

The OSI model splits networking into seven layers, from the cable up to the app. It's a troubleshooting map: "Is it the cable, the VLAN, the IP, or the app?"

![The seven OSI layers with a plain-English description and the part of my network that lives at each layer](/assets/img/posts/network-segmentation/05-osi-my-build.png)

- **Layer 1, physical:** the cables, PoE power to the U6+, and the Wi-Fi radio.
- **Layer 2, data link:** VLANs live here. The switch reads the 802.1Q tag and keeps each VLAN's traffic separate.
- **Layer 3, network:** IP addresses, subnets and routing. The gateway's zone firewall makes its decisions here.
- **Layer 4, transport:** ports, which name the service, like 22 for SSH or 8006 for Proxmox. A stateful firewall works here, remembering connections so replies get back in.
- **Layers 5 to 7:** sessions, encryption and apps like DNS, DHCP and the admin web pages. In practice these three blur together.

Segmentation is mostly a Layer 2 and 3 job. VLANs split the traffic, and the firewall decides what crosses between them.

### Anatomy of a packet

Each layer wraps the one inside it, like envelopes inside envelopes.

![A frame from a smart TV on the IoT VLAN, showing the MAC addresses, the VLAN 20 tag, source and destination IPs, ports and data, with each layer bracketed](/assets/img/posts/network-segmentation/06-packet-anatomy.png)

- **Outer envelope (Layer 2):** MAC addresses for the next hop, plus the VLAN 20 tag the U6+ adds. The switch only reads this part.
- **Middle envelope (Layer 3):** the source IP (the TV, `10.0.20.14`) and the destination IP (a lab server, `10.0.30.x`). The gateway reads this to route it.
- **Inner envelope (Layer 4):** the destination port, 445, which means file sharing (SMB).
- **The letter itself:** the actual request.

On my network, the gateway sees an IoT address trying to open file sharing on a lab server, checks the IoT zone rules, and drops it. One packet, three layers of decisions, and the lab never sees it.

### Private address ranges

Three ranges are reserved for internal networks (RFC 1918). They aren't reachable from the internet, so anyone can reuse them:

| Range | Size | Where you usually see it |
| --- | --- | --- |
| 192.168.0.0/16 | About 65,000 addresses | Home routers, by default |
| 172.16.0.0/12 | About 1 million | Docker and some corporate networks |
| 10.0.0.0/8 | About 16.7 million | Businesses and homelabs |

- **Why people pick 10.x:** there's room for clean schemes like `10.<site>.<vlan>.<host>`, where an address tells you where a device lives.
- **Fewer clashes:** if I VPN home from a coffee shop that's also on 192.168.1.x, routing gets confused. A 10.0.30.x lab rarely collides.
- **Tailscale is different:** its 100.x addresses come from a shared range meant for carriers (100.64.0.0/10, called CGNAT), picked so they won't clash with any of the three above.
- **Switching later:** moving ranges means redoing reservations, firewall rules and anything pointing at old IPs. It's no more secure, so I'd only do it in a bigger rebuild.

*The address ranges in this series are examples that follow the same pattern as my real setup, not my actual ranges.*

### The /24 math

For the lab subnet, 10.0.30.0/24:

1. An IPv4 address is 32 bits. /24 means 24 bits are the network, so 32 − 24 = 8 bits are left for devices.
2. 2⁸ = 256 addresses, with the last number running from 0 to 255.
3. The first address (ending in 0) is the network address and the last (ending in 255) is the broadcast address. That leaves 254 usable addresses.
4. A device uses its mask to decide if a destination is local, combining addresses with the mask using bitwise AND. Two lab addresses both come out as 10.0.30.0, so they talk directly through the switch.
5. A Main address like 10.0.1.x comes out as 10.0.1.0, a different network, so the lab device sends it to its default gateway. That's where the firewall gets a say.

My address plan inside each /24:

| Last number | Use |
| --- | --- |
| .1 | Gateway |
| .2 to .10 | Network gear (switch, access point) |
| .11 to .50 | Servers |
| .100 and up | DHCP pool |

The numbers don't matter technically. They matter because an address in a log tells me right away what kind of device it is.

## What's next

Next, I use these basics to split my flat home network into four VLANs with firewall zones between them.

**Next:** [Part 2: Segmenting My Home Network with UniFi](/posts/network-segmentation-unifi/)
