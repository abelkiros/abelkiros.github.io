---
title: Building my home SOC lab
date: 2026-12-18 12:00:00 -0500
categories: [Homelab, Infrastructure]
tags: [proxmox, networking, active-directory]
description: How I split my home network into four VLANs, traced a failed ping to Windows Firewall and moved the lab to Proxmox.
mermaid: true
---

The gateway allowed the connection, but the ping failed. I'd just separated my lab from the rest of the house. Before changing the network rules again, I had to answer a simpler question. Which firewall was actually dropping the packet?

> **Skills demonstrated in this homelab**
>
> - **Network segmentation:** split my home network into four VLANs and put wired and Wi-Fi devices on the right ones.
> - **Firewall testing:** verified one-way access between Main and the lab, and internet-only access for guests.
> - **Troubleshooting:** traced a failed ping to Windows Firewall and resolved a conflict between two DHCP servers.
> - **Virtualization:** installed Proxmox VE directly on a repurposed mini PC to run a type 1 hypervisor.
> - **Hardware support:** upgraded memory and diagnosed a boot loop on my old mining rig.
> - **Risk documentation:** recorded hardware mistakes and noted that my single USB backup drive has no redundancy.
{: .prompt-tip }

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

## Why I chose Proxmox: type 1 vs. type 2 hypervisors

A hypervisor lets one physical computer run several virtual machines. I chose Proxmox because I wanted to showcase it, challenge myself with Linux, and run a **type 1 (bare-metal) hypervisor**.

**Type 2** hypervisors, like VirtualBox and VMware Workstation, run as an app on top of a regular operating system, such as the one on my laptop.

**Type 1** hypervisors run directly on the hardware. Proxmox VE uses KVM, which is part of the Linux kernel. Hyper-V and ESXi are other examples.

Take two virtual machines, a Windows server and a Windows client. In VirtualBox, both run inside an app, and that app depends on my laptop's operating system. In Proxmox, the same two VMs sit directly on top of Proxmox. That removes a layer, so there's less overhead. The mini PC can also stay on 24/7 while my laptop is closed. Proxmox can run LXC containers too, which share the host's Linux kernel.

![Comparison of two hypervisor stacks. Type 2: laptop hardware, host operating system, VirtualBox, then virtual machines. Type 1: mini PC hardware, Proxmox VE with Linux and KVM, then virtual machines and LXC containers.](/assets/img/posts/building-my-home-soc/01-type-1-vs-type-2-hypervisors.png)
*Type 2 has a separate host operating system under the hypervisor. Type 1 runs directly on the hardware.*

My Proxmox host is an **HP EliteDesk 800 G5 Mini** that I bought used for about $130. It has an Intel i5-9500T with 6 cores. It came with 8 GB of RAM, and it's now upgraded to 32 GB.

I've built a lab like this before: my [2024 Active Directory lab](/posts/active-directory-homelab/) ran Windows Server 2019 in VirtualBox, and this rebuild will use Windows Server 2025. The newer version isn't the main reason I'm redoing it, though. I want to rebuild it on Proxmox because this is how the industry runs infrastructure in the real world. You can't protect what you don't understand, so I want to at least understand the fundamentals.

## Next up

The Windows Server and client VMs are running. Joining the client to the domain is next. I've kept the [eight-phase roadmap](/projects/) separate so I can update progress as I go.
