---
title: "TrueNAS on Proxmox, Part 2: Fixing the Duplicate Serial Error and Sharing My First Dataset"
date: 2026-12-29 15:00:00 -0500
categories: [Homelab, Storage]
tags: [proxmox, truenas, zfs, smb, storage, least-privilege]
description: I assigned unique serial numbers to the TrueNAS VM disks, created the Lion pool, and opened an SMB share with a least-privilege user.
---

In [my last post](/posts/truenas-on-proxmox/), my ZFS pool was stuck. TrueNAS refused to create it and told me:

```
Disks have duplicate serial numbers: None (sda, sdb)
```

My working hypothesis was that the VM was presenting both disks without distinct serial numbers. Today I confirmed it, fixed it, and went all the way from an empty drive to a working network share.

> **Summary**
>
> - **The problem:** neither disk in my TrueNAS VM had a serial number, so TrueNAS couldn't create a ZFS pool.
> - **The fix:** I assigned a unique serial to each disk in Proxmox.
> - **The result:** a ZFS pool and an SMB share for a user with no admin, shell, or SSH access.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **Root cause analysis:** traced a ZFS error to Proxmox presenting both virtual disks without serial numbers.
> - **Proxmox administration:** checked the VM configuration, copied the existing boot disk settings, and assigned unique serials.
> - **ZFS storage:** created a single-disk pool and a dataset for backups.
> - **SMB file sharing:** shared the dataset, set SMB to start automatically, and connected from Windows.
> - **Least privilege:** created a share-only user and confirmed it couldn't log in to the TrueNAS admin UI.
> - **Authentication troubleshooting:** used the Windows login prompt to separate network problems from account problems.
{: .prompt-tip }

## The setup

- **Host:** Proxmox VE node `<proxmox-node>`
- **VM:** TrueNAS SCALE 25.10 (VM 105), 2 vCPUs, 8 GB RAM
- **Boot disk (`scsi0`):** 32 GB qcow2 virtual disk
- **Data disk (`scsi1`):** 1 TB WD My Passport (WD10JMVW, a 2.5" 5400 RPM HDD) over USB

![Proxmox hardware tab for VM 105 before the fix](/assets/img/posts/truenas-on-proxmox-fixed/proxmox-hardware-before.png)
_VM 105 before the fix: neither disk line has a serial= option. (Disk ID and MAC redacted.)_

## Root cause: Proxmox doesn't pass a serial number by default

The key word in the error was **None**. Proxmox gives a VM its disks without any serial number unless you set one. So TrueNAS saw two disks that both reported "None" and, reasonably, refused to build a pool on disks it couldn't tell apart.

In Part 1, I'd swapped the drive between its `ata-` and `usb-` identifiers. That changed *how Proxmox finds the disk on the host*, but it did nothing for *what serial the VM sees*. That's why it didn't help.

> **Key concept: host path vs. guest identity.** The `/dev/disk/by-id/...` path tells Proxmox which physical disk to hand to the VM. The `serial=` option controls what the guest OS sees as that disk's serial number. ZFS and TrueNAS track disks by serial, so they need the second one.

Notice the error also listed `sda`, the **boot disk**. Both disks needed a serial, not just the USB drive.

## The fix

### 1. Identify the drive on the host

From the Proxmox host shell (node > **Shell**):

```bash
lsblk -o NAME,SIZE,MODEL,TRAN
```

```
NAME     SIZE   MODEL                  TRAN
sda      931.5G WDC WD10JMVW-11AJGS2   usb
└─sda1   931.5G
```

Then I listed only the stable IDs pointing at that disk:

```bash
ls -l /dev/disk/by-id/ | grep 'sda$'
```

It showed three names for the same drive: an `ata-` ID, a `usb-` ID, and a `wwn-` ID. I chose the `ata-` ID because it's stable and already contains the drive's real serial.

### 2. Shut down the VM

Hardware changes on a running VM are only queued as pending changes. I did a full **Shutdown**, not a Reboot.

### 3. Check the current config before touching the boot disk

```bash
qm config 105
```

I copied the existing `scsi0` value exactly. One wrong character in a boot disk line can make a VM unbootable, so I wasn't going to retype it from memory.

### 4. Assign serials to both disks

```bash
# Boot disk: same settings as before, plus a serial
qm set 105 -scsi0 local:105/vm-105-disk-0.qcow2,iothread=1,size=32G,ssd=1,serial=TNBOOT01

# Data disk: stable ata- path plus the drive's real serial
qm set 105 -scsi1 /dev/disk/by-id/ata-WDC_WD10JMVW-11AJGS2_<DRIVE-SERIAL>,serial=<DRIVE-SERIAL>
```

### 5. Verify

```bash
qm config 105
```

```
scsi0: local:105/vm-105-disk-0.qcow2,iothread=1,serial=TNBOOT01,size=32G,ssd=1
scsi1: /dev/disk/by-id/ata-WDC_WD10JMVW-11AJGS2_<DRIVE-SERIAL>,serial=<DRIVE-SERIAL>,size=953837M
```

Both lines ended in `serial=...`. I booted TrueNAS, and the pool creation that had failed for days went through on the first try.

> **Security habit:** I've redacted the drive's serial in this post. It's low risk on its own, but scrubbing hardware identifiers before publishing is a good default.

## Building the pool, dataset, and share

### Pool: `Lion`

**Storage > Create Pool**, named `Lion`, with a **Stripe** layout on the single 1 TB disk.

> **Key concept: stripe means no redundancy.** A single-disk stripe has zero fault tolerance. If this drive dies, the data is gone. That's acceptable for a lab, but it isn't a backup strategy yet. Next steps are adding a second disk for a mirror and keeping copies of anything important somewhere else.

### Dataset: `Lion/backups`

**Datasets > Add Dataset** under `Lion`, named `backups`, with the **SMB** preset and **Create SMB Share** checked.

![TrueNAS Add Dataset form with SMB preset](/assets/img/posts/truenas-on-proxmox-fixed/truenas-add-dataset-smb.png)
_Creating Lion/backups with the SMB preset and an SMB share in one step._

> **Key concept: choose the preset up front.** The SMB preset sets things like case-insensitivity and ACL behavior that Windows clients expect, and some of those properties can't be changed after the dataset exists. Pick the preset based on how the data will be accessed *before* you click Save.

I also made sure the SMB service is running and set to **Start Automatically** under **System > Services**, so the share comes back on its own after a reboot.

### A least-privilege user for the share

Rather than connecting with the admin account, I created a dedicated user under **Credentials > Users**:

| Setting | Value |
|---|---|
| Username | `shareuser` |
| SMB Access | ✅ Enabled |
| TrueNAS Access (web UI admin) | ❌ Disabled |
| Shell Access | ❌ Disabled |
| SSH Access | ❌ Disabled |
| Password | Generated and stored in my password manager |

![TrueNAS Add User form with only SMB Access checked](/assets/img/posts/truenas-on-proxmox-fixed/truenas-add-user-least-privilege.png)
_The shareuser account: SMB Access only. No web UI, shell, or SSH._

> **Key concept: least privilege.** Every account should have exactly the access it needs and nothing more. This user exists to read and write files over SMB, so that's the only thing it can do. If its password ever leaks, an attacker gets a file share, not a shell on my NAS or control of the admin UI. It's the same principle I'd apply to service accounts in a production environment, and the kind of thing a threat hunter checks first after a compromise: what could this account actually reach?

## Testing the share

From my Windows PC, I opened the share with **Win+R**:

```
\\<truenas-ip>\backups
```

It didn't work on the first try, and the troubleshooting taught me more than the success did:

1. **"The specified network password is not correct."** I'd filled out the user form but never clicked Save, so the account didn't exist yet. The fact that Windows got to a login prompt at all told me the network path and firewall were fine and the problem was authentication.

   ![Windows network credentials prompt showing password error](/assets/img/posts/truenas-on-proxmox-fixed/windows-smb-password-error.png)
   _The prompt itself proved the network path worked. The account just didn't exist yet._

2. **Windows sends the wrong account by default.** Windows can send the username as a user on the *local PC* instead of the server. Entering it as `<truenas-ip>\shareuser` (via **More choices > Use a different account**) points it at the TrueNAS account.
3. **The browser login rejected `shareuser`.** Typing `http://<truenas-ip>` opens the TrueNAS **admin** web UI, not the share. `shareuser` has no TrueNAS Access by design, so "Wrong username or password" there was least privilege working exactly as intended. SMB shares open in File Explorer (or Finder with `smb://`), not a browser.

![TrueNAS web login rejecting the shareuser account](/assets/img/posts/truenas-on-proxmox-fixed/truenas-webui-rejects-abel.png)
_Least privilege in action: the share-only account can't log in to the admin UI._

![Windows Run dialog with the UNC path to the share](/assets/img/posts/truenas-on-proxmox-fixed/windows-run-unc-path.png)
_The right way in: a UNC path from Win+R._

After that, File Explorer opened `Network > <truenas-ip> > backups`: an empty folder ready for files.

![Windows File Explorer showing the connected backups share](/assets/img/posts/truenas-on-proxmox-fixed/windows-smb-share-connected.png)
_Success: the TrueNAS share mounted in File Explorer._

## What I learned

- **Read the error literally.** "None" was the whole answer. It pointed at the serial, not the disk path.
- **Host path and guest identity are different things.** Changing the `by-id` path never could have fixed a missing serial.
- **Check the config before editing it,** especially the boot disk.
- **Least privilege starts at home.** A file-share account doesn't need a shell, and seeing it get rejected by the admin UI proved the restriction works.
- **Narrow the problem by layers.** A login prompt means the network is fine and the problem is authentication. Fix the layer that's actually failing.
- **USB plus ZFS is fine for a lab, not for production.** A USB hiccup can knock a pool offline. The sturdier setup is passing a whole SATA controller or HBA through to the VM.

## Next steps

- [x] Test SMB access from Windows
- [ ] Set up periodic snapshots on `Lion/backups`
- [ ] Plan a second disk (mirror) or an offsite copy
- [ ] Build the Windows VMs and the Wazuh SIEM for the home SOC

