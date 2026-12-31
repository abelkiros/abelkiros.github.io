---
title: "My First Active Directory Lab, Part 2: Creating Users with PowerShell and Joining a Client"
date: 2024-01-02 12:05:00 -0500
categories: [Homelab, Windows]
tags: [active-directory, windows-server, powershell, dhcp, dns, kerberos, homelab]
description: "Part 2 of 2: creating 1,000 Active Directory users with PowerShell, connecting a Windows 10 client, fixing a missing default gateway, and what happens when a computer joins a domain."
---

In [Part 1](/posts/active-directory-homelab/), I built a Windows Server 2019 domain controller in VirtualBox with DNS, DHCP and NAT. A domain isn't very useful without users or computers, so next I created 1,000 user accounts with PowerShell and joined a Windows 10 Pro client. The client also ran into a networking problem, which taught me what each DHCP setting is for.

*This is a rewrite of my original January 2024 lab. Addresses, paths and accounts in the examples below are sanitized.*

> **Part 2 of 2: Active Directory homelab**
>
> - **Part 1:** [Domain Controller, NAT and DHCP](/posts/active-directory-homelab/)
> - **Part 2:** Creating Users with PowerShell and Joining a Client (you are here)
{: .prompt-info }

> **Summary**
>
> - **Provisioning:** a PowerShell script read a text file of names and created 1,000 users in the `_USERS` OU.
> - **Client:** the Windows 10 client sat only on the internal network and got its address from DHCP.
> - **Fix:** the client initially had no default gateway. Setting the DHCP Router option and renewing the lease fixed its internet access.
> - **Security mistake:** every scripted user got the same hardcoded password. I've included a safer approach below.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **PowerShell automation:** ran a script to create users in bulk from a list.
> - **DHCP and DNS verification:** checked the client's address, gateway and DNS settings, then tested connectivity.
> - **Domain administration:** joined a Windows client to the domain and confirmed its computer account.
{: .prompt-tip }

## Key concepts

### User provisioning with PowerShell

**Provisioning** means creating an account with the settings it needs. The Active Directory PowerShell module does with commands what I'd otherwise do by clicking through **Active Directory Users and Computers**.

For example, `New-ADUser` creates one user. Put it inside a `foreach` loop, and the same steps run for every line in a file.

### Distinguished names

Every AD object has a **distinguished name**, its full path in the directory:

```text
CN=jsmith,OU=_USERS,DC=ad,DC=example,DC=test
```

Read from right to left: the domain is `ad.example.test`, the OU is `_USERS`, and the user is `jsmith`. The `-Path` parameter tells `New-ADUser` which OU to put the user in.

### Secure strings

`New-ADUser` expects the account password as a **SecureString**. There are two different ways to create one:

- `ConvertTo-SecureString` can convert a password written directly into the script. Anyone who opens the file can still read that password.
- `Read-Host -AsSecureString` asks for the password when the script runs and doesn't display what you type. The file doesn't contain the password.

### Kerberos

**Kerberos** is the default authentication protocol in Active Directory. After a successful sign-in, the domain controller gives the user tickets that prove their identity, similar to getting a wristband at an event and showing it at each area instead of showing your ID every time.

Both users and computers have AD accounts. When `jsmith` signs in on a domain-joined PC, the PC contacts the domain controller to authenticate that account.

## Lab topology

![Active Directory lab topology: the domain controller has one adapter for internet access and one for the internal network where the Windows 10 client sits](/assets/img/posts/active-directory-powershell-users/01-ad-lab-topology.png)
*The client reaches the domain controller, and through it the internet, using only the internal network.*

## Setup steps

### Create the users

I used the user-creation scripts from [Josh Madakor's AD_PS repository](https://github.com/joshmadakor1/AD_PS). The one I ran was `1_CREATE_USERS.ps1`, which reads names from a text file.

1. **Prepare the list of names.**

    - Saved one full name per line in `names.txt`, such as `John Smith`.
    - The script read the file with `Get-Content .\names.txt`. PowerShell treats the lines as a collection, so the loop can process one person at a time.

2. **Build usernames with one consistent pattern.**

    - The script split each line at the spaces and combined the first initial with the last name in lowercase. `John Smith` became `jsmith`.
    - A consistent pattern makes usernames predictable, but it can create duplicates. `John Smith` and `Jane Smith` would both become `jsmith`.

3. **Create the user OU and run the script.**

    - The script created the `_USERS` OU, keeping regular users separate from `_ADMINS`.
    - For each name, it ran `New-ADUser`, placed the account in `_USERS`, and enabled it.

This is a condensed, sanitized version of the terminal session:

```powershell
PS C:\Windows\system32> Set-ExecutionPolicy Unrestricted
PS C:\Windows\system32> cd C:\Lab\AD_PS-master
PS C:\Lab\AD_PS-master> .\1_CREATE_USERS.ps1
Creating user: jsmith
Creating user: adoe
Creating user: mlee
...
```

![Active Directory Users and Computers showing the _USERS organizational unit containing the new user accounts](/assets/img/posts/active-directory-powershell-users/07-users-ou.png)
*The new accounts appeared in the _USERS OU. The account names are hidden.*

#### What the original script did

The excerpt below summarizes the original script, with a placeholder in place of the password:

```powershell
# Sanitized excerpt: the placeholder replaces the original password
$PASSWORD_FOR_USERS = "<PASSWORD_PLACEHOLDER>"
$password = ConvertTo-SecureString $PASSWORD_FOR_USERS -AsPlainText -Force

New-ADOrganizationalUnit -Name "_USERS" -ProtectedFromAccidentalDeletion $false

# The script then looped through the names and created each user with:
# New-ADUser -AccountPassword $password ... -PasswordNeverExpires $true -Enabled $true
```

> **Why the original password handling was bad**
>
> The script stored one password in plain text and gave it to every user. A script can be copied, backed up, screenshotted or committed to Git, and the password goes with it. Anyone who learned that one password could try it on all 1,000 accounts. The script also set `-PasswordNeverExpires $true`, so those passwords stayed valid indefinitely. Converting the text into a SecureString later in the script didn't protect the line where the password was written.
{: .prompt-warning }

#### A safer way to create the accounts

This revised example is for this write-up. It keeps the same naming pattern, asks for a separate temporary password for each account, and makes the user change it at first sign-in.

```powershell
# Revised example for a small number of users
$names = Get-Content .\names.txt
$domain = (Get-ADDomain).DistinguishedName
$ou = "OU=_USERS,$domain"

New-ADOrganizationalUnit -Name "_USERS" -Path $domain -ProtectedFromAccidentalDeletion $true

foreach ($n in $names) {
    if ([string]::IsNullOrWhiteSpace($n)) { continue }

    $parts = $n.Trim().Split(" ")
    $first = $parts[0].ToLower()
    $last = $parts[1].ToLower()
    $username = $first.Substring(0, 1) + $last

    if (Get-ADUser -Filter "SamAccountName -eq '$username'") {
        Write-Warning "Skipping existing account: $username"
        continue
    }

    $temporaryPassword = Read-Host "Temporary password for $username" -AsSecureString

    New-ADUser -Name $username -SamAccountName $username `
        -UserPrincipalName ($username + "@ad.example.test") `
        -GivenName $first -Surname $last -DisplayName $n `
        -AccountPassword $temporaryPassword -Path $ou `
        -Enabled $true -PasswordNeverExpires $false `
        -ChangePasswordAtLogon $true
}
```

Prompting once for each of 1,000 users would be tedious. For a large import, each user should still get a different temporary password, delivered through a secure channel. Prompting once and reusing that password would keep it out of the script, but every account would still share it.

In the original lab, I ran `Set-ExecutionPolicy Unrestricted`. Now I'd change the execution policy only for the current PowerShell window:

```powershell
# Safer alternative: applies only to this PowerShell session
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

A session-only change ends when the window closes. Execution policies aren't a full security boundary, so I'd still read any downloaded script before running it.

### Connect the client

4. **Create the Windows 10 Pro client.**

    - Installed Windows 10 Pro. Pro can join an Active Directory domain, while Windows 10 Home can't.
    - Attached Adapter 1 to **Internal Network**, named `intnet`. Both VMs needed the same network name to communicate.

![VirtualBox client network settings showing Adapter 1 attached to the internal network intnet](/assets/img/posts/active-directory-powershell-users/08-client-network.png)
*The client uses the same internal network as the domain controller's second adapter.*

5. **Set the default gateway through DHCP.**

    - The client received an IP address and DNS settings, but its default gateway was blank.
    - In DHCP, enabled the **003 Router** server option and entered the domain controller's internal IP address. This tells clients where to send traffic for other networks.
    - Renewed the lease with `ipconfig /renew`, so the client received the new setting.

```text
# Condensed summary with example addresses

C:\> ipconfig
   IPv4 Address. . . . . . . . . . . : 10.10.10.x
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . :

# After setting DHCP option 003 Router to the domain controller

C:\> ipconfig /renew
   IPv4 Address. . . . . . . . . . . : 10.10.10.x
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 10.10.10.x
```

6. **Test connectivity and DNS.**

    - Pinged `www.google.com` to check that the client could resolve a public name and reach the internet.
    - Pinged the domain name to check that internal DNS resolved to the domain controller.
    - Both tests received 4 out of 4 replies.

```text
# Condensed, sanitized results

C:\> ping www.google.com
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

C:\> ping ad.example.test
Pinging ad.example.test [10.10.10.x]
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

7. **Check the DHCP lease on the server.**

    - Opened **Address Leases** in the DHCP console. The client was listed there, confirming that the domain controller had given it an address.

![DHCP console showing an address lease for the Windows client, with identifying details hidden](/assets/img/posts/active-directory-powershell-users/09-dhcp-lease.png)
*The DHCP server recorded a lease for the client.*

8. **Join the client to the domain.**

    - After the Windows 10 client joined the domain, it appeared on the server as a computer object in the default **Computers** container.
    - Getting an IP address connects a machine to the network. Joining the domain creates a computer account, which lets that machine recognize domain users.

![Active Directory Users and Computers showing the client computer object in the Computers container](/assets/img/posts/active-directory-powershell-users/10-domain-computer.png)
*The client appears in Active Directory after joining the domain.*

My original notes don't record the exact join method. One way to do the same thing in PowerShell, run as an administrator on the client, is:

```powershell
# Example only: join a client to the domain
$adminCredential = Get-Credential
Add-Computer -DomainName "ad.example.test" -Credential $adminCredential -Restart
```

`Get-Credential` prompts for the domain account, so the credentials don't have to be saved in a script.

## How it works under the hood

This is a simplified view of what happens when a Windows computer connects to the network and joins a domain.

![Domain join flow from DHCP to DNS, LDAP and creation of a computer account, followed by later Kerberos user sign-in and service access](/assets/img/posts/active-directory-powershell-users/14-domain-join.png)
*The client needs network settings and the location of a domain controller before it can join.*

### 1. DHCP gives the client its network settings

DHCP uses four messages, known as **DORA**:

1. **Discover:** the client doesn't have an address yet, so it broadcasts a request for a DHCP server.
2. **Offer:** the domain controller offers an available address from its scope.
3. **Request:** the client asks to use the offered address.
4. **Acknowledge:** the server confirms the lease and includes options such as the subnet mask, default gateway and DNS server.

![DHCP DORA sequence between the client and domain controller: broadcast Discover, Offer, Request, and Acknowledge](/assets/img/posts/active-directory-powershell-users/12-dhcp-dora.png)
*DORA gives the new client an address and the network settings it needs.*

### 2. DNS locates the domain controller

The client asks its DNS server for the domain's SRV records:

```powershell
# Example check: find a domain controller through DNS
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.ad.example.test
```

DNS returns the domain controller's name and port, and another lookup gives its IP address. The client then contacts that server over LDAP to confirm it's a suitable domain controller.

![DNS sequence: the domain controller publishes SRV records, the client queries DNS for the SRV record, receives the domain controller name and port, looks up its IP address, and contacts it over LDAP](/assets/img/posts/active-directory-powershell-users/11-dns-srv-lookup.png)
*The client uses DNS to find the domain controller before contacting it over LDAP.*

### 3. The domain creates a computer account

The domain controller creates a **computer account** during the join. The computer and the domain share a secret for that account, which the computer uses later to authenticate itself.

### 4. Kerberos handles sign-in

1. The user enters a username and password. The client sends an authentication request to the **Key Distribution Center (KDC)** on the domain controller.
2. The initial request includes proof derived from the password, rather than sending the password itself in readable form.
3. The KDC checks it and returns a **ticket-granting ticket (TGT)**.
4. When the user needs a service, such as a file share, the client presents the TGT and requests a **service ticket**.
5. The client shows that service ticket to the server, which checks it and decides whether to allow access.

![Kerberos sequence: AS-REQ and AS-REP provide a ticket-granting ticket, TGS-REQ and TGS-REP provide a service ticket, and the client presents that ticket to the service](/assets/img/posts/active-directory-powershell-users/15-kerberos-login.png)
*The client first gets a ticket-granting ticket, then uses it to request a ticket for a specific service.*

DNS and time both matter here. If the client can't find the domain controller, or if their clocks differ by too much (the default Kerberos tolerance is 5 minutes), authentication fails.

## Deprovisioning an account

Creating accounts is only half of managing them. When someone leaves, their access needs to end. My saved notes for this lab don't include deprovisioning steps, so these commands are an example for a future build:

```powershell
# Example only: disable a user and remove one group membership
$username = "jsmith"

Disable-ADAccount -Identity $username
Remove-ADGroupMember -Identity "HelpDesk" -Members $username -Confirm:$false

Get-ADUser -Identity $username -Properties Enabled, MemberOf |
    Select-Object Name, Enabled, MemberOf
```

I'd disable the account first and remove its group memberships before deleting anything. Keeping the disabled account for a while preserves a record if someone needs to review its activity.

## Troubleshooting and lessons learned

The missing default gateway was the most useful troubleshooting moment. The client had a local address and DNS settings, but it didn't know where to send traffic for outside networks. Checking every field in `ipconfig /all` tells you more than just checking whether a machine has an IP address.

![Comparison of client traffic without and with a default gateway: local traffic to the domain controller works in both cases, while internet traffic only works after DHCP provides the domain controller as the gateway](/assets/img/posts/active-directory-powershell-users/16-missing-default-gateway.png)
*Without a default gateway, the client could still reach the local network but not the internet.*

Other things I'd note:

- **An IP address doesn't mean the computer joined the domain.** `ipconfig` only shows network settings. The computer object in Active Directory confirmed the join.
- **There were two different scripts in the folder.** My original notes included a different script that generates random names. That copy was set for 10,000 iterations, wrote users to an `_EMPLOYEES` OU, and passed `$firstName` to `-GivenName` after saving the value as `$fisrtName`. Testing on two or three users first would catch mistakes like these.
- **The users OU wasn't protected.** The script created `_USERS` with accidental deletion protection turned off, while I left it on for `_ADMINS`. I'd protect both.
- **If a domain join fails**, I'd check that the client uses the domain controller for DNS, then check connectivity and time synchronization. The client's `C:\Windows\Debug\NetSetup.log` records domain join errors.

## What I'd do differently now

For Phase 2 of my homelab, I'm rebuilding Windows Server and Active Directory on Proxmox. Compared with this first lab, I'd:

- Join the client and organize users and computers into OUs for departments, servers, admins and workstations.
- Give daily users standard accounts and use separate admin accounts for administration. Grant permissions through role-based groups, following least privilege.
- Apply Group Policy for password and lockout rules, screen locking and local admin rights.
- Enable audit, PowerShell and command-line logging. In Phase 3, I plan to collect domain controller and client logs with Wazuh.
- Write a Python tool to provision users from a CSV file with unique temporary passwords, and a separate read-only tool to report stale accounts, non-expiring passwords and admin group membership.
- Automate offboarding too: disable the account, remove its access, and record what changed.

## Sources

- [Microsoft Learn: New-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser)
- [Microsoft Learn: Read-Host](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/read-host)
- [Microsoft Learn: about_Execution_Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)
- [Microsoft Learn: DHCP in Windows Server](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top)
- [Microsoft Learn: How domain controllers are located](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [Microsoft Learn: Add-Computer](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/add-computer)
- [Microsoft Learn: Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [Microsoft Learn: Domain join troubleshooting guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance)
- [Microsoft Learn: Disable-ADAccount](https://learn.microsoft.com/en-us/powershell/module/activedirectory/disable-adaccount)
- [Microsoft Learn: Remove-ADGroupMember](https://learn.microsoft.com/en-us/powershell/module/activedirectory/remove-adgroupmember)
- [Microsoft Learn: Why secure privileged access?](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-accounts)
- [Josh Madakor: AD_PS on GitHub](https://github.com/joshmadakor1/AD_PS), the scripts used in this lab

**Previous:** [Part 1: Domain Controller, NAT and DHCP](/posts/active-directory-homelab/)
