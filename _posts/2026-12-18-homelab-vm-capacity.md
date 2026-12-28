---
title: How Many Virtual Machines Can I Run on My Homelab?
date: 2026-12-18 14:00:00 -0500
categories: [Homelab, Infrastructure]
tags: [proxmox, virtualization, hardware]
description: I worked out a memory budget for my 32 GB Proxmox host to see what an i7, DDR5 or more RAM would change.
---

My [Home SOC lab](/posts/building-my-home-soc/) has a Windows Server VM running Active Directory and a Windows client VM. As I plan to add Wazuh, I want to know how much room I have left on my HP EliteDesk 800 G5 Mini. Would an i7 help more than extra RAM? What about DDR5?

**Research note** · These are planning estimates. I haven't benchmarked different processors or memory types.

## Starting with 32 GB

I upgraded the EliteDesk from 16 GB to 32 GB. For a first estimate, I'll set aside 8 GB for Proxmox and spare capacity, then budget 4 GB for each VM. Those are assumptions for this example, not requirements.

That leaves 24 GB for guests. Dividing by 4 gives me **six VM allocations**. If I doubled the total memory to 64 GB and kept the same reserve, I'd have 56 GB for guests, enough for **fourteen allocations**.

<figure aria-labelledby="capacity-caption">
  <figcaption id="capacity-caption">Estimated VM slots at 4 GB each</figcaption>
  <div class="mt-3"><strong>32 GB</strong> · 6 VMs</div>
  <div aria-hidden="true" class="rounded overflow-hidden" style="background:var(--sidebar-hover-bg)">
    <div style="background:var(--accent);width:42.857%;height:1rem"></div>
  </div>
  <div class="mt-3"><strong>64 GB</strong> · 14 VMs</div>
  <div aria-hidden="true" class="rounded overflow-hidden" style="background:var(--sidebar-hover-bg)">
    <div style="background:var(--accent);width:100%;height:1rem"></div>
  </div>
</figure>

The extra 32 GB buys eight more slots in this model because I'm only reserving 8 GB once per host.

## Would an i7 or DDR5 change the count?

| Example configuration | RAM available to guests | 4 GB slots |
| --------------------- | ----------------------: | ---------: |
| Core i5, 32 GB DDR4   |                   24 GB |          6 |
| Core i7, 32 GB DDR4   |                   24 GB |          6 |
| Core i7, 32 GB DDR5   |                   24 GB |          6 |
| Core i5, 64 GB DDR4   |                   56 GB |         14 |

These are hypothetical systems. The table counts memory allocations only. It can't tell me how responsive six busy VMs would feel.

For an **i5 versus i7** comparison, I'd need the exact processor models and a repeatable workload. Six guests sitting idle are a different test from six starting up together.

For **DDR4 versus DDR5**, I'd want to measure how quickly the same workload finishes. Changing memory generation while keeping capacity at 32 GB leaves the same 24 GB guest budget. I'd also check hardware compatibility before pricing an upgrade.

## What happens if one VM needs more?

Suppose I budget 4 GB each for the domain controller and Windows client, then set aside 8 GB for a future monitoring VM. That's 16 GB out of my 24 GB guest budget. I could fit two more 4 GB guests, bringing the total to **five VMs** instead of six. The monitoring allocation is just an example until I size it for my lab.

## What I'll measure next

1. Record CPU utilization, memory use and disk activity with the server and client idle.
2. Start both VMs together and compare the peaks with normal use.
3. Repeat those checks after adding Wazuh and collecting logs.

For now, I have a memory budget and a way to test it. Before buying hardware, I want to see which resource actually runs short during the work I do.
