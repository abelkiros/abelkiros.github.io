---
title: "Active Directory Part 1: Windows Server 2022 Domain Controller Build"
date: 2027-01-02 12:00:00 -0500
categories: [Homelab, Windows]
tags: [active-directory, windows-server, dns, proxmox, homelab]
description: I built a Windows Server 2022 Core VM on Proxmox, renamed it DC01, and promoted it to the first domain controller of a new forest, with DNS on the same server.
---

Here's how I built a Windows Server 2022 domain controller on Proxmox. The domain name and IP addresses below are examples.

> **Summary** (Part 1 complete)
>
> - What I built: a Windows Server 2022 (Server Core) VM on Proxmox, renamed DC01, with a static IP, Remote Desktop, and the AD DS role.
> - What I did: promoted it to the first domain controller of a new forest, `ad.lab.home.arpa` (short name LAB), with DNS on the same server.
> - The catch: the first promotion failed on a weak Safe Mode password. Nothing changed, and the retry worked.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - Proxmox VM setup: built VM 101 (2 vCPU, 4 GB RAM, 50 GB disk, e1000 NIC) on the Homelab VLAN and installed Windows Server 2022 (Server Core).
> - Windows Server Core administration: configured the server entirely from PowerShell, with no GUI.
> - Static IP configuration: checked that the address didn't respond to ping, removed the old DHCP route, and set 192.168.x.x/24 with New-NetIPAddress.
> - Remote access: enabled RDP with a registry change and a firewall rule, then connected with mstsc.
> - Active Directory deployment: installed the AD DS role and promoted DC01 to a new forest, which created the AD-integrated DNS zone for the domain.
> - Verification: confirmed the domain and NetBIOS name with Get-ADDomain, and confirmed the new FQDN in the RDP certificate.
> - DNS configuration: pointed DC01 at itself, set the router as a DNS forwarder, and tested A, SRV and internet lookups.
> - Domain naming: chose a `home.arpa` domain (RFC 8375) and set an explicit NetBIOS name.
> - Troubleshooting: fixed a parameter typo, a registry path with a stray space, a failed RDP login, and a failed promotion prerequisite check.
{: .prompt-tip }

## Key concepts

### Domain

A **domain** is a group of computers and users managed from one place, with one shared set of accounts and rules. Think of a neighborhood with one address book: everyone in it is listed there, and everyone checks against the same list.

![Diagram of the ad.lab.home.arpa domain](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-domain.png)

_It's like having one employee badge that opens every office in the building. Without it, you'd need a separate badge for each office, and someone would have to keep track of all of them._

### Forest

The **forest** is the top-level container in Active Directory. It can hold more than one domain, and it is the real security boundary. Creating my first domain also created the forest, like founding a city when you build its first neighborhood.

![Diagram of an Active Directory forest](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-forest-microsoft.png)

_You can compare it to a company with several branches. The branches already trust each other, but a different company across the street doesn't get in unless someone makes a separate agreement._

### Domain controller

A **domain controller** is a Windows Server running AD DS that holds a writable copy of the domain database, NTDS.dit: every user, computer and group, their password hashes, and their group memberships. It is also the Key Distribution Center for Kerberos. When someone signs in as LAB\\Administrator, the client first uses DNS to find a DC (an SRV record lookup), then sends the sign-in request. DC01 checks the credentials against its database and either issues a Kerberos ticket or denies access. The DC also runs DNS for the domain, serves Group Policy from SYSVOL, and replicates its database to any other DCs added later, so one can fail without taking down logins. DC01 is the neighborhood's front desk: when someone signs in, DC01 checks their ID.

![Diagram of domain controller DC01](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-domain-controller.png)

_Signing in is a lot like checking into a hotel. You find the reception desk and prove who you are, then either get a key card or get turned away. It's the bouncer and the phone book for the whole network in one: it knows everyone who's allowed in, checks IDs at the door, and tells computers where to find each other._

### DNS

**DNS** is the phone book that turns names like `dc01.ad.lab.home.arpa` into IP addresses. It is organized like a tree, read right to left: arpa, then home, then lab, then ad, then dc01. Computers find domain controllers through special DNS records (SRV records), so AD doesn't work without DNS, which is why the promotion installed DNS on DC01. Two record types matter most here: an A record maps a name to an IPv4 address (the street address), and an SRV record maps a service to a server and port (the lobby sign saying which door LDAP is behind).

![Diagram of DNS name lookup for the lab domain](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-dns.png)

_Imagine mailing a package from somewhere unfamiliar: start with the country, then narrow it down to the city, the street, and the house. If your local post office doesn't know where to send it, it hands the package to another post office._

### Static IP vs DHCP

A **DHCP address** is borrowed and can change. A **static IP** is set by hand and never moves. A domain controller needs a static IP because every domain-joined computer needs a predictable address for its DNS server.

![Diagram comparing static IP and DHCP](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-static-vs-dhcp.png)

_Borrowing an address is fine for most devices, like taking whichever hotel room is free that night. The main office, though, needs to stay where it is so everyone can keep finding it._

### SYSVOL

**SYSVOL** is the shared folder on every domain controller that holds Group Policy files and logon scripts. Computers in the domain read their rules from it.

![Diagram of the SYSVOL share](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-sysvol.png)

_Think of a notice board in a staff room where the workplace rules are posted. Everyone reads the same board when they arrive, so nobody has to go desk to desk to explain a change._

### NetBIOS name

The **NetBIOS name** is the short, older-style domain name, up to 15 characters. Here it's LAB, which is why logins look like LAB\\Administrator. I set it explicitly, because otherwise Windows would have taken the first label and used AD.

![Diagram of the DNS name and NetBIOS name LAB](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-netbios.png)

_Think of someone who goes by both a full name and a shorter nickname. Either one gets you to the same person, but the shorter one is quicker to write down._

### DSRM password

The **Directory Services Restore Mode password** is the emergency recovery key set when the forest is created. It signs in to a local repair mode when Active Directory itself won't start. It must meet complexity rules, which is what tripped the first attempt, and it lives in the password manager, never in notes.

![Diagram of Directory Services Restore Mode](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-dsrm.png)

_It's like keeping a spare key to a shop in a safe at home. You won't need it on a normal day, but it gets you inside to make repairs if the main entrance stops working._

### RDP

**Remote Desktop Protocol** lets me reach the server's screen from my PC. Enabling it took two changes: flipping the `fDenyTSConnections` registry value to 0 and opening the Remote Desktop firewall rule.

![Diagram of Remote Desktop access to DC01](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-rdp.png)

_Imagine using another computer without leaving your desk. Its screen appears on your screen, and you control it with your own keyboard and mouse._

### PowerShell

**PowerShell** is the command line I used to configure the server. Each command is a verb-noun pair, like `Install-ADDSForest`, and each parameter starts with a dash and tells the command how to run. I kept the Step 8 command on one line so it's easy to copy.

![Diagram of a PowerShell command and the pipeline](/assets/img/posts/active-directory-domain-controller-server-2022/ad-concept-powershell.png)

_It's a bit like ordering a sandwich: say what you want, then add the details, like which bread and toppings to use. Once that's done, another step can pick up where the first one left off._

## Active Directory as a tree

> **Who this section is for:** it's a refresher I can come back to, and a mini-tutorial for peers with no Active Directory background. No prior AD knowledge is needed. It covers how AD is organized, the hierarchy of forest, domain, OUs and objects, what my forest looks like right now, and a short recap.
{: .prompt-info }

### What Active Directory is

Active Directory Domain Services (AD DS) is Microsoft's directory service. It is a central database of users, computers and groups, plus the services that use it. Kerberos handles authentication (proving who you are), group membership and permissions handle authorization (what you're allowed to do), LDAP is how programs query the directory, and Group Policy pushes settings. Domain controllers store the database and replicate it to each other.

*Without AD, every computer keeps its own list of users and passwords. With AD, there's one list that every computer trusts, so you sign in once with one account, and IT manages access from one place. That's why so many company networks run on it, and why it's the heart of identity and access management (IAM).*

### The hierarchy: forest, domain, OU, objects

AD is a hierarchical directory. The forest is the outermost container and the security boundary. Inside it, each tree starts with a root domain, and child domains sit below it. Organizational units (OUs) are folders inside a domain, used to group objects and to apply Group Policy or delegate admin rights. Objects are the leaves: users, computers and groups. Every object has a distinguished name that spells out its path from the leaf up to the root, like `CN=lab.admin,OU=Lab-Users,DC=ad,DC=lab,DC=home,DC=arpa`.

*It's the same idea as folders on a computer. The forest is the whole drive, the domain is a top-level folder, OUs are subfolders, and users and computers are the files inside them.*

### My forest right now, and where it's going

Right now my forest has one domain, `ad.lab.home.arpa`, which is also the forest root. It holds the built-in Domain Controllers OU with DC01 inside. In Part 2 I'll add my own OUs for users, computers and groups, move lab.admin and the Win11 client into them, and point Group Policy at those OUs instead of at the whole domain.

*The building is open with just the front desk staffed. Next I set up departments and put people and computers in the right ones.*

### Quick recap (check yourself)

- What's the difference between a forest and a domain? The forest is the outer security boundary; a domain is a set of accounts and policies, and related domains form a tree.
- What is an OU for? Grouping objects so you can apply Group Policy or delegate admin rights to just that group.
- Why does AD need DNS? Computers find domain controllers through DNS SRV records, so no DNS means no domain logins.
- Why does a domain controller need a static IP? Every domain-joined computer needs a predictable address for its DNS server.

## Step 1 - Server Core install

I chose the Windows Server 2022 180-day evaluation ISO and created VM 101 on Proxmox node pve (2 CPUs, 4 GB RAM, 50 GB disk). I installed Windows Server 2022 without Desktop Experience (Server Core), so everything is done in PowerShell. Logged in as Administrator.

## Step 2 - Check networking

```powershell
Get-NetIPConfiguration
```

Adapter Ethernet (Intel PRO/1000, e1000, works without extra drivers), DHCP address 192.168.x.200, gateway 192.168.x.1, DNS 192.168.x.1 (Homelab VLAN).

![Get-NetIPConfiguration showing the DHCP address, gateway and DNS](/assets/img/posts/active-directory-domain-controller-server-2022/01-get-netipconfiguration.png)

_Get-NetIPConfiguration: adapter Ethernet (Intel PRO/1000), DHCP address 192.168.x.200, gateway and DNS 192.168.x.1_

## Step 3 - Static IP

### Why static IP

A DHCP address (like the original 192.168.x.200) is leased from the router and can change when the lease expires or the server is offline too long. That would break a domain controller, because every domain-joined computer needs a predictable address for its DNS server. A static IP is configured on the server's network card itself, so it never moves.

*DHCP is like a hotel room: you get a room number, but next visit it might be different. A static IP is like buying a house: the address is yours and never changes. The domain controller is the building everyone in the network has to find, so it needs a permanent address.*

### 3a - Check the address is free

```powershell
Test-Connection 192.168.x.10 -Count 2
```

![Test-Connection showing no reply from 192.168.x.10](/assets/img/posts/active-directory-domain-controller-server-2022/02-step3a-test-connection.png)

_No reply. The red "database lookup" error is how Windows PowerShell 5.1 says nobody answered, so .10 was probably free, since nothing answered the ping._

### 3b - Clear the old DHCP gateway

```powershell
Remove-NetRoute -InterfaceAlias Ethernet -DestinationPrefix 0.0.0.0/0 -Confirm:$false
```

This removes the default route DHCP handed out. Without this, 3c errors with "DefaultGateway already exists".

![PowerShell error from the DestinationPrefix typo](/assets/img/posts/active-directory-domain-controller-server-2022/03-step3b-typo-error.png)

_Error kept for learning: first try failed on a typo (-DestinationPefix, missing the r). The fixed command ran clean with no output._

### 3c - Set the static IP

```powershell
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.x.10 -PrefixLength 24 -DefaultGateway 192.168.x.1
```

![New-NetIPAddress setting 192.168.x.10](/assets/img/posts/active-directory-domain-controller-server-2022/04-step3c-static-ip.png)

_192.168.x.10, PrefixOrigin Manual. Two blocks: ActiveStore (live now) and PersistentStore (survives reboots). "Tentative" means Windows is checking nobody else has the address._

### 3d - Verify

```powershell
Get-NetIPAddress -InterfaceAlias Ethernet -AddressFamily IPv4 | Select IPAddress, PrefixOrigin
```

![Get-NetIPAddress showing 192.168.x.10 as Manual](/assets/img/posts/active-directory-domain-controller-server-2022/05-step3d-verify.png)

_Only 192.168.x.10 Manual is listed. The old DHCP .200 is gone._

DNS stays on the router (192.168.x.1) until after promotion, then switches to 192.168.x.10.

## Step 4 - Rename to DC01

```powershell
Rename-Computer -NewName DC01 -Restart
```

After the reboot:

```powershell
hostname
```

![hostname output showing DC01](/assets/img/posts/active-directory-domain-controller-server-2022/06-step4-hostname-dc01.png)

_hostname prints DC01 after the reboot._

## Step 5 - Enable Remote Desktop

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

Windows stores its settings in the registry. HKLM:\\System\\CurrentControlSet\\Control\\Terminal Server is the Remote Desktop key (Terminal Server is its old name). fDenyTSConnections means "deny Terminal Server connections": 1 blocks remote logins, 0 allows them. Set-ItemProperty sets it to 0. The second command enables the built-in firewall rules for Remote Desktop, which open TCP port 3389.

*Windows has a setting that says "don't let anyone log in from another computer", and it's on by default. The first command turns it off. The firewall is like a locked door, and the second command unlocks it for Remote Desktop so the connection can get in.*

![Registry path error from a space after HKLM:](/assets/img/posts/active-directory-domain-controller-server-2022/07-step5-rdp-registry.png)

_Error kept for learning: the first try failed with PathNotFound because of a space after the colon ('HKLM: \\System...'). HKLM: works like a drive letter, so the space made PowerShell look for a folder named " System". The second try succeeded (no output = success). The window title says cmd.exe, but the PS prompt means it's PowerShell; Server Core hosts it in that window._

![Remote Desktop firewall rule enabled](/assets/img/posts/active-directory-domain-controller-server-2022/08-step5b-firewall-rule.png)

_Enable-NetFirewallRule -DisplayGroup "Remote Desktop" ran clean. RDP is allowed in both the registry and the firewall._

## Step 6 - Connect over Remote Desktop

From the Windows PC: Win+R, mstsc, connect to 192.168.x.10 as DC01\\Administrator. Payoff: copy-paste works, unlike the Proxmox console.

![RDP certificate warning naming DC01](/assets/img/posts/active-directory-domain-controller-server-2022/edc36ab4-fb64-4c63-86a1-e89429530050.png)

_Certificate warning naming DC01: the server's self-signed certificate isn't from a trusted authority. This is normal in a lab, so I clicked Yes. It also proves the PC reaches the server across VLANs (Main to Homelab)._

![RDP login rejected on the first try](/assets/img/posts/active-directory-domain-controller-server-2022/99077f49-f6cf-4e7f-acea-a802cae47268.png)

_"Your credentials did not work" on the first try. The connection was fine and only the password was rejected. The retry worked._

## Step 7 - Install the AD DS role

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

This installs the Active Directory Domain Services role, the software that lets a server become a domain controller. -IncludeManagementTools adds the AD PowerShell module (and Group Policy Management). It does not create a domain; promotion is the next step.

*Installing the software that will run the network's front desk (checking IDs, deciding who gets in). Installed, but nobody is working the desk yet.*

![AD DS role installation at 70 percent](/assets/img/posts/active-directory-domain-controller-server-2022/11-step7-adds-install-70.png)

_Installing at 70%. The red text above it is the old HKLM typo, just scrollback._

![AD DS role installation succeeded](/assets/img/posts/active-directory-domain-controller-server-2022/12-step7-adds-install-success.png)

_Success True, Restart Needed No. Features include Active Directory Domain Services and Group Policy Management._

## Step 8 - Promote to domain controller

I chose the domain `ad.lab.home.arpa`, with NetBIOS name LAB. I set the NetBIOS name explicitly so logins read LAB\\user instead of AD\\user.

```powershell
Install-ADDSForest -DomainName "ad.lab.home.arpa" -DomainNetbiosName "LAB" -InstallDns
```

This command creates a new forest with one domain and makes DC01 its first domain controller. -InstallDns adds a DNS server on DC01, since AD clients find domain controllers through DNS (SRV records).

*The office opens. DC01 becomes the front desk for the domain, and computers and users check in with it from now on.*

Expect: a Safe Mode (DSRM) password prompt twice (store it in the password manager, not here), confirm with A, yellow DNS delegation warnings (normal), then an automatic reboot. Reconnect as LAB\\Administrator. After that, point DNS at itself.

### Error kept for learning: DSRM password too weak

![First promotion failed on DSRM password complexity](/assets/img/posts/active-directory-domain-controller-server-2022/14-step8-error-dsrm-password-complexity.png)

_First attempt: the prerequisite check failed (TestFailedException) because the Directory Services Restore Mode password did not meet complexity requirements. Nothing was changed and the server did not reboot._

Install-ADDSForest runs prerequisite tests before touching anything. The DSRM password must meet the password complexity policy (8+ characters, using at least three of: uppercase letters, lowercase letters, numbers and symbols). The two yellow warnings are normal: one is the Windows NT 4.0 crypto-compatibility default, the other says no DNS delegation could be made because there is no parent zone for `lab.home.arpa`, which is expected in a homelab.

*Windows refused to make a flimsy spare key and stopped before any construction started. Nothing to undo, just pick a stronger key.*

**Fix:** reran the same command with a strong DSRM password (saved in the password manager). Promotion succeeded and the server rebooted into its new role as the domain controller for `ad.lab.home.arpa` (NetBIOS LAB).

![Install-ADDSForest DSRM password and confirmation prompt](/assets/img/posts/active-directory-domain-controller-server-2022/13-step8-install-addsforest-confirm.png)

_DSRM password entered twice (hidden as \*), then the confirm prompt before promotion. Answered A._

The DSRM password protects a local break-glass account used to boot the DC into Directory Services Restore Mode when AD itself won't start. The confirm prompt is the last check before it builds the forest, the AD database, SYSVOL and the DNS zone, then restarts.

*You set the emergency spare key for the building, and Windows asks "you sure?" before turning this server into the office that hands out every ID badge on the network.*

> **Login change after promotion:** Before promotion the login was DC01\\Administrator. After Install-ADDSForest the short name became LAB, so the login is now LAB\\Administrator with the same regular Administrator password (not the Safe Mode recovery password). Why: a domain controller has no local accounts, so the old local Administrator became the domain Administrator and kept its password.
{: .prompt-warning }

**After reboot:** log in as LAB\\Administrator with the regular Administrator password, not the Safe Mode password. The local Administrator became the domain Administrator and kept its password. The first boot after promotion takes a few minutes while AD and DNS start, and logons may fail until then.

![First boot after promotion applying computer settings](/assets/img/posts/active-directory-domain-controller-server-2022/15-step8-first-boot-applying-settings.png)

_Post-promotion first boot - Applying computer settings, still in progress._

LogonUI.exe is the Windows logon screen process; on Server Core it shows as a small console window. Behind it, Windows is finishing the new AD database (NTDS), the SYSVOL share, the DNS zone and the first Group Policy settings. The first boot after promotion takes a few minutes. Don't reset the VM.

*The office just got its license and is setting up its filing cabinets and phone directory before it opens the front door.*

![RDP certificate showing DC01.ad.lab.home.arpa](/assets/img/posts/active-directory-domain-controller-server-2022/19-step8-rdp-cert-fqdn.png)

_Back online. RDP as LAB\\Administrator; the certificate name is now **`DC01.ad.lab.home.arpa`**, the first proof the promotion worked. Clicked Yes._

RDP uses a self-signed certificate the server makes for itself. The PC doesn't trust it because no certificate authority signed it, which is normal in a homelab. After promotion Windows reissued it with the server's new FQDN. A lab certificate authority (AD Certificate Services) could issue trusted certificates later and remove the warning.

*The server shows an ID it printed itself. The PC doesn't recognize the issuer, but you know it's your server. The name on the ID now includes the domain, so it officially belongs to it.*

### Why `home.arpa` instead of .arpa

Plain .arpa is reserved by IANA for internet infrastructure like reverse DNS zones (`in-addr.arpa`). Using it for a private domain would be improper. `home.arpa` is the reserved suffix specifically for home networks, defined in RFC 8375. So a homelab domain like `ad.lab.home.arpa` is standards-compliant and won't collide with public infrastructure. It also avoids .local, which Macs use for Bonjour/mDNS.

*.arpa is like the internet's own back office, and you don't set up shop there. **`home.arpa`** is the official neighborhood set aside for home networks, so your domain lives where it's supposed to and never bumps into a real website.*

## Step 9 - Verify the domain

```powershell
Get-ADDomain | Select DNSRoot, NetBIOSName
```

![Get-ADDomain showing DNSRoot and NetBIOSName LAB](/assets/img/posts/active-directory-domain-controller-server-2022/20-step9a-get-addomain.png)

_Get-ADDomain verified: DNSRoot **`ad.lab.home.arpa`**, NetBIOSName LAB._

Get-ADDomain asks the directory for its own domain object through AD Web Services, and Select trims the output to two properties. DNSRoot is the full DNS name of the domain; NetBIOSName is the short name used in LAB\\user logins. This response shows that the AD database is up and answering queries.

*You asked the new office "what's your name?" and it answered with its full name and its nickname.*

## Step 10 - Point DNS at itself

```powershell
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 192.168.x.10,127.0.0.1
```

```powershell
Get-DnsServerForwarder
```

![DNS client pointed at itself and default forwarders](/assets/img/posts/active-directory-domain-controller-server-2022/p2-01-dns-self-and-default-forwarders.png)

_DNS client pointed at itself (no output = success). Get-DnsServerForwarder shows three default fec0:0:0\:ffff\::1/2/3 forwarders and UseRootHint True._

The client DNS setting tells DC01 to ask its own DNS service first (192.168.x.10, then 127.0.0.1 loopback). The router is deliberately not a client DNS server: it doesn't know the AD zone, so any query that landed there for `ad.lab.home.arpa` or its SRV records would fail and break logins at random. A forwarder is where the DNS server sends queries it can't answer itself. The fec0::ffff addresses are deprecated IPv6 site-local placeholder DNS servers Windows fills in by default; nothing answers them, so each costs a 3-second timeout before root hints take over.

*The server now asks itself first. Its "call this person when I don't know" list had three fake numbers, so we replace them with one real one: the router.*

Fix: replace the list (Set- replaces, Add- would append after the dead entries):

```powershell
Set-DnsServerForwarder -IPAddress 192.168.x.1
```

Verify: IPAddress should show only \{192.168.x.1\}.

![DNS forwarder replaced with the router](/assets/img/posts/active-directory-domain-controller-server-2022/p2-02-forwarder-fixed.png)

_Forwarder replaced: IPAddress and ReorderedIPAddress now show only 192.168.x.1. Step 10 done._

## Step 11 - Test DNS

### 11a - Resolve the domain

```powershell
Resolve-DnsName ad.lab.home.arpa
```

![A record lookup for ad.lab.home.arpa](/assets/img/posts/active-directory-domain-controller-server-2022/p2-03-resolve-domain-a-record.png)

_A record: **`ad.lab.home.arpa`** resolves to 192.168.x.10 (DC01), TTL 600, Section Answer. Passed._

An A record maps a name to an IPv4 address. It lives in the AD-integrated zone DC01 hosts, and Section Answer means DC01 answered from its own zone instead of forwarding. Every domain controller registers itself under the domain name, so the domain resolves to the DC. TTL 600 lets other machines cache it for 10 minutes.

*Asked the phone book "where's the domain?" and it pointed straight back at DC01.*

### 11b - Find the domain controller (SRV record)

```powershell
Resolve-DnsName _ldap._tcp.dc._msdcs.ad.lab.home.arpa -Type SRV
```

![SRV record lookup for the domain controller](/assets/img/posts/active-directory-domain-controller-server-2022/p2-04-resolve-srv-record.png)

_SRV record: **`_ldap._tcp.dc._msdcs.ad.lab.home.arpa`** points to **`dc01.ad.lab.home.arpa`**, port 389, Priority 0, Weight 100. Passed._

An SRV record advertises where a service lives. Read right to left: in this domain's Microsoft DC subzone (`_msdcs`), find a domain controller (dc) offering LDAP over TCP. The answer is DC01 on port 389 (LDAP). Priority and Weight pick between DCs when there are several. Netlogon registered this record automatically during promotion, and it's how clients find a DC to join or sign in.

*When the Win11 VM joins, it won't know DC01's name. It asks DNS "who's the domain controller here?" and this record answers "DC01, use door 389."*

### 11c - Internet names through the forwarder

```powershell
Resolve-DnsName google.com
```

![google.com lookup through the forwarder](/assets/img/posts/active-directory-domain-controller-server-2022/p2-05-resolve-google.png)

_`google.com` returned an AAAA (IPv6) and an A (IPv4) record, Section Answer. Passed, so internet names resolve through the forwarder._

DC01 isn't authoritative for `google.com`, so it sent the query to its forwarder (the router), got the answer and cached it. TTL (300 and 157 seconds) is how long that cached answer stays valid.

*DC01 answers questions about the domain itself, and for everything else it calls the router and passes the answer back.*

All three DNS tests passed.

### DNS record types explained

| Record | Maps | Example from these tests |
| --- | --- | --- |
| A | name to IPv4 address | `ad.lab.home.arpa` to 192.168.x.10 |
| AAAA | name to IPv6 address | `google.com` to an IPv6 address |
| SRV | service to server and port | `_ldap._tcp.dc._msdcs...` to DC01 on port 389 |

An A record is a name on the left and an IPv4 address on the right. AAAA is the same for IPv6 (four A's because IPv6 addresses are four times longer). An SRV record says which server offers a specific service and on which port. The underscore labels name the service and protocol: `_ldap._tcp.dc._msdcs` reads as LDAP, over TCP, from a domain controller, in this domain's Microsoft zone. Priority picks the preferred server (lower wins) and Weight splits load among servers with equal priority. AD depends on SRV records: it's how a PC finds a domain controller without anyone typing its name.

*The A record is a building's street address. The SRV record is the sign in the lobby: "IT help desk, floor DC01, door 389."*

> **Part 1 complete: domain controller promoted, verified and serving DNS.** DC01 is the first domain controller for `ad.lab.home.arpa` (LAB), resolving its own zone and forwarding internet names to the router. Next: Part 2 (coming soon).
{: .prompt-info }

## Pro Tips

- **Tab autocomplete:** type the first few letters of a command or parameter, like New-Net, then press Tab. It fills in the full match. Press Tab again to cycle through other matches, or Shift+Tab to go backwards. It also works on paths: type HKLM:\\Sys and press Tab to fill in registry paths without typos.
- **RDP login:** when Remote Desktop defaults to your PC's account, click More choices, then Use a different account, and type DC01\\Administrator with the server's password. The DC01\\ prefix tells RDP to check the server's local accounts instead of your PC's. After promotion it becomes LAB\\Administrator.

## Troubleshooting

- The Proxmox console (noVNC) has no copy-paste into Windows. Remote Desktop fixes that.
- On Windows PowerShell 5.1, a failed Test-Connection shows a red "database lookup" error. It just means no reply.
- Silence is success: many PowerShell commands print nothing when they work. A fresh prompt with no red means it worked.
- **Parameter typo (Step 3b):** `-DestinationPefix` failed because it was missing the r. The corrected `-DestinationPrefix` ran clean.
- **Registry path (Step 5):** a space after `HKLM:` made PowerShell look for a path that doesn't exist. Removing the space fixed it.
- **RDP login (Step 6):** "Your credentials did not work" was a rejected password, not a connection problem. The retry worked.
- **DSRM password (Step 8):** the first promotion failed the prerequisite check because the Safe Mode password was too weak. Nothing changed, and the retry with a stronger password worked.

## What's Next - Part 2

1. Create a personal admin account so the built-in Administrator isn't used day to day.
2. Create organizational units for Users, Computers and Servers.
3. Build role-based security groups.
4. Provision users from a CSV, each with a unique temporary password and a forced change at first sign-in.
5. Join the Windows 11 VM (VM 103) to `ad.lab.home.arpa`.
6. Verify the join and sign in as a domain user.

Continued in Part 2 (coming soon): creating a personal admin account, OUs, users and groups, and joining the Windows 11 client.

## Sources

- [Microsoft Learn – Using the Organizational Domain Forest Model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/using-the-organizational-domain-forest-model)
- [Microsoft Learn – Install-ADDSForest](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/install-addsforest)
- [RFC 8375 – Special-Use Domain 'home.arpa'](https://www.rfc-editor.org/rfc/rfc8375.html)
