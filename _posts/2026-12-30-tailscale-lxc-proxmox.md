---
title: "Tailscale in a Proxmox LXC: Secure Remote Access, and the Storage Mistake I Caught Along the Way"
date: 2026-12-30 19:00:00 -0500
categories: [Homelab, Networking]
tags: [tailscale, proxmox, lxc, debian, ssh, zfs, truenas]
description: I installed Tailscale in an unprivileged Proxmox LXC so I can reach the lab remotely, and caught a storage setting that could have put the TrueNAS disk at risk.
---

I want to reach my home lab when I'm not sitting next to it, without opening any ports on my router. Today I did that by installing **Tailscale** inside a small **LXC container** on my Proxmox server. By the end of the day I could SSH into that container from my Mac, from anywhere, with no password and no SSH keys to manage.

It wasn't a straight line. Along the way I hit a missing template, a storage setting that hid the disk I wanted to use, and a disk that turned out to be shared with my TrueNAS VM in a way that could have corrupted my data. Then, at the very end, a pair of backticks made a working SSH session look frozen. I'm writing all of it down, including the mistakes, because the troubleshooting taught me more than the happy path.

I'm still a beginner, so this post explains what each step does and why, in plain English.

Based on [Tailscale's video tutorial](https://www.youtube.com/watch?v=JC63OGSzTQI) and my own notes, checked against the current Tailscale and Proxmox docs.

> **Summary**
>
> - **What I built:** an unprivileged Debian container running Tailscale, so I can reach my lab without opening router ports.
> - **What went wrong:** the Debian template wasn't downloaded, my storage options were missing, and the Proxmox host was also mounting my TrueNAS disk.
> - **The result:** identity-based SSH from my Mac and a TrueNAS ZFS scrub with zero errors.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **Zero-trust remote access:** set up Tailscale to reach my lab without port forwarding on the router.
> - **Linux containers:** created an unprivileged Debian LXC with 512 MB of memory and passed through the TUN device.
> - **Identity-based authentication:** logged in with Tailscale SSH, compared SSH host fingerprints, and administered the container remotely.
> - **Linux administration:** installed updates, enabled startup at boot, and confirmed the container reconnected after a reboot.
> - **Proxmox storage management:** found why local storage was hidden and added the Container content type to it.
> - **ZFS integrity checks:** removed a conflicting host mount from the TrueNAS disk and verified the pool with a clean scrub.
{: .prompt-tip }

## Key concepts

Before touching anything, these are the ideas that made the rest make sense to me.

### LXC container vs. VM

An **LXC container** is an isolated Linux system that shares the Proxmox host's kernel. It runs a full init system (systemd), so it feels like a small VM, but it's much lighter: my container got 512 MB of RAM and was up in seconds. A **virtual machine** virtualizes the hardware and boots its own kernel, which gives stronger isolation but costs more memory and disk. For one small networking service, a container is the right size.

![LXC container sharing the Proxmox host kernel compared with a virtual machine running its own kernel](/assets/img/posts/tailscale-lxc-proxmox/concept-lxc-vs-vm.png)

*It's a bit like choosing between an apartment in a shared building and a separate house with its own foundation.*

### Unprivileged container

In an **unprivileged** container, the container's default admin account is mapped to an ordinary, unprivileged user on the Proxmox host. If something ever broke out of the container, it wouldn't land with administrator privileges on my hypervisor. The trade-off is that host devices are off limits by default, which is exactly why Tailscale needs one extra step (the TUN device, below).

![UID mapping in privileged and unprivileged LXC containers](/assets/img/posts/tailscale-lxc-proxmox/concept-privileged-vs-unprivileged.png)

*Think of a hotel guest who can use everything in their own room, but whose key card won't open the staff offices.*

### TUN device

A **TUN device** is a virtual network interface whose "other end" is a program instead of a physical network card. Programs ask the kernel for one through the file `/dev/net/tun`. Tailscale uses it to create its own interface, `tailscale0`. An unprivileged container doesn't get `/dev/net/tun` unless you pass it through from the host.

![Outbound packet path through the TUN device and tailscaled to a WireGuard peer](/assets/img/posts/tailscale-lxc-proxmox/concept-tun-device.png)

*It's like dropping a letter in the mailbox by your door and letting the post office figure out how to deliver it.*

### Tailnet

A **tailnet** is your private Tailscale network. Every device you sign in gets an address in the `100.64.0.0/10` range (the `100.x.x.x` addresses in my screenshots), and traffic between devices is encrypted.

![Tailscale coordination server and encrypted WireGuard tunnels between tailnet devices](/assets/img/posts/tailscale-lxc-proxmox/concept-tailnet.png)

*Think of an invitation-only group chat where friends can talk privately even when they're in different cities.*

### WireGuard

**WireGuard** is the VPN protocol Tailscale is built on. It handles the encryption between devices. Tailscale adds the parts around it: signing in with an identity, handing out addresses, finding a path between devices, and access rules.

![Why your own device shows a dash in tailscale status](/assets/img/posts/tailscale-lxc-proxmox/tailscale-status-dash.png)
**What you're looking at:** My own PC always shows a dash because there's no tunnel to itself. A line only flips to active when I send that device traffic.

### MagicDNS

**MagicDNS** lets you reach a device by its name instead of its `100.x.x.x` address. It's why I could type `ping remote-access` and `ssh <user>@remote-access` instead of memorizing an IP.

![MagicDNS resolving the name remote-access with the local resolver](/assets/img/posts/tailscale-lxc-proxmox/concept-magicdns.png)

*It's like tapping a friend's name in your phone contacts, which already has their number saved.*

### Tailscale SSH

**Tailscale SSH** lets Tailscale handle SSH authentication based on who you are on your tailnet, so you don't have to create, copy, or rotate SSH keys. It can also require an extra browser check, which is what happened to me on my first connection.

### Key expiry

By default, a device's Tailscale login **expires after a set period** (180 days by default), and the device drops off the tailnet until someone signs it in again. That's good for laptops and phones. For a headless server that nobody sits in front of, it means remote access can silently stop working one day, so people usually disable key expiry on servers.

## Set it up

The screenshots below are annotated: orange boxes mark the important parts, and the numbered badges match the numbered points under each image.


**What I started with:** Proxmox VE 9.3.1 on node `<proxmox-node>`, a Tailscale account, and my Mac with the Tailscale app installed and signed in.

### 1. Download the Debian 12 container template

A container is created from a **template**, a prebuilt base system.

- In the Proxmox web UI, click **local** storage, then **CT Templates**, then **Templates**.
- Search for `debian-12` and download `debian-12-standard_12.12-1_amd64.tar.zst`.

![Searching the Proxmox template list for debian-12](/assets/img/posts/tailscale-lxc-proxmox/02-template-search-debian-12.png)
**What you're looking at:** The template list for `local` storage, filtered by a search.

1. The search box with `debian-12` typed in. A **template** is a ready-made base system (here, a minimal Debian 12) that Proxmox unpacks to create a container. You don't install an OS from an ISO like you would for a VM.
2. The result, `debian-12-standard_12.12-1_amd64.tar.zst`. "standard" means a plain Debian with no extra software, and `.tar.zst` means it's a compressed archive.

**Why it matters:** If this template isn't downloaded, the Template dropdown later is empty and the container can't be created. (Node name blurred.)

![Template download finished with TASK OK](/assets/img/posts/tailscale-lxc-proxmox/03-template-download-task-ok.png)
**What you're looking at:** The task log for the template download.

1. **TASK OK** at the end means Proxmox finished the job successfully. Any other ending, or a red error, means it didn't.

**Why it matters:** Seeing TASK OK is the proof that the template is really stored on the server, not just that the download started.

> **Heads up:** My first attempt at creating the container failed because the template had never actually been downloaded. If the Template dropdown is empty, check this step first. See [Troubleshooting](#troubleshooting).
{: .prompt-warning }

### 2. Create the container, but don't start it

Click **Create CT** (top right of the Proxmox UI) and fill in the tabs:

- **General**
  - **CT ID:** `200`
  - **Hostname:** `remote-access`
  - **Unprivileged container:** checked
  - Set a password for the container's default admin account (keep it in a password manager)
  - **Start after created:** leave it **unchecked**. The TUN device has to be added before the container's first boot, because device changes don't apply to a running container.

![Create CT General tab with ID 200 and hostname remote-access](/assets/img/posts/tailscale-lxc-proxmox/01-create-ct-general.png)
**What you're looking at:** The **General** tab of the Create LXC Container wizard.

1. **CT ID** `200`: the container's number. Every later command, like `pct set 200`, refers to the container by this number.
2. **Hostname** `remote-access`: the container's name. This is also the name MagicDNS later let me use, as in `ssh <user>@remote-access`.
3. **Unprivileged container** is checked. The container's default admin account is mapped to an ordinary user on the Proxmox host, so a breakout wouldn't get administrator privileges on the hypervisor.

**Why it matters:** The unprivileged choice is the safer default, but it has a cost: the container doesn't get the TUN device Tailscale needs. That's why step 3 exists.

- **Template**
  - **Storage:** `local`
  - **Template:** `debian-12-standard_12.12-1_amd64.tar.zst`

![Create CT Template tab with the Debian 12 template selected](/assets/img/posts/tailscale-lxc-proxmox/04-create-ct-template-tab.png)
**What you're looking at:** The **Template** tab.

1. **Storage:** `local`, where the template was downloaded.
2. **Template:** the Debian 12 standard template from step 1.

**Why it matters:** This is where Proxmox decides which base system to unpack into the new container. If this dropdown is empty, the template was never downloaded.

- **Disks**
  - **Storage:** `local`
  - **Disk size:** `8` GiB

![Disks tab with local storage and 8 GiB](/assets/img/posts/tailscale-lxc-proxmox/07-disks-tab-local-8gib.png)
**What you're looking at:** The **Disks** tab, after the storage fix described in [Troubleshooting](#troubleshooting).

1. **Storage:** `local`, the host's own directory storage, now allowed to hold container disks.
2. **Disk size:** `8` GiB, plenty for a small networking service.

**Why it matters:** The disk holds the container's filesystem. Before the fix, the only choice here was **WD**, the disk that belongs to my TrueNAS VM, which is exactly the disk I didn't want to use.

- **CPU:** `1` core
- **Memory:** `512` MB RAM, `512` MB swap
- **Network**
  - **Bridge:** `vmbr0`
  - **IPv4:** DHCP
  - **VLAN Tag:** none
  - **Firewall:** on

![Network tab with DHCP selected](/assets/img/posts/tailscale-lxc-proxmox/08-create-ct-network-dhcp.png)
**What you're looking at:** The **Network** tab.

1. **IPv4: DHCP.** DHCP means the container asks my home router for an address automatically, instead of me typing a fixed one.
2. **Firewall** is checked, so Proxmox's firewall rules apply to this container's network interface.

**Why it matters:** This is the container's normal connection to my home network. Tailscale traffic ends up leaving through this same interface, encrypted. (MAC address blurred.)

- **DNS:** leave it on the host settings
- **Confirm:** check that **Start after created** is unchecked, then click **Finish**

![Confirm tab with Start after created unchecked](/assets/img/posts/tailscale-lxc-proxmox/09-create-ct-confirm.png)
**What you're looking at:** The **Confirm** tab, a summary of every choice.

1. **Rootfs** shows `local:8`: an 8 GiB root filesystem on `local`.
2. **Unprivileged** is `1`, meaning yes.
3. **Start after created** is unchecked.

**Why it matters:** Leaving "Start after created" off is deliberate. The TUN device has to be added before the container's first boot, because device changes don't apply to a container that's already running.

Under **Options**, I also turned on **nesting** (`nesting=1`), which lets the container run things that need nested features.

![Container 200 created, TASK OK](/assets/img/posts/tailscale-lxc-proxmox/10-create-ct-200-task-ok.png)
**What you're looking at:** The task log after clicking **Finish**.

1. Proxmox creates SSH host keys for the new container. A **host key** is the container's identity for SSH: its fingerprint is how a client later checks it's talking to the right machine.
2. **TASK OK**: the container was created.

**Why it matters:** The ED25519 fingerprint shown here matched the one SSH showed me in step 9. Comparing them is how I knew I was logging in to my own container.

### 3. Pass through the TUN device

Open the **host** shell (node > **Shell**) and run:

```bash
pct set 200 --dev0 /dev/net/tun
```

- `pct` is Proxmox's command-line tool for containers.
- `set 200` changes container 200's configuration.
- `--dev0 /dev/net/tun` adds the host's TUN device to the container as its first passed-through device.

Then start the container and step inside it:

```bash
pct start 200
pct enter 200
```

Check that the device is really there:

```bash
ls -l /dev/net/tun
```

```
crw-rw-rw- 1 <user> <group> 10, 200 ... /dev/net/tun
```

The `c` at the start means it's a character device, and `10, 200` is the TUN device's major and minor number. If you see that, the container can create its Tailscale interface.

![Host shell running pct set, pct start, pct enter, and checking the TUN device file](/assets/img/posts/tailscale-lxc-proxmox/13-pct-set-tun-device.png)
**What you're looking at:** The Proxmox host shell, where I gave the container access to the TUN device.

1. `pct set 200 --dev0 /dev/net/tun` adds the host's TUN device to container 200 as its first passed-through device (`dev0`).
2. `pct start 200` boots the container, and `pct enter 200` opens a shell inside it. Notice the prompt changes from the host to `<user>@remote-access`.
3. `ls -l /dev/net/tun` inside the container. The line starts with `c` (a character device) and shows `10, 200`, the TUN device's major and minor numbers.

**Why it matters:** This is the one extra step an unprivileged container needs. Without this device file, Tailscale can't create its `tailscale0` network interface. (Node name blurred.)

### 4. Install Tailscale

Inside the container:

```bash
apt update && apt install -y curl
curl -fsSL https://tailscale.com/install.sh | sh
```

- A fresh Debian template doesn't include `curl`, a tool for downloading from the command line, so install it first.
- The second line downloads Tailscale's official install script and runs it. It adds Tailscale's package repository and installs Tailscale.

![Installing curl inside the container](/assets/img/posts/tailscale-lxc-proxmox/14-install-curl.png)
**What you're looking at:** The shell inside the container.

1. `apt install curl -y`. `curl` is a command-line tool for downloading files, and the fresh Debian template doesn't include it.

**Why it matters:** The next command downloads Tailscale's install script with `curl`, so this has to come first. The `-y` answers "yes" to apt's confirmation automatically.

![Tailscale installation complete](/assets/img/posts/tailscale-lxc-proxmox/15-tailscale-install-complete.png)
**What you're looking at:** The end of Tailscale's install script.

1. The script adds Tailscale's own package repository and installs the `tailscale` package.
2. `Installation complete!` and the hint to run `tailscale up`. It also enabled the `tailscaled` service, the background program that does the actual VPN work.

**Why it matters:** Installing only puts the software on disk. The container isn't on my tailnet yet; that happens when I run `tailscale up`.

### 5. Join the tailnet

```bash
tailscale up --ssh
```

- `tailscale up` connects the container to Tailscale.
- `--ssh` turns on Tailscale SSH for this machine.

The command prints a login link. Open it in a browser and sign in.

![tailscale up --ssh printing a login URL](/assets/img/posts/tailscale-lxc-proxmox/16-tailscale-up-login-url.png)
**What you're looking at:** The output of `tailscale up --ssh`.

1. `tailscale up` starts the connection, and `--ssh` turns on Tailscale SSH for this machine.
2. The login link. Opening it in a browser ties this container to my Tailscale account.

**Why it matters:** Tailscale doesn't use a password typed into the terminal. It uses your existing account login in the browser to approve the new device. (Link blurred, since anyone with it could try to add a device.)

![Tailscale Login successful page](/assets/img/posts/tailscale-lxc-proxmox/17-tailscale-login-successful.png)
**What you're looking at:** The browser page after signing in.

1. "Your device ... has been logged in to" my tailnet. The container is now a member of my private Tailscale network and has its own `100.x.x.x` address.

**Why it matters:** From this point the container can talk to my other Tailscale devices, like my Mac, wherever they are, without any port forwarding on my router. (Tailnet name removed.)

### 6. Check the admin console and disable key expiry

In the [Tailscale admin console](https://login.tailscale.com/admin/machines), the `remote-access` device showed **Connected** with an **SSH** badge, which means Tailscale SSH is on.

- Open the device's **⋯** menu and choose **Disable key expiry**.

![Tailscale admin console showing the remote-access device connected with an SSH badge](/assets/img/posts/tailscale-lxc-proxmox/18-admin-console-device-connected.png)
**What you're looking at:** The `remote-access` device in the Tailscale admin console.

1. The device name, `remote-access`, which came from the container's hostname.
2. The **SSH** badge: Tailscale SSH is enabled on this device, thanks to `--ssh`.
3. **Connected**: the device is online on my tailnet right now.
4. The **⋯** menu, where **Disable key expiry** lives.

**Why it matters:** This one row confirms three things at once: the device joined, it's reachable, and it accepts Tailscale SSH. (Account and IP redacted.)

> **Why disable key expiry?** This container is a headless server. If its key expired, it would drop off my tailnet and I'd lose remote access until I signed it in again from somewhere. For laptops and phones, leave expiry on.
{: .prompt-info }

### 7. Update, start at boot, and reboot

Still inside the container:

```bash
apt upgrade -y
```

This installed about 88 updates.

Then, in the Proxmox UI, open container 200 > **Options** > **Start at boot** and set it to **Yes**, so the container comes back by itself after the host reboots.

```bash
reboot
```

After logging back in:

```bash
tailscale status
```

It showed the container reconnected to the tailnet automatically. That's the proof that Tailscale starts on boot.

![apt upgrade output in the container](/assets/img/posts/tailscale-lxc-proxmox/19-apt-upgrade.png)
**What you're looking at:** The end of `apt upgrade -y` inside the container.

1. "A reboot is required to replace the running dbus-daemon." Some updates, especially to core system services or the kernel, only fully take effect after a restart.
2. `done.` and the prompt back again: the upgrade finished without errors.

**Why it matters:** The reboot in this step wasn't just a test. It also let these updates take effect, and it proved Tailscale comes back on its own afterwards.

![Start at boot set to Yes](/assets/img/posts/tailscale-lxc-proxmox/20-start-at-boot.png)
**What you're looking at:** Container 200's **Options** in Proxmox.

1. The **Start at boot** row in container 200's Options. It still says No here because the dialog hasn't been saved yet.
2. The edit dialog with **Start at boot** checked.

**Why it matters:** If the Proxmox host restarts, for example after a power cut or an update, this setting makes the container start by itself. Without it, remote access would stay down until someone started the container by hand.

![tailscale status after reboot](/assets/img/posts/tailscale-lxc-proxmox/21-tailscale-status-after-reboot.png)
**What you're looking at:** `tailscale status` after the reboot.

1. The container itself, listed by name with its `100.x.x.x` tailnet address.
2. Another device on my tailnet, shown as offline or idle.

**Why it matters:** The container shows up and is connected without me running `tailscale up` again. That's the proof that the Tailscale service starts automatically on boot. (IPs and other device names redacted.)

### 8. Test from my Mac

From my Mac's Terminal:

```bash
ping -c 4 remote-access
```

- `-c 4` sends exactly four pings.
- `remote-access` is the container's name, resolved by MagicDNS to its `100.x.x.x` address.

Result: 4 of 4 replies, 0% packet loss. The first reply took about 86 ms while Tailscale set up the path between the two devices, and the rest came back in about 6, 6 and 16 ms.

![Ping from the Mac to remote-access](/assets/img/posts/tailscale-lxc-proxmox/22-ping-from-mac.png)
**What you're looking at:** Four pings from my Mac to the container, by name.

1. `ping -c 4 remote-access`. The name `remote-access` was turned into a `100.x.x.x` address by **MagicDNS**, so I didn't need to know the IP.
2. The first reply took about 86 ms, while Tailscale was still working out a path between the two devices.
3. The next three replies took about 6, 6 and 16 ms.
4. `4 packets transmitted, 4 packets received, 0.0% packet loss`.

**Why it matters:** Ping proves the two devices can reach each other over the tailnet. The slow first reply is typical while Tailscale sets up the connection; the later replies were much faster. (Username, computer name, and IPs redacted.)

### 9. SSH in over Tailscale

```bash
ssh <user>@remote-access
```

Three things happened:

1. **Host key prompt.** SSH asked whether to trust the container. The ED25519 fingerprint SSH showed me matched the host key that was generated when the container was created (shown in the TASK OK log in step 2). That's how you know you're talking to *your* container and not an impostor.
2. **Tailscale SSH check.** Tailscale asked for an extra browser approval (`https://login.tailscale.com/a/...`).
3. **Success:** `Authentication checked with Tailscale SSH.` and the prompt `<user>@remote-access:~#`.

![SSH login succeeding on remote-access over Tailscale](/assets/img/posts/tailscale-lxc-proxmox/25-ssh-success.png)
**What you're looking at:** My successful SSH login from the Mac.

1. The SSH host key fingerprint matched the ED25519 key generated when the container was created (step 2).
2. Tailscale's extra browser check, which I approved.
3. `Authentication checked with Tailscale SSH.`: Tailscale confirmed who I am, with no SSH key or password.
4. The prompt `<user>@remote-access:~#`: I'm now inside the container.

**Why it matters:** This is the goal of the whole setup: a shell on my home lab from anywhere, authenticated by my Tailscale identity. (Username and IP redacted.)

> **Tip:** If the prompt doesn't appear right after "Authentication checked", press Enter once.
{: .prompt-tip }

### 10. Remote admin test

To prove I could actually manage the box remotely, I updated it over that SSH session:

```bash
apt update && apt full-upgrade -y
apt autoremove -y
```

- `apt update` refreshes the list of available packages.
- `full-upgrade` installs all updates, including ones that add or remove packages.
- `autoremove` cleans out packages that are no longer needed.

It returned `0 upgraded`, because the earlier `apt upgrade` had already brought everything up to date. More importantly, I had just administered a server remotely over Tailscale.

![Remote apt full-upgrade over Tailscale SSH](/assets/img/posts/tailscale-lxc-proxmox/26-remote-apt-full-upgrade.png)
**What you're looking at:** Updating the container over that remote SSH session.

1. The first try, `pt update`: the `a` got cut off, so the shell said `command not found`.
2. The corrected `apt update && apt full-upgrade -y`. `apt update` refreshes the list of available packages, and `full-upgrade` installs them.
3. `0 upgraded, 0 newly installed`: everything was already up to date from the earlier upgrade.

**Why it matters:** Even with nothing to install, this proves I can administer the container remotely over Tailscale. (IP redacted.)

## How it works under the hood

### Creating the interface

1. The Tailscale daemon, `tailscaled`, opens `/dev/net/tun`.
2. It makes an `ioctl` system call asking the kernel to register a new network interface.
3. The kernel creates it. Tailscale names its interface `tailscale0`.

The interface belongs to the process that asked for it. When the daemon stops, the interface and its routes disappear.

### Sending a packet

When a program on the container sends data to a tailnet address, the kernel looks up the route, and that route points to `tailscale0`. The packet goes to `tailscaled`, which encrypts it with WireGuard and sends it out over the container's normal network card (`eth0`) to the other device. On the other side, that device's `tailscaled` decrypts it and hands it to its own network stack. The program that sent the data doesn't know a VPN was involved.

### Why the container needed the device passed through

Containers follow least privilege: they only get what they need. Creating a TUN interface needs the device file plus the `CAP_NET_ADMIN` capability. An unprivileged LXC has that capability over its own network, but not the device file. That's why passing through one device is enough.

### How Tailscale SSH authenticated me

With `--ssh`, `tailscaled` itself handles SSH connections coming in over the tailnet, instead of the regular SSH server checking keys or passwords. It checks the identity of the connecting device on the tailnet. In **check mode**, it also asks for a fresh browser approval, which is the extra step I saw. That's why I never created or copied an SSH key.

### Kernel mode vs. userspace mode

Tailscale can also run without a TUN device, in **userspace networking mode**. It works, but apps have to go through a proxy to use it. Since I control my own Proxmox host, passing through the TUN device and using kernel mode is the simpler and more complete option.

|  | Kernel mode (TUN) | Userspace mode |
| --- | --- | --- |
| **Host access** | Needs `/dev/net/tun` | Needs none |
| **How apps connect** | Any app works, through a normal interface | Apps connect out through a SOCKS5 or HTTP proxy |
| **Good fit** | Your own Proxmox server | Platforms where you can't add devices |

## Troubleshooting

### The template wasn't there

My first try at creating the container failed because the Debian template had never been downloaded. The fix was to actually download it: **local** > **CT Templates** > **Templates**, then download Debian 12, and wait for **TASK OK**.

### The Disks tab only offered "WD"

When I got to the Disks tab, the only storage offered was **WD**.

![Disks tab offering only WD storage](/assets/img/posts/tailscale-lxc-proxmox/05-disks-tab-only-wd.png)
**What you're looking at:** The **Disks** tab on my first try.

1. The storage dropdown only offers **WD**. `local` isn't listed at all.

**Why it matters:** Proxmox only lists storage that is allowed to hold container disks. `local` wasn't, and `local-lvm` had been deleted earlier, so the only option left was WD, which turned out to be the TrueNAS disk.

**Cause:** I had deleted `local-lvm` earlier (a tip from a YouTube video), and `local` (the directory `/var/lib/vz`) wasn't allowed to hold the **Container** content type. Proxmox only lists storage that is allowed to hold container disks.

**Fix:** **Datacenter** > **Storage** > **local** > **Edit** > **Content**, and add **Container**.

![Editing local storage content types](/assets/img/posts/tailscale-lxc-proxmox/06-edit-local-storage-content.png)
**What you're looking at:** The **Edit: Directory** dialog for `local` storage.

1. The **Content** dropdown, which controls what kinds of things a storage is allowed to hold.
2. **Container** in that list. Adding it lets `local` store container disks.

**Why it matters:** A storage can exist and still be hidden from the Disks tab if its content types don't include Container. This one checkbox was the fix.

After that, `local` showed up on the Disks tab.

### The bigger problem: WD was the TrueNAS disk

Looking into WD turned up something more serious. **WD** was a directory storage at `/mnt/pve/WD`, mounted read-write from `/dev/sda1` (ext4) on the Proxmox host. But that same disk, the 1 TB WD My Passport (`sda`), is passed through whole to my TrueNAS VM (105), where it holds the ZFS pool **Lion**.

Two systems writing to one disk, each unaware of the other, is a recipe for corruption.

I diagnosed it on the host with:

```bash
cat /etc/pve/storage.cfg
findmnt
lsblk -o NAME,SIZE,MODEL,SERIAL,MOUNTPOINT
```

- `storage.cfg` lists every storage Proxmox knows about, and showed WD pointing at `/mnt/pve/WD`.
- `findmnt` shows what is mounted where, and showed `/mnt/pve/WD` mounted from `/dev/sda1`.
- `lsblk` lists disks and partitions with model, serial, and mount point, and tied `sda1` to the WD My Passport.

Here's what that looked like (serials redacted):

```text
dir: WD
        path /mnt/pve/WD
        content images,rootdir,vztmpl,iso,snippets,backup
        is_mountpoint 1
        nodes <proxmox-node>
```

```text
NAME           SIZE MODEL                             SERIAL       MOUNTPOINT
sda          931.5G WDC WD10JMVW-11AJGS2              <redacted>
└─sda1       931.5G                                                /mnt/pve/WD
nvme0n1      238.5G SK hynix PC601 HFS256GD9TNG-L2A0A <redacted>
├─nvme0n1p2      1G                                                /boot/efi
└─nvme0n1p3  237.5G
  ├─pve-swap     8G                                                [SWAP]
  └─pve-root 229.5G                                                /
```

That `sda1 ... /mnt/pve/WD` line is the smoking gun: the host had a filesystem mounted on the exact disk TrueNAS was using for ZFS.

**Fix:**

1. Remove **WD** under **Datacenter** > **Storage**.
2. On the host:
   ```bash
   umount /mnt/pve/WD
   systemctl disable --now mnt-pve-WD.mount
   grep -i wd /etc/fstab
   ```
   - `umount` unmounts it now.
   - `systemctl disable --now` stops the mount unit and keeps it from mounting again at boot.
   - `grep` in `/etc/fstab` checks for any leftover mount entry. It came back empty.

**Verify:** In the TrueNAS **Storage Dashboard**, Lion was **Online** with no errors. Then I ran a manual scrub, which finished with **0 errors** in 17 seconds.

![TrueNAS Storage Dashboard showing Lion online](/assets/img/posts/tailscale-lxc-proxmox/11-truenas-storage-dashboard-lion.png)
**What you're looking at:** The TrueNAS **Storage Dashboard** after removing the conflicting mount.

1. The **Lion** pool is **Online**, with no errors.
2. **Storage Health** shows no errors on the pool.

**Why it matters:** This is the first check that the TrueNAS pool survived the host having mounted its disk. (Admin username blurred.)

![TrueNAS scrub finished with 0 errors](/assets/img/posts/tailscale-lxc-proxmox/12-truenas-scrub-zero-errors.png)
**What you're looking at:** The result of a manual **scrub** on Lion. A scrub reads every block in a ZFS pool and checks it against its checksum, to find silent corruption.

1. **Online, no errors.**
2. **Last Scan Errors: 0.**
3. **Last Scan Duration: 17 seconds.**

**Why it matters:** A clean scrub is stronger evidence than the dashboard alone: ZFS actually read the data and found nothing damaged.

> **Lesson:** A disk that is passed through to a VM must never be mounted or used as storage on the Proxmox host. Before using any disk on the host, check with `lsblk` who else is using it.
{: .prompt-warning }

### The SSH session looked stuck

My first SSH attempt looked frozen. The command I had typed was:

```
`ssh <user>@remote-access`,
```

I had copied the backticks and the comma along with the command. In zsh (the default Mac shell), backticks mean **command substitution**: run what's inside and replace it with its output. So SSH actually connected, but its output was swallowed, and afterwards I got `zsh: command not found: ^M`.

**Fix:** Press **Ctrl + C** (or open a new Terminal window), and type the command with no backticks and no comma.

![First SSH attempt typed with backticks](/assets/img/posts/tailscale-lxc-proxmox/23-ssh-first-attempt-backticks.png)
**What you're looking at:** My first SSH attempt from the Mac.

1. The prompt shows `ssh <user>@remote-access` with backticks around it, left over from copying formatted text.

**Why it matters:** In zsh, backticks mean **command substitution**: run what's inside and replace it with its output. SSH did connect, but its output was captured instead of shown, which made the session look frozen. (Username and IPs redacted.)

![Authentication checked but the session appears stuck](/assets/img/posts/tailscale-lxc-proxmox/24-ssh-auth-checked-stuck.png)
**What you're looking at:** The same attempt, after authentication.

1. `Authentication checked with Tailscale SSH.` appears, but no shell prompt follows.

**Why it matters:** The login had actually worked. The missing prompt was caused by the backticks, not by Tailscale or the container. Typing the command without them fixed it.

> **Tip:** Code formatting in a blog or chat is just for display. Only type the text inside it.
{: .prompt-tip }

### A typo during the remote update

My first try at the remote update was `pt update`, which gave `command not found`. The `a` in `apt` got cut off. Easy fix, and a good reminder to read the command before pressing Enter.

### Other common problems

- **/dev/net/tun is missing in the container:** check that you edited the right container ID, then fully stop and start the container.
- **curl: command not found:** run `apt update`, then `apt install curl`.

## What's next

- **Remote access to the whole server (parked):** right now only the container is on Tailscale. To open the Proxmox web UI from outside my house, I can either turn this container into a **subnet router** (a doorway into my home network) or install Tailscale directly on the Proxmox host. Later I'd lock access down with Tailscale ACLs.
- **Phase 2: Windows Server + Active Directory.** Install Windows Server, promote it to a domain controller, and join my Windows 11 client to the domain.
- **Phase 3: Wazuh SIEM.** Install Wazuh and put agents on the domain controller, Windows 11, and my Ubuntu machines.
- **Phase 4: Attack and detect.** Use Kali to run attacks, find them in Wazuh, and write detections.

## Sources

- [How to install Tailscale in an LXC on Proxmox](https://www.youtube.com/watch?v=JC63OGSzTQI), Tailscale on YouTube
- [Tailscale in LXC containers](https://tailscale.com/kb/1130/lxc-unprivileged), Tailscale Docs
- [Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh), Tailscale Docs
- [MagicDNS](https://tailscale.com/kb/1087/magicdns), Tailscale Docs
- [Key expiry](https://tailscale.com/kb/1028/key-expiry), Tailscale Docs
- [Subnet routers](https://tailscale.com/kb/1019/subnets), Tailscale Docs
- [Userspace networking mode](https://tailscale.com/kb/1112/userspace-networking), Tailscale Docs
- [Linux Container](https://pve.proxmox.com/wiki/Linux_Container), Proxmox VE Wiki
- [Proxmox VE Storage](https://pve.proxmox.com/wiki/Storage), Proxmox VE Wiki
- [pct - Tool to manage Linux Containers](https://pve.proxmox.com/pve-docs/chapter-pct.html), Proxmox VE Documentation
- [TrueNAS on Proxmox, Part 2](/posts/truenas-on-proxmox-fixed/), my previous post
