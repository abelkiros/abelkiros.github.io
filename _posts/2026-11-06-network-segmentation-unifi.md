---
title: "Segmenting My Home Network with UniFi: VLANs, Switch Ports and Firewall Zones"
date: 2026-11-06 12:00:00 -0500
categories: [Homelab, Networking]
tags: [unifi, vlan, network-segmentation, firewall, zones, homelab]
description: "Phase 1, section 1 of my homelab: how I split a flat home network into four VLANs on a UniFi gateway, managed switch and U6+ access point, and locked the lab, IoT and guest networks down with firewall zones. Part 2 of 3."
---

Before I could build a security lab, I had to fix the network it would live on. My old setup was one TP-Link router doing every job, and every device on it could reach every other device. This post covers how I split it into four VLANs and added firewall zones, so the lab, my smart devices and guests can't start connections to my personal computers.

This is **Phase 1, section 1** of my homelab, and Part 2 of this series. The basics behind it are in [Part 1](/posts/networking-basics-plain-english/).

![Roadmap tracker: Phase 1 Foundation is done, with section 1 Network segmentation marked You are here and Proxmox, TrueNAS and Tailscale done. Phase 2 Windows Server and Active Directory is next. Phase 3 Wazuh SIEM and Sysmon and Phase 4 Kali attack and detect are planned.](/assets/img/posts/network-segmentation/07-roadmap-tracker.png)
*My homelab roadmap: Phase 1, Foundation, is done (1 Network segmentation · 2 Proxmox · 3 TrueNAS · 4 Tailscale). Phase 2, Windows Server + AD, is next. Phases 3 (Wazuh SIEM + Sysmon) and 4 (Kali attack and detect) are planned.*

> **Part 2 of 3: Network segmentation**
>
> - **Part 1:** [Networking Basics in Plain English](/posts/networking-basics-plain-english/)
> - **Part 2:** Segmenting My Home Network with UniFi (you are here)
> - **Part 3:** [Network Segmentation Under the Hood](/posts/network-segmentation-under-the-hood/)
{: .prompt-info }

> **Summary**
>
> - **The problem:** my old network was flat. A hacked smart plug or a vulnerable lab VM could reach my laptop directly.
> - **What I built:** four VLANs (Main, IoT, Homelab, Guest) on a UniFi Cloud Gateway Ultra, a Switch Ultra 60W and a U6+ access point, with firewall zones that only allow one-way access from Main.
> - **How I think about it as an analyst:** VLANs draw the walls, but the firewall decides what crosses them. I tested both directions, and I wrote down the gaps I'd close next.
> - **What it shows:** segmentation, least privilege, IP planning, and testing and troubleshooting across layers, all in a homelab.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **Network segmentation:** split a flat home network into four VLANs: Main, IoT, Homelab, and Guest.
> - **VLANs and switch configuration:** set up UniFi access ports that reject tagged traffic and a trunk limited to the VLANs the access point needs.
> - **DHCP and IP planning:** gave each new VLAN its own /24 and reserved addresses for the switch and access point.
> - **Firewall management:** created zone-based rules so Main can start connections into the lab and IoT, but not the other way around.
> - **Wireless security:** mapped three Wi-Fi networks to VLANs and enabled client isolation for guests.
> - **Security testing:** verified the lab machine received the right address and that Guest Wi-Fi could reach only the internet.
{: .prompt-tip }

## Why I segmented

On the old network, my smart plugs could reach my laptop, and my TV could reach my work machine. One big room with no walls. That's fine until something in the room can't be trusted:

- **IoT devices** are cheap, rarely updated, and always online. If one gets taken over on a flat network, it can reach everything else.
- **The lab** is where I'll run vulnerable machines and attack tools on purpose. Whatever goes wrong there has to stay there.
- **Guest devices** belong to visitors. I don't know what's on them.

The attack I'm designing against is **lateral movement**: getting into one weak device, then using it to reach more valuable ones. Segmentation puts up walls, and the firewall decides what gets through each door.

I also check it against the **CIA triad**, because security protects what a business, or a household, depends on:

- **Confidentiality.** Keeping IoT, guests and lab machines away from personal computers and files.
- **Integrity.** Making it harder for a compromised device to tamper with anything outside its own segment.
- **Availability.** Keeping services reachable at predictable addresses, and keeping one bad device from disrupting the rest.

Here's the design:

| Network | VLAN | Subnet | What lives there |
| --- | --- | --- | --- |
| Main (Default) | 1 | 10.0.1.0/24 | My PC, phones, network gear |
| IoT | 20 | 10.0.20.0/24 | Smart devices |
| Homelab | 30 | 10.0.30.0/24 | Proxmox, TrueNAS, lab machines |
| Guest | 40 | 10.0.40.0/24 | Visitors |

*The address ranges in this series are examples that follow the same pattern as my real setup, not my actual ranges.*

The third number of each subnet matches the VLAN ID. It's just a naming habit, but it makes logs easier to read: 10.0.30 means lab.

I first created a separate Trusted VLAN, then deleted it. My devices were already on the default network, and moving 22 of them wasn't worth it. I also kept Main on VLAN 1, knowing that's discouraged at work. VLAN 1 is the factory default on almost every switch, so a forgotten port lands there. At home I control every port, so I accepted it. At work, I'd leave VLAN 1 unused.

## Hardware, and why

| Role | Before | Now |
| --- | --- | --- |
| Router and firewall | TP-Link router (did every job) | UniFi Cloud Gateway Ultra |
| Switch | Built into the router, then a TP-Link TL-SG108E | UniFi Switch Ultra 60W |
| Wi-Fi | Same TP-Link router, later in access point mode | UniFi U6+ (powered over Ethernet) |

The idea was **one device, one job**:

- The **gateway** routes between networks and to the internet, hands out DHCP addresses, and runs the firewall. Everything crossing between VLANs passes through it, so it's where rules belong.
- The **switch** connects wired devices. It has to be *managed*, because only managed switches understand VLAN tags.
- The **access point** is just the radio. It bridges Wi-Fi clients onto the wired network.

![Diagram of my home network: modem to UniFi Cloud Gateway Ultra, trunk to the Switch Ultra 60W, which connects the U6+ and the lab server](/assets/img/posts/network-segmentation/02-network-topology.png)
*The layout today. One trunk cable between the gateway and the switch carries every VLAN.*

### The access point lesson

This was the part I didn't see coming. I planned to keep the old TP-Link router as the access point. Then I found out that in access point mode it couldn't put different Wi-Fi networks on different VLANs. All its Wi-Fi traffic went out as one untagged network, so guests and smart devices on Wi-Fi would have shared a network with everything else.

So I finished the wired lab first and ordered a **UniFi U6+**. It understands 802.1Q, so each Wi-Fi network (SSID) maps to a VLAN ID, and the AP tags the traffic on its way up the cable. That one cable carries both power and data (PoE).

It costs more than a consumer router, but it's an investment in learning the craft properly, and it leaves room to grow. My planned 3-node k3s cluster, for learning Kubernetes and how to secure it, will live on this same lab network.

## The build

The VLANs and subnets took me about a day, and the zones and policies took more after that. Here's the order.

1. **Rebuild the edge.**

    - Connected the modem to the gateway's WAN port.
    - Ran one cable from a gateway LAN port to the switch. It's a trunk, carrying every VLAN.
    - Put the old TP-Link router into access point mode, which also fixed a DHCP conflict (see Troubleshooting in Part 3).
    - Changed the default admin passwords on the network gear.
    - Reserved addresses for the switch and access point so they never change.

2. **Create the four networks.**

    - In **Settings › Networks**, created IoT (VLAN 20), Homelab (VLAN 30) and Guest (VLAN 40), each with its own /24.
    - Kept the Default network as Main (VLAN 1).

3. **Assign switch ports to VLANs.**

    - Opened **UniFi Devices › switch › Port Manager**.
    - Set the lab ports as access ports: **Native VLAN = Homelab**, **Tagged VLAN Management = Block All**. My lab machine plugs into one of them.
    - Left the uplink port to the gateway alone.
    - Left the spare ports on Default for now.

    | Connected device | Native VLAN | Tagged VLANs |
    | --- | --- | --- |
    | Access point | Default | Block All at first, later a trunk for the U6+ |
    | Spare ports | Default | Block All |
    | Lab ports (server) | Homelab | Block All |
    | Uplink to gateway | Trunk carrying the VLANs | All |

    *I've left out the actual port numbers. I'd rather not publish my exact switch layout.*

    > **Don't touch the uplink.** If the uplink port is misconfigured, everything behind the switch goes dark, including your way back into the settings.
    {: .prompt-warning }

4. **Check the lab landed on the right network.**

    - Plugged the lab machine into its lab port and opened **Client Devices**.
    - It got a 10.0.30.x address from the VLAN 30 DHCP server, while my main PC stayed on 10.0.1.x. Port, VLAN, DHCP scope, address: the whole chain worked.
    - Stuck on an old address? Unplug for ten seconds or run `ipconfig /renew`.

5. **Create a firewall zone for the lab.**

    - New networks start in UniFi's **Internal** zone, and zones can reach each other by default. So the VLANs alone didn't isolate anything.
    - Created a new zone called **Homelab** and moved the Homelab network into it.

6. **Allow one-way access into the lab.**

    - Created a policy named **Internal to Homelab**: Allow, source zone Internal, destination zone Homelab, any address and port, all protocols, **Auto Allow Return Traffic** on.
    - Allowed **Homelab to Homelab**, so lab machines can talk to each other, like the future domain controller and monitoring agents.
    - Kept **Homelab to External** allowed so the lab can download updates.
    - The lab can reach the **Gateway** for DHCP and DNS. Without that, nothing in the lab works.

7. **Test the lab boundary.**

    - Ran three pings, each with an expected result (see Testing in Part 3). The first one failed, for a reason that had nothing to do with UniFi (see Troubleshooting in Part 3).

8. **Replace the access point.**

    - Adopted the U6+ and powered it over PoE from the switch.
    - Set its switch port as a trunk that carries only the **IoT and Guest** VLANs as tagged traffic, not Allow All.
    - Created three Wi-Fi networks, each mapped to its VLAN.

9. **Harden the Wi-Fi.**

    - Kept IoT on 2.4 GHz with WPA2, because many smart devices don't support newer settings.
    - Set **Protected Management Frames (802.11w)** to Optional, to guard against deauth attacks on devices that support it.
    - Turned on **client isolation** for Guest, so guest devices can't talk to each other.

10. **Add IoT and Guest zones and move devices.**

    - Created **IoT** and **Guest** zones and moved those networks into them.
    - Set up one-way access from Main to IoT, the same way as the lab.
    - Moved smart devices over to the IoT Wi-Fi.
    - Tested that Guest can reach only the internet.

## What's next

The VLANs and zones are in place. In Part 3, I look at how it all works under the hood, how I tested it, and what I'd tighten next.

**Previous:** [Part 1: Networking Basics in Plain English](/posts/networking-basics-plain-english/) · **Next:** [Part 3: Network Segmentation Under the Hood](/posts/network-segmentation-under-the-hood/)
