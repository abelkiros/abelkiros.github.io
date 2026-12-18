---
title: Building my home SOC lab
date: 2026-12-18 12:00:00 -0500
categories: [Homelab, Infrastructure]
tags: [proxmox, networking, active-directory]
description: How I split my home network into four VLANs, traced a failed ping to Windows Firewall and moved the lab to Proxmox.
mermaid: true
---

The gateway allowed the connection, but the ping failed. I'd just separated my lab from the rest of the house. Before changing the network rules again, I had to answer a simpler question. Which firewall was actually dropping the packet?

## Four networks on one switch

I started with an HP EliteDesk 800 G5 Mini in June 2026. I left Windows 11 on it while I rebuilt the network in September and October. I put a UniFi Cloud Gateway Ultra at the edge and a Switch Ultra 60W behind it. Repurposing the old router as an access point helped resolve a conflict between two DHCP servers. I changed the default admin passwords and used DHCP reservations for infrastructure.

```mermaid
flowchart TD
  G[Gateway and firewall] --> S[Managed switch]
  S --> D[Default]
  S --> L[Homelab]
  S --> I[IoT]
  S --> V[Guest]
```

*Logical VLANs. The lines show network membership, not permission to connect between segments.*

## Testing the boundary

In late October I assigned the lab its own firewall zone and configured its access ports to reject tagged traffic. I wanted to manage the lab from my PC while blocking connections initiated in the other direction.

Windows Firewall on the lab host was dropping ICMP. I allowed ping on the host and the connectivity test passed. I checked three other things separately.

- A ping initiated from the lab to the main network failed as intended.
- The lab could still reach the internet.
- Moving the cable to a port outside the lab VLAN made Proxmox unreachable during the later port test.

## Getting Wi-Fi onto the right VLANs

My old access point couldn't map individual wireless networks to VLANs, so I finished the wired setup first. In early November I installed a PoE-powered UniFi U6+ and mapped three Wi-Fi networks to separate VLANs. I limited tagged traffic on the access point trunk to IoT and Guest, moved smart devices to IoT and enabled guest client isolation. Guest testing confirmed internet-only access.

## Moving to Proxmox

In November I replaced Windows 11 with Proxmox VE on the EliteDesk's 250 GB NVMe drive. In December I doubled the memory from 16 GB to 32 GB to make room for the domain and future monitoring VMs. A spare Celeron machine from my mining rig has two GPUs and 32 GB of memory. I haven't assigned it a role yet.

**I ordered a NIC that looked like it fit and didn't.** The G5 takes the V1 Flex IO card and I bought the V2. I returned it, and now I check the vendor's compatibility list before buying anything.

**I bricked an SSD by running it without an enclosure.** The bare drive short-circuited and died. A rookie mistake, and it cost me a drive. Now a bare drive goes into an enclosure or a slot before it gets power.

**A RAM upgrade put my old mining rig into a boot loop.** I pulled the GPUs, booted on onboard graphics, and wrote up the root cause with a step-by-step plan to add the GPUs back.

**A NAS wasn't in the budget.** A 1TB SSD on USB handles backups for now. It's a single disk with no redundancy, so nothing lives only there.

## Next up

The Windows Server and client VMs are running. Joining the client to the domain is next. I've kept the [eight-phase roadmap](/projects/) separate so I can update progress as I go.
