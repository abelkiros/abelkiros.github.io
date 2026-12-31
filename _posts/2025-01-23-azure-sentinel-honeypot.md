---
title: "Azure Sentinel SIEM Honeypot: Mapping Live Cyber Attacks"
date: 2025-01-23 12:00:00 -0500
categories: [Cybersecurity, SIEM]
tags: [azure, sentinel, siem, honeypot, kql, mitre-attack]
description: I put a Windows VM on the internet as a honeypot, sent its failed RDP logins to Microsoft Sentinel with their location attached, and mapped live brute-force attacks from around the world.
---

I put a Windows VM on the internet, turned the firewall off, and waited to see who showed up. By the time I finished the lab, the map already showed about 10,000 failed logins. Almost all of them came from one IP.

I work nights in hospital IT support and I'm working my way into security. This lab let me see real attacks come in instead of just reading about them.

It runs in Azure. The VM is the honeypot, and Microsoft Sentinel is the SIEM I used to watch it. Below is how I set it up, step by step, and what I saw after five minutes, twelve hours, and a week.

![Azure Sentinel logo](/assets/img/posts/sentinel-honeypot/01-azure-sentinel-logo.png)
*Microsoft Sentinel, the cloud-native SIEM I used to watch the honeypot.*

> **2026 note:** I did this lab in January 2025. Microsoft retired the legacy Log Analytics agent (MMA) on **August 31, 2024**, and MMA-based custom logs went with it. The agent kept working for a while after that, but Microsoft says that after **March 2, 2026**, data upload from it can stop at any time. Today you'd collect a text log like `failed_rdp.log` with the **Azure Monitor Agent** and a **Data Collection Rule** (custom text logs), or send it through the **Logs Ingestion API**. The PowerShell script, the KQL, and the map all still apply; only the way the log gets into the workspace has changed. See [Sources](#sources).
{: .prompt-warning }

> **Summary**
>
> - **What I built:** an Azure Windows VM used as a honeypot, sending its logs to Microsoft Sentinel.
> - **What I collected:** failed RDP logins with location data added by a PowerShell script.
> - **What I found:** thousands of brute-force attempts, almost all from one IP address in the first five minutes.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **Cloud deployment:** created an Azure VM, network security group, Log Analytics workspace, and Microsoft Sentinel in one resource group.
> - **SIEM log collection:** collected Windows security events and ingested a custom log into Log Analytics.
> - **Windows security logs:** found failed RDP logins (Event ID 4625) in Event Viewer.
> - **Log enrichment:** ran a PowerShell script that used a geolocation API to add location data to failed logins.
> - **KQL:** parsed raw log lines with `extract()` and counted failed logins with `summarize`.
> - **Data visualization:** built a Sentinel workbook that maps where the login attempts came from.
> - **MITRE ATT&CK mapping:** identified the repeated login attempts as brute force (T1110).
{: .prompt-tip }

## Why this lab

SOC analysts spend a lot of their day watching a SIEM for brute-force attacks: someone trying password after password until one works. It's easy to read about that in a textbook. It's different when you watch it happen to a machine you built. This lab shows how fast an exposed machine gets found and attacked, and it walks through the whole pipeline a SOC uses to see it: collect the logs, enrich them, query them, and visualize them.

## What you'll learn

- Deploying a Windows VM, a Log Analytics Workspace, and Microsoft Sentinel in Azure
- Opening a VM to the internet on purpose, safely, as a honeypot
- Finding failed logins (Event ID 4625) in Windows Event Viewer
- Using a PowerShell script to add geolocation to failed logins
- Bringing a custom text log into a Log Analytics Workspace
- Writing KQL to pull fields out of raw log lines and count events
- Building a map workbook in Sentinel
- Tying what you see to MITRE ATT&CK (Brute Force, T1110)

## Key concepts

Before touching anything, these are the ideas that make the rest make sense.

### Honeypot

A honeypot is a decoy. You set up a system that looks vulnerable, wait for attackers to go after it, and watch what they do. It can pass for a web server, a database, or a virtual machine, but there's nothing valuable on it, so your real systems and data aren't at risk.

![Diagram of a honeypot sitting between the internet and an internal network](/assets/img/posts/sentinel-honeypot/02-honeypot-diagram.png)
*What you're looking at: attackers from the internet reach the honeypots, while the real internal network sits behind them. Why it matters: the decoy takes the hits so you can study them.*

### SIEM

SIEM stands for Security Information and Event Management. It pulls logs from firewalls, intrusion detection systems, servers, and other sources into one place, then correlates them so you can spot suspicious activity in real time. It can also send alerts, generate compliance reports, and help with incident response. The honeypot is the bait. The SIEM is where you see what happened, and in a real environment it would be watching your actual systems.

![Microsoft Sentinel diagram showing collect, detect, investigate, and respond](/assets/img/posts/sentinel-honeypot/03-sentinel-siem-soar.png)
*What you're looking at: Sentinel's four jobs, collect, detect, investigate, and respond. Why it matters: this lab covers the first two, getting logs in and spotting the attack.*

### Log Analytics Workspace

A Log Analytics Workspace is the Azure container where logs are stored. Everything the VM and the script produce ends up here, and it's what Sentinel reads from.

### KQL

KQL (Kusto Query Language) is the query language used in Log Analytics and Sentinel. You use it to filter, parse, and summarize log data. In this lab it turns raw log lines into fields like username, source IP, and country.

### Event ID 4625

Event ID 4625 is the Windows Security event for a failed logon. Every wrong password on the VM writes one of these, and it records details like the account name that was tried and the IP address it came from.

### MITRE ATT&CK

MITRE ATT&CK is a public knowledge base of the tactics (the "why") and techniques (the "how") attackers use. It gives analysts a shared vocabulary, so "thousands of failed logins" becomes "Brute Force, T1110."

![Lab architecture: Windows VM, NSG, Log Analytics Workspace, and Microsoft Sentinel inside a resource group](/assets/img/posts/sentinel-honeypot/04-lab-architecture.png)
*What you're looking at: how the pieces connect. The VM is exposed through its network security group, its logs go to the Log Analytics Workspace, and Sentinel sits on top of the workspace.*

## What the lab covers

- Deploying a virtual machine, a Log Analytics Workspace, and Sentinel in Azure
- Collecting the VM's security logs with Defender for Cloud
- Turning off the Windows firewall and reading failed logins in Event Viewer
- Sending failed logins to a custom log with their location attached
- Querying those logs with KQL (Kusto Query Language)
- Plotting the attacks on a world map in Sentinel
- Matching what I saw to the MITRE ATT&CK Enterprise framework

**Operating system:** Windows 10 Pro (22H2)

**Tools:** Azure Sentinel, Remote Desktop, KQL

## Step 1: Create the virtual machine

This is the honeypot.

**Why we're doing this:** We need a machine attackers can reach. The network security group (NSG) is Azure's firewall for the VM, so this is also where we decide what traffic is allowed in.

- Log in to the Azure Portal and create a virtual machine. On the **Basics** tab I used:
  - Resource group: a new one, `Honeypotlab-vm_group` (a folder for everything in the lab)
  - Virtual machine name: `Honeypotlab-vm`
  - Region: West US (pick one close to you)
  - Image: Windows 10 Pro
  - Size: Standard_D2s_v3

   ![Create a virtual machine Basics tab with the honeypot settings](/assets/img/posts/sentinel-honeypot/05-create-vm-basics.png)
   *The Basics tab: resource group, VM name, region, and the Windows 10 Pro image.*

- On the **Networking** tab, set **NIC network security group** to **Advanced**, then click **Create new**.

   ![Networking tab with NIC network security group set to Advanced](/assets/img/posts/sentinel-honeypot/06-create-vm-networking-nsg.png)
   *Advanced lets you edit the NSG rules instead of accepting the defaults.*

- Remove the default inbound rule (`default-allow-rdp`) and add your own that lets traffic in from the internet.

   ![Default inbound rule default-allow-rdp in the new network security group](/assets/img/posts/sentinel-honeypot/07-nsg-default-rdp-rule.png)
   *The default rule allows RDP (port 3389). Removing it and adding your own rule is how you control exactly who can reach the VM.*

   ![Removing the default rule from the network security group](/assets/img/posts/sentinel-honeypot/08-nsg-remove-default-rdp.png)
   *The NSG after the default rule is removed, ready for the new inbound rule.*

- Click **Review + create**, then **Create**.

   ![Validation passed on the Review + create tab](/assets/img/posts/sentinel-honeypot/09-vm-validation-passed.png)
   *Validation passed means Azure accepted the settings and the VM can be created.*

> **Heads up:** An NSG rule that allows inbound traffic from anywhere, plus the firewall turned off in Step 8, is what makes this VM a honeypot. Never do this on a machine that holds anything real, and delete the resource group when you're done.
{: .prompt-danger }

**What you learned:** A VM's exposure starts at the network security group, before you ever log in to Windows.

## Step 2: Create a Log Analytics Workspace

All the logs end up here, normal and suspicious, so this is where you'll go to investigate anything.

**Why we're doing this:** Both Defender for Cloud and Sentinel need somewhere to store and read logs. The workspace is that place.

- Search for **Log Analytics Workspace** and click **Create**.
- Put it in the same resource group as the VM, name it something you'll recognize (mine is `law-honeypot`), and pick the same region.

   ![Create Log Analytics workspace with resource group Honeypotlab-vm_group and name law-honeypot](/assets/img/posts/sentinel-honeypot/10-create-log-analytics-workspace.png)
   *The workspace `law-honeypot` in the same resource group and region as the VM.*

**What you learned:** The workspace is the central store; everything else in the lab writes to it or reads from it.

## Step 3: Configure Microsoft Defender for Cloud

Defender for Cloud keeps checking your environment for weak spots and recommends ways to fix them.

**Why we're doing this:** Defender for Cloud is what installs the logging agent on the VM and decides which Windows security events get collected.

- Go to **Microsoft Defender for Cloud** in Azure. On the **Getting started** page, select your subscription and click **Install agents**.

   ![Defender for Cloud Getting started page with the Install agents button](/assets/img/posts/sentinel-honeypot/11-defender-getting-started.png)
   *Getting started: select the subscription, then install agents.*

   ![Defender for Cloud install agents page](/assets/img/posts/sentinel-honeypot/13-defender-install-agents.png)
   *The install agents page, where the logging agent gets turned on for the subscription.*

- Go to **Environment settings** and open your workspace.

   ![Defender for Cloud Environment settings showing the workspace](/assets/img/posts/sentinel-honeypot/15-defender-environment-settings.png)
   *Environment settings, where you open the workspace to change its Defender plans and data collection.*

- Under **Defender plans**, turn **Servers** on, leave **SQL servers** off, and click **Save**. Foundational CSPM is free and already on.

   ![Defender plans with Servers turned on](/assets/img/posts/sentinel-honeypot/12-defender-plan-servers.png)
   *Servers turned on.*

   ![Defender plans with SQL servers off](/assets/img/posts/sentinel-honeypot/14-defender-plans-workspace.png)
   *SQL servers left off, since there's no database in this lab.*

- Under **Data collection**, select **All Events** and save, so every Windows security event gets logged.

   ![Data collection set to All Events](/assets/img/posts/sentinel-honeypot/16-defender-data-collection-all-events.png)
   *All Events makes sure failed logons (4625) are collected, not just a subset.*

> **2026 note:** The agent Defender installed here was the legacy Log Analytics agent. Today, server protection in Defender for Cloud uses the Azure Monitor Agent.
{: .prompt-info }

**What you learned:** Data collection settings decide which events you can investigate later. If 4625 isn't collected, the attack is invisible.

## Step 4: Connect your virtual machine (VM)

Connect the VM to the workspace so its activity gets logged.

**Why we're doing this:** Creating the workspace doesn't connect anything to it. The VM has to be attached before its events show up.

- In the Log Analytics Workspace, find your virtual machine and select **Connect**.

   ![Honeypotlab-vm in the workspace virtual machines list with the Connect button](/assets/img/posts/sentinel-honeypot/17-law-connect-vm.png)
   *The VM before it's connected: status "Not connected."*

**What you learned:** Logs only flow once the machine is connected to the workspace.

## Step 5: Deploy Microsoft Sentinel

Sentinel reads through the logs and looks for patterns or anomalies that could be a threat.

**Why we're doing this:** Sentinel adds the SIEM layer on top of the workspace: queries, analytics, and the workbooks we'll use for the map.

- Go to **Microsoft Sentinel** in Azure.
- Add it to the `law-honeypot` workspace you created earlier.

   ![Microsoft Sentinel workspaces list with law-honeypot](/assets/img/posts/sentinel-honeypot/18-sentinel-workspaces.png)
   *Sentinel added to `law-honeypot`.*

**What you learned:** Sentinel doesn't store logs itself; it works on top of a Log Analytics Workspace.

## Step 6: Access your VM with Remote Desktop (RDP)

You need to get into the VM to configure it and test things like failed logins. It works like logging in to your own computer, except this one runs in the cloud.

**Why we're doing this:** The rest of the setup happens inside Windows: checking Event Viewer, turning off the firewall, and running the script.

- Open the VM from the Azure home page and copy its public IP address.

   ![Azure home page with recent resources](/assets/img/posts/sentinel-honeypot/19-azure-home-resources.png)
   *The Azure home page, where the VM shows up under recent resources.*

   ![VM overview with the public IP address circled and redacted](/assets/img/posts/sentinel-honeypot/20-vm-overview-public-ip.png)
   *The VM overview. The public IP (circled, redacted here) is the address you connect to, and the same address attackers will find.*

- Open Remote Desktop on your local machine and add the VM by that IP.

   ![Remote Desktop with the saved PC](/assets/img/posts/sentinel-honeypot/21-remote-desktop-saved-pc.png)
   *The VM saved in Remote Desktop.*

- Log in with the admin credentials you set up.

   ![Remote Desktop login screen](/assets/img/posts/sentinel-honeypot/22-rdp-login-failed.png)
   *The RDP login prompt. The username is redacted.*

**What you learned:** RDP is how you manage the VM, and it's also the door attackers will try to break through.

## Step 7: Trigger audit failures

Before waiting on real attackers, fail a few logins yourself and make sure they get recorded.

**Why we're doing this:** If your own failed logins don't show up, real ones won't either. This is a quick check that logging works before you expose the VM.

- Enter the wrong credentials on purpose.

   ![Your credentials did not work message after a failed RDP login](/assets/img/posts/sentinel-honeypot/23-rdp-credentials-did-not-work.png)
   *A deliberate failed login. The username and IP are redacted.*

- Open **Event Viewer** on the VM and look for the failed attempts under **Event ID 4625**.

   ![Event Viewer showing failed logon events with Event ID 4625](/assets/img/posts/sentinel-honeypot/24-event-viewer-4625.png)
   *Event Viewer, Windows Logs > Security. Each Audit Failure with Event ID 4625 is a failed logon.*

The IP address where the failed login came from

> **Under the hood:** When a logon fails, Windows writes a 4625 event to the Security log. The event includes the account name that was tried, the logon type, the failure reason, and the source network address. Logon type 3 is a network logon and type 10 is Remote Desktop, which is what RDP attempts use. The script in Step 9 reads this same log and pulls the source address out of each 4625 event.
{: .prompt-info }

**What you learned:** Event ID 4625 is the record of a failed login, and it's the raw material for everything that follows.

## Step 8: Disable the VM firewall

This is the part that makes the VM a target. With the firewall off, anyone on the internet can reach it, so only do this on a machine you set up for the lab.

**Why we're doing this:** Even with the NSG open, the Windows firewall blocks unsolicited traffic like ping. Turning it off makes the VM fully reachable, the way a badly configured machine on the internet would be.

- Run a continuous ping from your host machine to the VM.

   ![Command prompt showing ping request timed out](/assets/img/posts/sentinel-honeypot/25-ping-before-firewall-off.png)
   *Ping before turning off the firewall. The VM's IP and my local username are redacted.*

You'll see "request timed out" over and over because the VM's firewall is blocking the requests.

- In the VM, open **Windows Defender Firewall** and click **Windows Defender Firewall Properties**.

   ![Windows Defender Firewall with Advanced Security, properties circled](/assets/img/posts/sentinel-honeypot/26-firewall-advanced-settings.png)
   *Windows Defender Firewall Properties, where each profile can be turned off.*

- Turn the firewall off for the domain, private, and public profiles.

   ![Domain profile firewall state off](/assets/img/posts/sentinel-honeypot/27-firewall-domain-off.png)
   *Domain profile: Off.*

   ![Private profile firewall state off](/assets/img/posts/sentinel-honeypot/28-firewall-private-off.png)
   *Private profile: Off.*

   ![Public profile firewall state off](/assets/img/posts/sentinel-honeypot/29-firewall-public-off.png)
   *Public profile: Off. This is the one that applies to internet traffic.*

Once it's off, the pings start getting replies. The VM is now reachable.

![Command prompt showing ping replies from the VM](/assets/img/posts/sentinel-honeypot/30-ping-after-firewall-off.png)
*Ping after turning off the firewall. Replies mean the VM is reachable. IPs are redacted.*

**What you learned:** The ping test is a simple before-and-after check that the VM went from blocked to exposed.

## Step 9: Create a log exporter with PowerShell

This script grabs the failed logins and sends them to a geolocation service to find out where they're coming from. I didn't write it. It's [Josh Madakor's](https://github.com/joshmadakor1/Sentinel-Lab), and I just used it.

**Why we're doing this:** A 4625 event tells you an IP address, but not where it is. The script adds latitude, longitude, country, and state so the attacks can be mapped.

- Download the log exporter script from GitHub: `Custom_Security_Log_Exporter.ps1`
- Create an account at [ipgeolocation.io](https://ipgeolocation.io/), get an API key, and paste it into the script:

```powershell
# Get API key from here: https://ipgeolocation.io/
$API_KEY      = "paste activation key here"
```

This line sends the output to the ProgramData folder:

```powershell
$LOGFILE_PATH = "C:\ProgramData\$($LOGFILE_NAME)"
```

- Run it in PowerShell ISE on the VM.

   ![PowerShell ISE running the log exporter script with sample and live failed logon records](/assets/img/posts/sentinel-honeypot/31-powershell-log-exporter.png)
   *The script in PowerShell ISE. The top shows sample records; the bottom console shows real failed logins it found, with location data added. IPs are redacted.*

   ![C:\ProgramData folder containing the failed_rdp file](/assets/img/posts/sentinel-honeypot/32-programdata-folder.png)
   *`C:\ProgramData`, where the script writes `failed_rdp`.*

> **Under the hood:** The script watches the Security log for new 4625 events. For each one, it reads the source IP and calls the ipgeolocation.io API with your key. The API returns the location for that IP, and the script writes one line per failed login to `C:\ProgramData\failed_rdp`, with fields like `latitude`, `longitude`, `destinationhost`, `username`, `sourcehost`, `state`, `country`, `label`, and `timestamp`, separated by commas. It keeps running in a loop, so leave it open. It also writes a few sample records with `destinationhost:samplehost`, which is why the KQL later filters those out.
{: .prompt-info }

> **Keep your API key private:** Don't paste a screenshot or a copy of the script with your real key in it anywhere public.
{: .prompt-warning }

**What you learned:** Enrichment turns a bare IP address into something you can map and group by country.

## Step 10: Configure custom logs

A custom log lets the workspace track these specific failed logins.

**Why we're doing this:** The workspace collects Windows security events, but it doesn't know about the script's text file. A custom log teaches it to read that file.

I did this in January 2025 with the MMA-based option. Microsoft retired that agent in August 2024 and replaced it with the Azure Monitor Agent, so if you're following along now, your screens may look different or this option may not work.

- On the VM, go to `C:\ProgramData` and open "failed_rdp". Copy everything in it, paste it into Notepad on your host machine, and save it to your desktop as "failed_rdp.log".
- Back in the Azure portal, go to **Log Analytics Workspace > Tables > Create > New custom log (MMA-based)**, and select that file as the sample.

   ![Upload a sample log for the new custom log](/assets/img/posts/sentinel-honeypot/33-custom-log-sample.png)
   *Uploading `failed_rdp.log` as the sample so Azure can see the format.*

- Check that the records look right on the next screen.

   ![Custom log collection path with sample records listed](/assets/img/posts/sentinel-honeypot/34-custom-log-record-delimiter.png)
   *The sample records, one per line. IPs are redacted.*

- Set the collection path to `C:\ProgramData\failed_rdp.log`.

   ![Custom log collection path set on the VM](/assets/img/posts/sentinel-honeypot/35-custom-log-collection-path.png)
   *The path tells the agent on the VM which file to collect.*

- Name the custom log `FAILED_RDP_WITH_GEO` and create it. Azure adds `_CL` to the end.

   ![Custom log named FAILED_RDP_WITH_GEO](/assets/img/posts/sentinel-honeypot/36-custom-log-name.png)
   *The custom log name. It becomes the table `FAILED_RDP_WITH_GEO_CL`.*

> **Under the hood:** With the legacy agent, each line of the text file became one row in the custom table, stored in a single column called `RawData`. That's why the KQL in Step 11 has to pull the fields out of `RawData` itself. With today's Azure Monitor Agent and a Data Collection Rule, you can define columns up front or use a transformation, but the idea is the same: get each line into the workspace.
{: .prompt-info }

**What you learned:** A custom log is how data that isn't a standard Windows event gets into Log Analytics.

## Step 11: Query the logs

Before building the map, check that data is coming in. The Sentinel overview page is a quick way to tell. Mine showed 35.3K events in 24 hours, and 10.4K of those were in the failed RDP log.

**Why we're doing this:** There's no point building a map on data that isn't arriving. These queries confirm the pipeline works and shape the data for the map.

![Sentinel overview showing events and alerts over 24 hours](/assets/img/posts/sentinel-honeypot/37-sentinel-overview.png)
*The Sentinel overview: 35.3K events in 24 hours, with the failed RDP log among the data sources.*

- In Sentinel, open **Logs** and run this to see the failed logins Windows recorded:

```kusto
SecurityEvent | where EventID == 4625
```

- Then run this to see the ones the script sent over with a location:

```kusto
FAILED_RDP_WITH_GEO_CL
```

![Logs query results for FAILED_RDP_WITH_GEO_CL](/assets/img/posts/sentinel-honeypot/38-logs-failed-rdp-custom-log.png)
*Each row is one line from the script, all in `RawData`. The subscription ID is redacted.*

- This one splits the raw data into fields you can work with:

```kusto
FAILED_RDP_WITH_GEO_CL
| extend username = extract(@"username:([^,]+)", 1, RawData),
  timestamp = extract(@"timestamp:([^,]+)", 1, RawData),
  latitude = extract(@"latitude:([^,]+)", 1, RawData),
  longitude = extract(@"longitude:([^,]+)", 1, RawData),
  sourcehost = extract(@"sourcehost:([^,]+)", 1, RawData),
  state = extract(@"state:([^,]+)", 1, RawData),
  label = extract(@"label:([^,]+)", 1, RawData),
  destination = extract(@"destinationhost:([^,]+)", 1, RawData),
  country = extract(@"country:([^,]+)", 1, RawData)
| where destination != "samplehost"
| where sourcehost != ""
| summarize event_count = count() by timestamp, label, country, state, sourcehost, username, destination, longitude, latitude
```

![KQL query with extracted fields and results table](/assets/img/posts/sentinel-honeypot/40-kql-parsed-fields.png)
*The same data after parsing: username, source IP, country, latitude, and longitude are now separate columns. IPs and the account menu are redacted.*

> **Under the hood:** `extract()` uses a regular expression. `username:([^,]+)` finds the text `username:` and captures everything after it up to the next comma. `extend` adds each captured value as a new column. The two `where` lines drop the script's sample records and any line without a source IP, and `summarize ... count()` groups identical rows and counts them.
{: .prompt-info }

If nothing shows up right away, give it time. The query and the VM can take up to twenty minutes to sync. Keep the PowerShell script running the whole time.

**What you learned:** KQL can turn one raw text column into clean, countable fields.

## Step 12: Map the attacks

**Why we're doing this:** A table of thousands of rows is hard to read. A map shows at a glance where the attacks come from and which sources are loudest.

- Go to **Microsoft Sentinel > Workbooks > Add new workbook**.
- Remove the default widgets, add a query, and paste this in:

```kusto
FAILED_RDP_WITH_GEO_CL
| where isnull(sourcehost_CF) == false
| summarize event_count=count() by sourcehost_CF, latitude_CF, longitude_CF, country_CF, label_CF, destinationhost_CF
| where destinationhost_CF != "samplehost"
| where sourcehost_CF != ""
```

The fields ending in `_CF` are custom fields extracted from the raw log. If you don't have them, this query will fail. Use the one from Step 11 instead, since it pulls the same values out itself.

- Set **Visualization** to **Map**.

> **Under the hood:** The map visualization plots each row by its latitude and longitude, and uses the count and label to size and name the bubbles. That's why the geolocation from Step 9 matters: without coordinates, there's nothing to plot.
{: .prompt-info }

**What you learned:** A workbook turns query results into a visual that tells the story quickly.

## What I saw

Five minutes after I finished the lab, the map already showed about 10,000 failed logins, almost all from one IP address in the Netherlands.

![Map after five minutes with a large bubble over the Netherlands](/assets/img/posts/sentinel-honeypot/41-map-after-5-minutes.png)
*Five minutes in: about 10K failed logins from one IP in the Netherlands. Attacker IPs are redacted.*

About 12 hours in, that same IP was still on top with 9.49K. Belarus (193), Germany (142), and Poland (111) had joined in, with smaller numbers from Russia, India, and Pakistan.

![Map after 12 hours with bubbles across Europe and Asia](/assets/img/posts/sentinel-honeypot/42-map-after-12-hours.png)
*Twelve hours in: more countries show up, but the Netherlands IP is still on top.*

After about a week, the top source was an IP in the United States with 4.36K, followed by one in Russia with 987. Lithuania, the Philippines, Greece, and Ireland showed up too.

![Map after about a week with bubbles around the world](/assets/img/posts/sentinel-honeypot/43-map-after-one-week.png)
*About a week in: the top source is now an IP in the United States.*

The map only shows where the IP address is. The person behind it could be anywhere.

They were guessing usernames too. The logs show ADMIN, ADMINISTRATOR, USER, PC, HP, and student1, plus a run of first names like RYKER, MAXWELL, and ZACHARY.

## Step 13: Match it to MITRE ATT&CK

MITRE ATT&CK catalogs the techniques attackers use and ways to defend against them. Thousands of failed logins from one IP, cycling through common usernames, is Brute Force (T1110), which falls under the Credential Access tactic.

**Why we're doing this:** Naming the technique ties what I saw to how defenders detect and mitigate it, and it's the language SOC teams use in reports and detections.

![MITRE ATT&CK tactics chart](/assets/img/posts/sentinel-honeypot/44-mitre-attack-tactics.png)
*The MITRE ATT&CK Enterprise tactics. Credential Access is where Brute Force (T1110) lives.*

**What you learned:** Mapping activity to ATT&CK turns observations into a shared, searchable description of attacker behavior.

## Conclusion

I never told anyone this machine existed and it still got thousands of login attempts. That's why firewalls and strong passwords matter.

Next I want to connect my Active Directory home lab to Sentinel, attack it myself from a Kali VM, and write my own detections to catch it.

If you build this one, delete the resource group when you're done. The VM is wide open and Azure keeps charging you for it.

## Key takeaways / skills demonstrated

- **Cloud deployment:** Created and configured Azure resources (VM, NSG, Log Analytics Workspace, Sentinel) in one resource group.
- **Log collection:** Connected a Windows VM to a workspace and chose which security events to collect.
- **Windows security logs:** Found and read failed logons (Event ID 4625) in Event Viewer.
- **Enrichment with scripting:** Used a PowerShell script and a geolocation API to add location data to failed logins.
- **Custom log ingestion:** Brought a text log into Log Analytics as a custom log table.
- **KQL:** Filtered events, parsed raw text into fields with `extract()`, and counted them with `summarize`.
- **Visualization:** Built a Sentinel workbook map of attack sources.
- **Threat analysis:** Recognized brute-force behavior and mapped it to MITRE ATT&CK T1110.
- **Security hygiene:** Redacted IPs, IDs, and account names before sharing screenshots, and cleaned up the exposed VM afterward.

## Troubleshooting

- **No 4625 events in Event Viewer:** Make sure you're looking under Windows Logs > Security, and that the failed logins actually happened on this VM.
- **VM not sending logs:** Check that the VM shows as connected in the workspace (Step 4) and that data collection is set to All Events (Step 3).
- **Ping still times out after turning off the firewall:** Check all three profiles, especially Public, and check the NSG inbound rules.
- **`failed_rdp` is empty or missing:** Make sure the script is running, the API key is valid, and there has been at least one failed login.
- **Custom log table is empty:** Give it time. It can take up to twenty minutes to sync, and the script has to keep running.
- **Map query fails on `_CF` fields:** Those custom fields may not exist in your table. Use the Step 11 query instead.
- **Custom log (MMA-based) option is missing:** That's expected now. Use the Azure Monitor Agent with a Data Collection Rule for custom text logs (see the 2026 note at the top).

## Sources

- Original post: [Sentinel SIEM Honeypot Lab w/ Microsoft Azure on Medium](https://medium.com/@abelkiros/sentinel-siem-honeypot-lab-w-microsoft-azure-62ddbf96a06e)
- Josh Madakor, Sentinel-Lab script: [github.com/joshmadakor1/Sentinel-Lab](https://github.com/joshmadakor1/Sentinel-Lab)
- Microsoft Learn, [Log Analytics agent migration (retired August 31, 2024)](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-migration)
- Microsoft Learn, [Migrate from Log Analytics agent custom log tables to Azure Monitor Agent DCR-based custom logs](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-custom-text-log-migration)
- Microsoft Learn, [Send data to Azure Monitor Logs with the Logs ingestion API](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/tutorial-logs-ingestion-api?tabs=dcr)
- [ipgeolocation.io](https://ipgeolocation.io/)
- [MITRE ATT&CK T1110: Brute Force](https://attack.mitre.org/techniques/T1110/)
