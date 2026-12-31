---
title: "My First Active Directory Lab, Part 1: Domain Controller, NAT and DHCP"
date: 2024-01-02 12:00:00 -0500
categories: [Homelab, Windows]
tags: [active-directory, windows-server, dns, dhcp, nat, virtualbox, homelab]
description: "Part 1 of 2: how I built a Windows Server 2019 domain controller in VirtualBox, created a separate admin account, and set up DNS, NAT and DHCP for an internal network."
---

In January 2024, I set out to learn how organizations manage user accounts and computers from one central place. I created two virtual machines in Oracle VirtualBox: a Windows Server 2019 domain controller and a Windows 10 client. This post covers building the server and its network. [Part 2](/posts/active-directory-powershell-users/) covers creating 1,000 users with PowerShell and joining the client to the domain.

Access to the right systems is a big part of security, especially in healthcare, where staff in different roles need different access. As someone working toward becoming a cybersecurity analyst, I wanted to understand how that directory works by building one myself.

*This is a rewrite of my original January 2024 lab. The IP addresses and domain name are examples.*

> **Part 1 of 2: Active Directory homelab**
>
> - **Part 1:** Domain Controller, NAT and DHCP (you are here)
> - **Part 2:** [Creating Users with PowerShell and Joining a Client](/posts/active-directory-powershell-users/)
{: .prompt-info }

> **Summary**
>
> - **What I built:** a Windows Server 2019 domain controller in VirtualBox with two network adapters, one facing the internet and one on a private internal network.
> - **Services on it:** Active Directory Domain Services, DNS, Routing and Remote Access (NAT/PAT), and DHCP.
> - **Admin access:** I created a separate user in an admin OU and gave it rights by adding it to Domain Admins.
> - **Main lesson:** before a client can join a domain, it needs the right IP settings and a DNS server that knows where the domain controller is.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **Virtual networking:** configured two VirtualBox adapters on one server and kept the client on an internal network.
> - **Windows Server administration:** promoted a domain controller and configured DNS and DHCP.
> - **Identity and access:** created an OU and a user, and granted admin rights through a group.
> - **Routing and NAT:** used RRAS to give an internal client outbound internet access.
{: .prompt-tip }

## Key concepts

### Active Directory Domain Services and domain controllers

**Active Directory Domain Services (AD DS)** is Microsoft's central directory. It stores users, computers and groups, and it's used to check who someone is when they sign in. A **domain controller (DC)** is a Windows Server that stores this directory and handles sign-ins.

Without AD, each PC keeps its own local accounts. With AD, one account like `jsmith` can sign in on several domain-joined PCs. A **forest** is the top-level AD environment. I created a new forest because this was my first domain.

### DNS's role in Active Directory

**DNS** turns names into addresses. In AD, it also tells clients where to find domain controllers. Each domain controller publishes **SRV records**, DNS records that point to a service and the server offering it.

For example, a client in `ad.example.test` looks up `_ldap._tcp.dc._msdcs.ad.example.test`, and the domain's DNS server answers with the name of a domain controller. A public DNS server doesn't know about my private domain, which is why clients need to use the domain's own DNS.

![DNS sequence: the domain controller publishes SRV records, the client queries DNS for the SRV record, receives the domain controller name and port, looks up its IP address, and contacts it over LDAP](/assets/img/posts/active-directory-homelab/11-dns-srv-lookup.png)
*The client uses DNS to find the domain controller before contacting it over LDAP.*

### DHCP

**DHCP** automatically gives devices their network settings. A **scope** is the pool of addresses it can hand out.

For example, in `10.10.10.0/24`, the server could keep a fixed address while DHCP hands `10.10.10.100` through `10.10.10.200` to clients. DHCP can also send the **default gateway** (where traffic for other networks goes) and the **DNS server**.

![DHCP DORA sequence between the client and domain controller: broadcast Discover, Offer, Request, and Acknowledge](/assets/img/posts/active-directory-homelab/12-dhcp-dora.png)
*DORA gives the new client an address and the network settings it needs.*

### OUs, users and groups

- A **user** is an account for a person, like `jsmith`.
- An **organizational unit (OU)** is a container that organizes objects. You can also link policies to it. Example: `_USERS` holds employee accounts.
- A **security group** collects accounts so you can grant them the same permissions. Example: five users in a group that can read a shared folder all get that access.

Putting a user in an OU doesn't give it admin rights. In my lab, `_ADMINS` only organized the account. Membership in **Domain Admins** granted the privileges.

### Group Policy basics

A **Group Policy Object (GPO)** applies a set of settings to the users or computers in a domain or OU. For example, a GPO linked to a workstations OU could lock every one of those computers after 10 minutes of inactivity.

I don't have any custom GPOs documented from this lab. They're planned for my next AD build.

### NAT and PAT through RRAS

**Routing and Remote Access Service (RRAS)** is the Windows Server remote access service I used for routing and **NAT** (network address translation). NAT rewrites a private source address as the address of an outside interface. **PAT** (port address translation) lets many internal devices share one outside address by tracking different port numbers.

Example: a client sends a packet from `10.10.10.100`, port `51500`. The DC changes the source to its own outside address and a new port, and remembers the mapping. When the reply returns, the DC uses that mapping to send it back to the client.

![NAT and PAT diagram: the domain controller translates the client source from 10.10.10.100 port 51500 to its outside address and a new port, stores the mapping, and restores the destination when the reply returns](/assets/img/posts/active-directory-homelab/13-nat-pat.png)
*The domain controller remembers the mapping so the reply gets back to the right client.*

## Lab topology

![Active Directory lab topology in VirtualBox: a Windows Server 2019 domain controller connects to the internet through NIC 1 and to a Windows 10 client through NIC 2 on an internal network](/assets/img/posts/active-directory-homelab/01-ad-lab-topology.png)
*The domain controller connects to both networks. The client only connects to the internal network.*

| Device | Adapter | Addressing (example) | Purpose |
| --- | --- | --- | --- |
| Domain controller | NIC 1: VirtualBox NAT | Automatic | Internet access through the host |
| Domain controller | NIC 2: internal network `intnet` | Static, within `10.10.10.0/24`; DNS `127.0.0.1` | Serves the lab network |
| Client | Internal network `intnet` | Automatic, from the DC | Simulates an employee PC |

## Setup steps

1. **Create the server VM with two network adapters.**

    - Created a Windows Server 2019 VM in VirtualBox and attached the VDI virtual disk.
    - Set **Adapter 1** to **NAT**, so the server could reach the internet through my computer.
    - Set **Adapter 2** to **Internal Network** and named it `intnet`. VMs on the same named internal network can communicate with each other, giving me a private network for the lab.
    - Set **Shared Clipboard** and **Drag'n'Drop** to bidirectional, to make moving files and text between my computer and the VM easier.

2. **Name the server and give the internal adapter a static IP.**

    - Renamed the computer before promoting it, so its name would identify it as the domain controller.
    - On the internal adapter, set a static IPv4 address, the mask `255.255.255.0`, and preferred DNS `127.0.0.1`. Clients need to find the server at the same address every time.
    - Left the internal adapter's default gateway empty. The outside adapter already received its network settings automatically, including the way out to the internet.
    - `127.0.0.1` is the loopback address, meaning "this computer." The server would host its own DNS server.

![Windows IPv4 properties for the internal adapter, showing a masked static IP address, subnet mask, empty default gateway and loopback DNS](/assets/img/posts/active-directory-homelab/02-static-ip.png)
*The internal adapter uses a fixed address and points DNS at the server itself. The address is masked.*

3. **Install AD DS and promote the server.**

    - Installed the **Active Directory Domain Services** role from **Server Manager**. This adds the software needed to run the directory.
    - Started **Promote this server to a domain controller** and selected **Add a new forest**, because I didn't have an existing domain to join.
    - This created the domain that would later hold my users and the client computer. DNS was part of the setup, which is why the server could use itself for DNS.

![Active Directory Domain Services Configuration Wizard with Add a new forest selected](/assets/img/posts/active-directory-homelab/03-new-forest.png)
*Creating a new forest starts a new Active Directory environment.*

4. **Create an admin OU and a separate admin user.**

    - In **Active Directory Users and Computers**, created the `_ADMINS` OU and left **Protect container from accidental deletion** checked, to prevent removing it by mistake.
    - Created a user inside that OU, separate from the built-in Administrator account.
    - On the user's **Member Of** tab, added **Domain Admins**. Creating the user in the admin OU wasn't enough; the group membership gave it full administrative privileges.

![Creating the _ADMINS organizational unit with protection from accidental deletion enabled](/assets/img/posts/active-directory-homelab/04-admin-ou.png)
*The admin OU has accidental deletion protection enabled.*

![The admin account's Member Of tab showing Domain Admins and Domain Users](/assets/img/posts/active-directory-homelab/05-admin-group.png)
*Domain Admins membership is what granted administrative rights.*

5. **Install Remote Access and configure NAT.**

    - Installed the **Remote Access** role. The client would only be connected to the internal network, so the server needed to forward its internet traffic.
    - Opened **Routing and Remote Access**, started the setup wizard, and chose **Network address translation (NAT)**.
    - Selected the outside adapter, labeled **INTERNET**, as the public interface. That's the adapter attached to VirtualBox NAT.

![RRAS setup wizard selecting the INTERNET adapter as the public interface for NAT](/assets/img/posts/active-directory-homelab/06-rras-nat.png)
*The NAT wizard lists both adapters. The one labeled INTERNET is the public interface.*

6. **Install DHCP and create a scope.**

    - Installed the **DHCP Server** role, so new clients would receive their settings automatically.
    - Created one IPv4 scope with 101 addresses. The range didn't include the server's static address, which avoids assigning the same address twice.
    - **Authorized** the DHCP server and refreshed the console until the status changed from red to green. Active Directory uses authorization to help prevent unapproved Windows DHCP servers from serving the domain.

Next, in [Part 2](/posts/active-directory-powershell-users/), I create the users and connect the client.

## How the two adapters work together

The server is connected to two networks, and each adapter handles different traffic:

1. Traffic for another machine on the internal subnet goes out the internal adapter.
2. Traffic for the internet goes out the outside adapter toward its default gateway.
3. When the client sends internet traffic, it sends it to the DC's internal address. RRAS translates the source and forwards the packet through the outside adapter.
4. VirtualBox NAT translates it again and sends it through the host. Replies follow the translations back to the client.

NAT lets private addresses share an outside connection, but it isn't a substitute for firewall rules. It also means the DC, the most sensitive machine in the domain, is the one sitting on the edge of the lab network.

## Troubleshooting and lessons learned

- **An OU organizes; a group grants access.** If I want to know who can administer the domain, I need to check group membership, not just which OU an account is in.
- **Domain Admins was more than most tasks need.** **Least privilege** means giving an account only the access required for its job. A help desk user who resets passwords, for example, needs that permission on the employee OU, not full control of the domain.
- **Separate daily and admin accounts.** I created an administrator account with its own login name. To get the full benefit, everyday tasks should happen in a standard user account, with the admin account used only for administrative work. That limits the damage if a daily session opens a malicious file.
- **Shared clipboard and drag and drop cross the VM boundary.** They were convenient, but they let data move between the host and the guest. I'd turn them off when I don't need them.

## What I'd do differently now

Phase 2 of my homelab roadmap rebuilds Windows Server and Active Directory on Proxmox, inside my segmented Homelab network. The server and client VMs are ready for the next steps. This time, I'd plan the structure first:

- Create separate OUs for departments, servers, admins and workstations.
- Use a standard daily account and a separate admin account, and grant access through role-based groups.
- Add Group Policy for password and lockout rules, screen locking and local privileges.
- Keep internet routing on the network's gateway instead of the domain controller.

## Sources

- [Microsoft Learn: Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Microsoft Learn: Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Microsoft Learn: DNS overview](https://learn.microsoft.com/en-us/windows-server/networking/dns/dns-overview)
- [Microsoft Learn: Verify that SRV DNS records have been created](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Microsoft Learn: Install and configure DHCP Server](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server)
- [Microsoft Learn: Creating an Organizational Unit Design](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/creating-an-organizational-unit-design)
- [Microsoft Learn: Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [Microsoft Learn: Group Policy overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [Microsoft Learn: Routing and Remote Access Service (RRAS)](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/dn614140(v=ws.11))
- [Microsoft Learn: Why secure privileged access?](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-accounts)

**Next:** [Part 2: Creating Users with PowerShell and Joining a Client](/posts/active-directory-powershell-users/)
