---
title: "Azure Arc at Ignite 2026: my top 5 new things"
date: 2026-12-16
author: Andy Clifton
tags: [Azure, Azure Arc, Azure Catalyst, Azure Local, Hybrid cloud, Ignite]
thumbnail: "/img/arc-ignite-2026.jpg"
description: "Microsoft Ignite 2026 was packed with Azure Arc news. My top 5: Azure Catalyst carrying your Arc resources over to Azure Local, the multicloud connector for Google Cloud, Machine Inventory with the ConfigMgr connector, self-healing baselines with Essential Machine Management, and free Hotpatch plus Quick Machine Recovery."
---

# Azure Arc at Ignite 2026: my top 5 new things

![Azure Arc at Ignite 2026: Azure Arc portal updates](/Images/arcignite2026/arc-portal-hero.png)

## Why this blog?

Ignite 2026 is behind us and, like every year, it was mostly an AI party. Agents here, Copilot there. But if you took the trouble to look between the keynotes, you saw that Azure Arc had one of the busiest product teams of the event. Dozens of announcements, from portal improvements to a completely new modernization platform called Azure Catalyst.

The problem with a flood of news like that is that you can no longer see the wood for the trees. What is GA, what is preview, what is "coming soon" and what is just a new name for something that already existed? In this blog I list the five things that, for me and for the organizations I work with, are really going to make a difference. For each one I explain what it is, what the status is and what to watch out for.

## 1. Azure Catalyst: your Arc identity moves with you to Azure Local

![Microsoft Ignite 2026: Sovereign Private Cloud announcements](/Images/arcignite2026/sovereign-private-cloud.jpg)

The biggest new name at Ignite was **Azure Catalyst**. Microsoft calls it an agent driven modernization experience across Azure and GitHub. In practice Catalyst brings discovery, planning, migration and modernization together in one place, with the Azure Catalyst agent for IT teams and GitHub Copilot modernization for developers. If you know Azure Migrate, a lot will look familiar: migration to Azure Local, previously "Azure Migrate to Azure Local", now falls under Catalyst. Microsoft frames it in four steps: Discover, Decide, Plan and Execute.

Why is this in an Arc list? Because of one feature that is almost a footnote in the announcement, but huge in practice. **Catalyst can preserve existing Arc enabled server resources** when you migrate supported VMware or Hyper-V workloads to Azure Local. That means you keep your RBAC assignments, policies, tags, monitoring configuration and extensions.

Anyone who has migrated a server from VMware to Azure Local while it was already in Arc knows how that used to go. Clean up the old Arc resource, onboard the new VM again, reassign all policies and tags, and hope you don't end up with two resources for the same server in Log Analytics. Especially at government organizations where governance through tags and policies is tightly set up, that takes a lot of time. That work now disappears.

A few other things around Catalyst and Azure Local worth knowing:

| Item | Status |
| --- | --- |
| Migration to Trusted Launch VMs on Azure Local via Catalyst | GA |
| SQL Server on Azure Local | GA |
| New VMware data plane based on SCSI HotAdd, without VDDK dependency | Preview, end of 2026 |
| Private endpoint support for Azure Catalyst | GA expected Q1 2027 |
| Transition from connected to disconnected Azure Local | Preview |

The new VMware data plane is particularly interesting. The VDDK dependency caused trouble with versions and licensing in many migrations. Existing VDDK based projects remain supported.

**My advice:** do you have a VMware exit to Azure Local planned and are those servers already in Arc? Then don't wait with onboarding, do it first. Your governance moves along with it.

## 2. The multicloud connector grows up

Ignite 2025 brought the multicloud connector for AWS. This year the **connector for Google Cloud is GA**. That lets you inventory resources from both clouds and onboard them to Arc from a single place in Azure. Also new in public preview is onboarding **GKE and EKS clusters** through the same connector, so Kubernetes in the other clouds ends up in your Arc inventory too.

Two extensions of the connector stand out for me:

**ESU through the connector.** Windows Server 2016 machines in AWS and Google Cloud can be enrolled in Extended Security Updates through the multicloud connector, as can eligible SQL Server instances. Mind the prerequisites: the machines must be Arc onboarded through the same connector and you need an existing, activated ESU license (Standard, virtual core, at least 8 cores per VM). The connector does not create that license for you. Enrollment also does not install any updates; that remains your own patch process. Use `azcmagent show` to check that the ESU status is *Active*.

**Security baselines from the connector** (preview). On the connector you choose which CIS benchmarks and Azure security baselines to apply. Azure Policy assigns them at the connector's subscription and Machine Configuration reports drift. Note that this only audits; nothing is changed automatically. And Machine Configuration charges apply to Arc enabled servers.

![On the multicloud connector you choose which security baselines to apply to report drift through Azure Policy and Machine Configuration](/Images/arcignite2026/security-baselines.png)

For organizations that are "multicloud" mainly because a vendor or a merger decided so, this is good news. One place for inventory, ESU and compliance, regardless of where the server runs.

## 3. Machine Inventory and the Configuration Manager connector

The question I most often get first in an Arc project is simple: "What do we actually have?" Microsoft has two answers to that this year.

**Machine Inventory** (preview) gives a read only view of certificates, applications, users, groups, services and Windows roles across all your Azure VMs and Arc enabled servers. On Linux it is limited to software and daemons. The overview flags certificates that expire within 30 days, you can filter, export to CSV and open the underlying Azure Resource Graph query with one click. That last bit is my favourite: you can reuse the query directly in a workbook or an alert.

![Machine Inventory brings inventory data together in one overview, including certificates that expire soon](/Images/arcignite2026/machine-inventory.png)

Expired certificates are still one of the most common causes of incidents that could have been completely prevented. A tenant wide overview without extra tooling is therefore worth more than it seems at first glance. Important though: Machine Inventory renews nothing and changes no configuration. It shows, nothing more.

The **Configuration Manager connector** (preview) tackles the other problem: the servers that are not in Arc yet. The connector runs on your ConfigMgr site server and brings the server inventory from ConfigMgr into Azure, without first installing the Connected Machine agent on every machine. ConfigMgr simply remains the day to day management tool. You need agent version 1.70 or later on the site server, PowerShell 5.1 and access to the SMS Provider. The inventory refreshes daily and it can take up to 24 hours before everything shows up.

One warning: don't just pick the *All Systems* collection during setup. Then suddenly every client is in Azure, including all workstations. Create a separate collection with only the servers you want to see.

See the connector as discovery and as a stepping stone. For real management through Arc, such as policies, updates and extensions, you still need the agent.

## 4. Self-healing baselines and Essential Machine Management

Until now Machine Configuration was mostly a reporting tool. You could see neatly which servers deviated from the baseline, and then you had to fix it yourself with GPOs, scripts or DSC. That is changing.

**Baseline remediation** (public preview) fixes drift from the Azure Security Baseline for Windows and Linux and the CIS Linux baseline, instead of only reporting it. New baselines have also been added: CIS for Windows Server 2022 and 2025 as audit (GA) and STIG for Linux with audit and remediation. There is also a central Machine Configuration hub in the portal with a compliance overview across your whole fleet.

On top of that comes **Essential Machine Management (EMM)** in preview. Turn on EMM for a subscription and every VM and every Arc enabled server in it is automatically enrolled for monitoring, update management, baseline auditing and change tracking. One switch instead of five separate policy initiatives.

Sounds too good to be true? There are some rough edges:

* **No exclusions.** You cannot exclude individual machines. It is the whole subscription or nothing. So think about your subscription layout before you turn it on.
* **Change Tracking conflict.** Machines that already have Change Tracking get a second data collection rule, and that is not supported. Clean up the old rule first.
* **Prerequisites.** You need a Log Analytics workspace, an Azure Monitor workspace and a user assigned managed identity with Contributor on the subscription.
* **Portal only** while it is in preview.
* **Cost.** No extra charge for Azure VMs and for Arc servers with Software Assurance, PayGo, ESU or Defender for Servers Plan 2. For other Arc servers Microsoft charges $9.01 per server per month, with log ingestion billed separately.

Existing settings, such as an Update Manager schedule, are preserved. For new landing zones EMM is a no brainer as far as I'm concerned. For existing environments with their own monitoring setup I would start with a test subscription.

## 5. Free Hotpatch and Quick Machine Recovery

The last point touches something admins have been complaining about for years: reboots. Hotpatch for Windows Server 2025 through Arc is now **free**. No separate SKU anymore, no per core charge. Servers that were already enrolled have automatically not been billed since May 19, 2026. With Hotpatch you go from twelve planned reboots a year to about four, only in the baseline months.

The prerequisites: Windows Server 2025 Standard or Datacenter, Virtualization Based Security enabled, and the machine must be Arc enabled. You turn it on in Azure Update Manager, per machine or in bulk through *Update settings*. The *Hotpatch status* column shows whether it is *Enabled*.

Where Hotpatch prevents reboots, **Quick Machine Recovery (QMR)** helps when things do go wrong. After the worldwide boot problems a few years ago, everyone knows how painful it is when hundreds of servers no longer start and you have to fix them one by one by hand. In the new *Windows recovery* tab (preview) under Machine Configuration you centrally enable the Windows Recovery Environment (Windows Server 2019 and later) and optionally QMR for Windows Server 2025. After repeated startup failures, QMR looks on Windows Update for a Microsoft provided fix, applies it and restarts the server. It is best effort and only for known, widespread problems, but the difference between "waiting for a fix" and "the fix is applied automatically" can save hours in a major incident.

![The Enable Windows Recovery pane shows which machines are eligible for Quick Machine Recovery](/Images/arcignite2026/windows-recovery.png)

Note that the WinRE partition must be in order beforehand. On older installations it is sometimes too small or missing. Use Azure Policy to roll the setting out across large numbers of machines.

## Honourable mentions:

Five is of course an artificial limit. A few things that just missed the top:

* **Automatic upgrade of the Connected Machine agent** is GA. Given the support policy, only agents younger than a year are supported, I would enable this everywhere through Azure Policy.
* **PIM for Azure and Arc VMs** (preview): just in time access to servers with session recording.
* **VM Applications on Arc servers** (preview): deploy versioned application packages from the Azure Compute Gallery to Arc servers.
* **Set up Azure File Sync from the Arc portal** (preview).
* **Upgrade Insights for Arc enabled Kubernetes** (preview).
* **Enable Services Wizard** and **Network Security Perimeter at onboarding**: both announced as "coming soon", not yet available.

## Conclusion:

If I have to summarize the Arc news from Ignite 2026 in one sentence: Arc is moving from visibility to action. A few years ago Arc was mainly a way to make on-premises servers show up in the portal. Now it fixes your baselines, patches without reboots, recovers servers that no longer boot and takes your governance along when you migrate.

At the same time, much of what was announced is still in preview. Machine Inventory, the ConfigMgr connector, baseline remediation, EMM and QMR are all not GA yet. Use them in test environments, start your design, but don't build production on current preview behaviour yet.

What you can do today:

1. Enable Hotpatch on your Windows Server 2025 machines. It's free, so there is no reason to wait anymore.
2. Roll out automatic agent upgrade through Azure Policy.
3. Put servers heading for Azure Local into Arc now, so Catalyst can carry your governance along later.
4. Running workloads in Google Cloud? The GCP connector is GA, start with inventory.

I'll be working with a few of these previews in customer environments over the coming weeks and will share my experiences here once I'm further along.

## Sources:

* [From Visibility to Action: Azure Arc Portal Updates at Ignite 2026](https://techcommunity.microsoft.com/blog/azurearcblog/from-visibility-to-action-azure-arc-portal-updates-at-ignite-2026/4578065), Azure Arc Blog, 1 December 2026
* [What's new with Sovereign Private Cloud at Microsoft Ignite 2026](https://techcommunity.microsoft.com/blog/azurearcblog/whats-new-with-sovereign-private-cloud-at-microsoft-ignite-2026/4573886), Azure Arc Blog, 17 November 2026
* [Govern, secure and operate anywhere with Azure Arc](https://techcommunity.microsoft.com/blog/azurearcblog/govern-secure-and-operate-anywhere-with-azure-arc/4573259), Azure Arc Blog
* [Machine Configuration @ Ignite 2026](https://techcommunity.microsoft.com/blog/AzureGovernanceandManagementBlog/machine-configuration--ignite-2026/4573872), Azure Governance and Management Blog
* [Microsoft Ignite 2026: What's new in Azure, the platform purpose built for AI](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/), Microsoft Azure Blog, 17 November 2026
* [Manage hotpatching on Arc enabled machines](https://learn.microsoft.com/en-us/azure/update-manager/manage-hot-patching-arc-machines), Microsoft Learn
* [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/), Microsoft
