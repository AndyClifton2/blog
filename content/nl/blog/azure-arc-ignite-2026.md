---
title: "Azure Arc op Ignite 2026: mijn top 5 van nieuwe dingen"
date: 2026-12-16
author: Andy Clifton
tags: [Azure, Azure Arc, Azure Catalyst, Azure Local, Hybride cloud, Ignite]
thumbnail: "/img/arc-ignite-2026.jpg"
description: "Microsoft Ignite 2026 zat vol met Azure Arc nieuws. Mijn top 5: Azure Catalyst die je Arc resources meeneemt naar Azure Local, de multicloud connector voor Google Cloud, Machine Inventory met de ConfigMgr connector, baselines die zichzelf herstellen met Essential Machine Management, en gratis Hotpatch plus Quick Machine Recovery."
---

# Azure Arc op Ignite 2026: mijn top 5 van nieuwe dingen

![Azure Arc op Ignite 2026: Azure Arc portal updates](/Images/arcignite2026/arc-portal-hero.png)

## Waarom deze blog?

Ignite 2026 is net achter de rug en zoals elk jaar was het vooral een AI feestje. Agents hier, Copilot daar. Maar wie de moeite nam om tussen de keynotes door te kijken, zag dat Azure Arc een van de drukste productteams van het event had. Tientallen aankondigingen, van portal verbeteringen tot een compleet nieuw modernisatieplatform met de naam Azure Catalyst.

Het probleem met zo'n stortvloed aan nieuws is dat je door de bomen het bos niet meer ziet. Wat is GA, wat is preview, wat is "coming soon" en wat is gewoon een nieuwe naam voor iets dat al bestond? In deze blog zet ik de vijf dingen op een rij die voor mij, en voor de organisaties waar ik mee werk, echt het verschil gaan maken. Per onderdeel vertel ik wat het is, wat de status is en waar je op moet letten.

## 1. Azure Catalyst: je Arc identiteit gaat mee naar Azure Local

![Microsoft Ignite 2026: Sovereign Private Cloud aankondigingen](/Images/arcignite2026/sovereign-private-cloud.jpg)

De grootste nieuwe naam van Ignite was **Azure Catalyst**. Microsoft noemt het een agent gedreven modernisatie ervaring over Azure en GitHub heen. Concreet brengt Catalyst discovery, planning, migratie en modernisatie samen in één omgeving, met de Azure Catalyst agent voor IT teams en GitHub Copilot modernization voor developers. Wie Azure Migrate kent, gaat veel herkennen: de migratie naar Azure Local, voorheen "Azure Migrate to Azure Local", valt nu onder Catalyst. Microsoft denkt daarbij in vier stappen: Discover, Decide, Plan en Execute.

Waarom staat dit in een Arc lijstje? Om één functie die in de aankondiging bijna als voetnoot staat, maar in de praktijk enorm is.Catalyst kan bestaande Arc enabled server resources behouden wanneer je ondersteunde VMware of Hyper-V workloads migreert naar Azure Local. Dat betekent dat je RBAC toewijzingen, policies, tags, monitoring configuratie en extensies niet kwijtraakt.

Wie wel eens een server van VMware naar Azure Local heeft gemigreerd terwijl die al in Arc zat, weet hoe dat ging. De oude Arc resource opruimen, de nieuwe VM opnieuw onboarden, alle policies en tags opnieuw toewijzen, en hopen dat je in Log Analytics niet met twee resources voor dezelfde server blijft zitten. Juist bij overheidsorganisaties waar governance via tags en policies strak is ingericht, kost dat veel tijd. Dat werk valt nu weg.

Een paar andere dingen rond Catalyst en Azure Local die het weten waard zijn:

| Onderdeel | Status |
| --- | --- |
| Migratie naar Trusted Launch VM's op Azure Local via Catalyst | GA |
| SQL Server op Azure Local | GA |
| Nieuw VMware data plane op basis van SCSI HotAdd, zonder VDDK afhankelijkheid | Preview, eind 2026 |
| Private endpoint ondersteuning voor Azure Catalyst | GA verwacht Q1 2027 |
| Overgang van connected naar disconnected Azure Local | Preview |

Vooral het nieuwe VMware data plane is interessant. De VDDK afhankelijkheid was bij veel migraties een bron van gedoe met versies en licenties. Bestaande projecten op basis van VDDK blijven overigens gewoon ondersteund.

**Mijn advies:** heb je een VMware exit naar Azure Local op de planning staan en zitten die servers al in Arc? Wacht dan niet met het onboarden, maar doe het juist eerst. Je governance gaat dan mee.

## 2. De multicloud connector wordt volwassen

Op Ignite 2025 kwam de multicloud connector voor AWS. Dit jaar is de **connector voor Google Cloud GA**. Daarmee kun je resources uit beide clouds inventariseren en Arc onboarden vanuit één plek in Azure. Nieuw in public preview is ook het onboarden van GKE en EKS clusters via dezelfde connector, zodat ook Kubernetes in de andere clouds in je Arc inventaris terechtkomt.

Twee uitbreidingen van de connector springen er voor mij uit:

**ESU via de connector.** Windows Server 2016 machines in AWS en Google Cloud kunnen via de multicloud connector worden ingeschreven voor Extended Security Updates, net als in aanmerking komende SQL Server instances. Let wel op de voorwaarden: de machines moeten via dezelfde connector Arc onboarded zijn en je hebt een bestaande, geactiveerde ESU licentie nodig (Standard, virtual core, minimaal 8 cores per VM). De connector maakt die licentie niet voor je aan. Inschrijven installeert ook nog geen updates, dat blijft je eigen patchproces. Met `azcmagent show` controleer je of de ESU status op *Active* staat.

**Security baselines vanuit de connector** (preview). Je kiest bij de connector welke CIS benchmarks en Azure security baselines je wilt toepassen. Azure Policy wijst die dan toe op de subscription van de connector en Machine Configuration rapporteert drift. Let op dat dit alleen auditeert, niets wordt automatisch aangepast. En Machine Configuration kosten gelden gewoon voor Arc enabled servers.

![Bij de multicloud connector kies je welke security baselines je wilt toepassen om drift te rapporteren via Azure Policy en Machine Configuration](/Images/arcignite2026/security-baselines.png)

Voor organisaties die "multicloud" vooral hebben omdat een leverancier of een fusie het zo heeft besloten, is dit goed nieuws. Eén plek voor inventaris, ESU en compliance, ongeacht waar de server draait.

## 3. Machine Inventory en de Configuration Manager connector

De vraag die ik bij een Arc traject het vaakst als eerste krijg is simpel: "Wat hebben we eigenlijk staan?" Daar heeft Microsoft dit jaar twee antwoorden op.

**Machine Inventory** (preview) geeft een read only overzicht van certificaten, applicaties, gebruikers, groepen, services en Windows rollen over al je Azure VM's en Arc enabled servers heen. Op Linux beperkt het zich tot software en daemons. Het overzicht markeert certificaten die binnen 30 dagen verlopen, je kunt filteren, exporteren naar CSV en met één klik de onderliggende Azure Resource Graph query openen. Dat laatste vind ik zelf het mooiste: je kunt de query direct hergebruiken in een workbook of een alert.

![Machine Inventory brengt inventarisgegevens samen in één overzicht, inclusief certificaten die binnenkort verlopen](/Images/arcignite2026/machine-inventory.png)

Verlopen certificaten zijn nog altijd een van de meest voorkomende oorzaken van incidenten die volkomen voorkomen hadden kunnen worden. Een tenant breed overzicht zonder extra tooling is daarom meer waard dan het op het eerste gezicht lijkt. Wel belangrijk: Machine Inventory vernieuwt niets en wijzigt geen configuratie. Het laat zien, meer niet.

De **Configuration Manager connector** (preview) pakt het andere probleem aan: de servers die nog niet in Arc zitten. De connector draait op je ConfigMgr site server en haalt de server inventaris uit ConfigMgr naar Azure, zonder dat je eerst op elke machine de Connected Machine agent hoeft te installeren. ConfigMgr blijft gewoon de dagelijkse beheertool. Je hebt agent versie 1.70 of hoger op de site server nodig, PowerShell 5.1 en toegang tot de SMS Provider. De inventaris ververst dagelijks en het kan tot 24 uur duren voordat alles zichtbaar is.

Eén waarschuwing: kies bij het instellen niet zomaar de collectie *All Systems*. Dan staat ineens elke client in Azure, inclusief alle werkplekken. Maak een aparte collectie met alleen de servers die je wilt zien.

Zie de connector als discovery en als opstap. Voor echt beheer via Arc, zoals policies, updates en extensies, heb je de agent nog steeds nodig.

## 4. Baselines die zichzelf herstellen en Essential Machine Management

Tot nu toe was Machine Configuration vooral een rapportagemiddel. Je zag keurig welke servers afweken van de baseline, en daarna moest je zelf aan de slag met GPO's, scripts of DSC. Dat verandert.

**Baseline remediation** (public preview) herstelt drift ten opzichte van de Azure Security Baseline voor Windows en Linux en de CIS Linux baseline, in plaats van het alleen te rapporteren. Daarnaast zijn er nieuwe baselines bijgekomen: CIS voor Windows Server 2022 en 2025 als audit (GA) en STIG voor Linux met audit en remediation. Er komt ook een centrale Machine Configuration hub in de portal met een overzicht van compliance over je hele vloot.

Daar bovenop komt **Essential Machine Management (EMM)** in preview. Zet je EMM aan op een subscription, dan wordt elke VM en elke Arc enabled server daarin automatisch ingeschreven voor monitoring, update management, baseline auditing en change tracking. Eén schakelaar in plaats van vijf losse policy initiatives.

Klinkt te mooi? Er zitten wel randjes aan:

* **Geen uitzonderingen.** Je kunt individuele machines niet uitsluiten. Het is de hele subscription of niets. Denk dus na over je subscription indeling voordat je het aanzet.
* **Change Tracking conflict.** Machines die al Change Tracking hebben krijgen een tweede data collection rule, en dat wordt niet ondersteund. Ruim de oude regel eerst op.
* **Voorwaarden.** Je hebt een Log Analytics workspace, een Azure Monitor workspace en een user assigned managed identity met Contributor op de subscription nodig.
* **Alleen via de portal** zolang het in preview is.
* **Kosten.** Geen extra kosten voor Azure VM's en voor Arc servers met Software Assurance, PayGo, ESU of Defender for Servers Plan 2. Voor overige Arc servers rekent Microsoft $9,01 per server per maand, met log ingestion apart.

Bestaande instellingen, zoals een Update Manager schema, blijven behouden. Voor nieuwe landing zones is EMM wat mij betreft een no brainer. Voor bestaande omgevingen met een eigen monitoringinrichting zou ik eerst een test subscription pakken.

## 5. Gratis Hotpatch en Quick Machine Recovery

Het laatste punt raakt iets waar beheerders al jaren over klagen: reboots. Hotpatch voor Windows Server 2025 via Arc is nu **gratis**. Geen aparte SKU meer, geen kosten per core. Servers die al waren ingeschreven worden sinds 19 mei 2026 automatisch niet meer gefactureerd. Met Hotpatch ga je van twaalf geplande reboots per jaar naar ongeveer vier, alleen in de baseline maanden.

De voorwaarden: Windows Server 2025 Standard of Datacenter, Virtualization Based Security aan, en de machine moet Arc enabled zijn. Aanzetten doe je in Azure Update Manager, per machine of in bulk via *Update settings*. In de kolom *Hotpatch status* zie je of hij op *Enabled* staat.

Waar Hotpatch reboots voorkomt, helpt **Quick Machine Recovery (QMR)** als het toch misgaat. Na de wereldwijde opstartproblemen van een paar jaar geleden weet iedereen hoe pijnlijk het is als honderden servers niet meer starten en je ze één voor één met de hand moet herstellen. In de nieuwe tab *Windows recovery* (preview) onder Machine Configuration zet je centraal de Windows Recovery Environment aan (Windows Server 2019 en hoger) en optioneel QMR voor Windows Server 2025. Na herhaalde opstartfouten zoekt QMR via Windows Update naar een door Microsoft geleverde oplossing, past die toe en herstart de server. Dat is best effort en alleen voor bekende, breed voorkomende problemen, maar het verschil tussen "wachten op een fix" en "fix wordt automatisch toegepast" kan bij een groot incident uren schelen.

![Het Enable Windows Recovery venster laat zien welke machines geschikt zijn voor Quick Machine Recovery](/Images/arcignite2026/windows-recovery.png)

Let op dat de WinRE partitie vooraf in orde moet zijn. Op oudere installaties is die soms te klein of ontbreekt hij. Met Azure Policy rol je de instelling over grote aantallen machines uit.

## Eervolle vermeldingen:

Vijf is natuurlijk een kunstmatige grens. Een paar dingen die net buiten de top vielen:

* **Automatische upgrade van de Connected Machine agent** is GA. Gezien het supportbeleid, alleen agents jonger dan een jaar worden ondersteund, zou ik dit overal via Azure Policy aanzetten.
* **PIM voor Azure en Arc VM's** (preview): just in time toegang tot servers met sessie opname.
* **VM Applications op Arc servers** (preview): versiebeheerde applicatiepakketten uit de Azure Compute Gallery uitrollen naar Arc servers.
* **Azure File Sync instellen vanuit de Arc portal** (preview).
* **Upgrade Insights voor Arc enabled Kubernetes** (preview).
* **Enable Services Wizard** en **Network Security Perimeter bij onboarding**: allebei aangekondigd als "coming soon", nog niet beschikbaar.

## Conclusie:

Als ik het Arc nieuws van Ignite 2026 in één zin moet samenvatten: Arc gaat van zichtbaarheid naar actie. Een paar jaar geleden was Arc vooral een manier om on-premises servers in de portal te laten verschijnen. Nu herstelt het je baselines, patcht het zonder reboots, herstelt het servers die niet meer opstarten en neemt het je governance mee als je migreert.

Tegelijk is een groot deel van wat er is aangekondigd nog preview. Machine Inventory, de ConfigMgr connector, baseline remediation, EMM en QMR zijn allemaal nog niet GA. Gebruik ze in test omgevingen, maak alvast je ontwerp, maar bouw je productie nog niet op het huidige preview gedrag.

Wat je wél vandaag kunt doen:

1. Hotpatch aanzetten op je Windows Server 2025 machines. Het is gratis, dus er is geen reden meer om te wachten.
2. Automatische agent upgrade via Azure Policy uitrollen.
3. Servers die richting Azure Local gaan nu al in Arc zetten, zodat Catalyst straks je governance kan meenemen.
4. Heb je workloads in Google Cloud: de GCP connector is GA, begin met inventariseren.

Ik ga de komende weken met een paar van deze previews aan de slag in klantomgevingen en deel hier mijn ervaringen zodra ik verder ben.

## Bronnen:

* [From Visibility to Action: Azure Arc Portal Updates at Ignite 2026](https://techcommunity.microsoft.com/blog/azurearcblog/from-visibility-to-action-azure-arc-portal-updates-at-ignite-2026/4578065), Azure Arc Blog, 1 december 2026
* [What's new with Sovereign Private Cloud at Microsoft Ignite 2026](https://techcommunity.microsoft.com/blog/azurearcblog/whats-new-with-sovereign-private-cloud-at-microsoft-ignite-2026/4573886), Azure Arc Blog, 17 november 2026
* [Govern, secure and operate anywhere with Azure Arc](https://techcommunity.microsoft.com/blog/azurearcblog/govern-secure-and-operate-anywhere-with-azure-arc/4573259), Azure Arc Blog
* [Machine Configuration @ Ignite 2026](https://techcommunity.microsoft.com/blog/AzureGovernanceandManagementBlog/machine-configuration--ignite-2026/4573872), Azure Governance and Management Blog
* [Microsoft Ignite 2026: What's new in Azure, the platform purpose built for AI](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/), Microsoft Azure Blog, 17 november 2026
* [Hotpatch voor Arc enabled machines beheren](https://learn.microsoft.com/en-us/azure/update-manager/manage-hot-patching-arc-machines), Microsoft Learn
* [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/), Microsoft
