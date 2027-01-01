---
title: "TrueNAS on Proxmox, Part 1: Why My ZFS Pool Is Still Pending"
date: 2026-12-18 14:30:00 -0500
categories: [Homelab, Infrastructure]
tags: [truenas, proxmox, zfs, storage]
description: I installed TrueNAS and attached a 1 TB external drive. When I tried to create a ZFS pool, TrueNAS reported the same missing serial number for both disks.
---

**In progress · December 18, 2026**

I could log in to TrueNAS and see two disks. But when I tried to create my first **ZFS pool**, TrueNAS couldn't tell them apart by **serial number**. That's where my storage project stands today.

I want a central place for files and backups in my [Proxmox lab](/posts/building-my-home-soc/). My longer-term goal is to practice recovering data, including what happens when a disk fails.

> **Skills demonstrated in this homelab**
>
> - **Proxmox administration:** installed a TrueNAS VM, gave it 8 GB of memory and a 32 GB boot disk, and configured web access.
> - **Linux storage management:** found persistent disk identifiers in `/dev/disk/by-id/` and attached a USB drive as a SCSI disk.
> - **Troubleshooting:** tested two disk identifiers and used the error message to form a hypothesis about missing serial numbers.
> - **Capacity planning:** documented the VM's memory use and the lack of redundancy in a single-disk stripe.
{: .prompt-tip }

## What I deployed

| Component | Configuration |
| --- | --- |
| Hypervisor | Proxmox VE |
| Guest | TrueNAS, installed with web access configured |
| Memory | 8 GB |
| Boot disk | 32 GB |
| Data disk | 1 TB WD My Passport, external USB drive |

The 8 GB allocation is one reason I wanted to [work out a memory budget](/posts/homelab-vm-capacity/). This VM alone takes two of the 4 GB slots in that estimate.

## From the host to the guest

After installation, I removed the virtual CD/DVD drive from the VM. In the Proxmox host shell, I listed the **persistent disk identifiers**.

```bash
ls /dev/disk/by-id/
```

I located the external drive and mapped it to the VM as a second **SCSI disk**. Here's the command pattern with the VM and disk identifiers removed.

```bash
qm set "$VM_ID" -scsi1 "/dev/disk/by-id/$DISK_ID"
```

I first used the ATA identifier. When pool creation failed, I tried the USB identifier for the same drive and went back to the TrueNAS web interface.

## Where pool creation stopped

TrueNAS reported a topology error.

```text
Disks have duplicate serial numbers: None (sda, sdb).
```

The key word for me was `None`. I had changed the path Proxmox used to find the disk. That didn't establish what serial number TrueNAS could read from either device.

My working hypothesis is that the VM is presenting both disks without distinct serial numbers. I haven't confirmed the cause yet. I'll compare the VM hardware configuration with the device information inside TrueNAS, then check whether I need to assign unique **virtual serials**. Before I retry, I'll verify which disk is the boot device and which is the intended data disk.

## What one drive can teach me

I selected **Stripe** for the test because I have one data drive. The 32 GB boot disk doesn't count as a second copy of my data. If the external drive fails, this layout has no **redundancy**.

| Layout I'm studying | Disk failures tolerated |
| --- | --- |
| Single-disk stripe | None |
| Two-disk mirror | One |
| RAIDZ1 | One per vdev |
| RAIDZ2 | Two per vdev |

Only the single-drive layout is part of this attempt. The others are options I want to explore as the lab grows.

## What comes next

1. Verify Proxmox updates and resolve the disk identity issue.
2. Create the ZFS pool and **datasets**, then set up **SMB** and **NFS** shares with user permissions.
3. Schedule **snapshots** and **automated backups**.
4. Test a restore and document the final storage architecture.

I'll consider the backup portion complete once I can recover a file and verify its contents.

**Update (Dec 30, 2026):** I fixed it. See [Part 2](/posts/truenas-on-proxmox-fixed/).
