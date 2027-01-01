---
title: "Arc gateway op een bestaande Azure Local: het kan nu wel"
date: 2027-01-01
author: Andy Clifton
tags: [Azure, Azure Arc, Azure Local, Hybride cloud, Netwerk]
thumbnail: "/Images/arcgateway-azurelocal/hero.svg"
description: "Sinds Azure Local 2610 kun je de Azure Arc gateway ook aanzetten op een instance die al draait (preview). Hoe het werkt, hoe je het controleert, wat je met AKS moet doen en waarom je er goed over na moet denken: uitzetten kan niet."
---

# Arc gateway op een bestaande Azure Local: het kan nu wel

## Waarom ik hierop terugkom:

In september schreef ik over de [Azure Arc gateway](/nl/blog/azure-arc-gateway/) en daar zat een vervelende beperking in. Voor Azure Local kon de gateway alleen bij een nieuwe deployment worden ingeschakeld. Had je al een instance draaien, dan had je pech: opnieuw uitrollen of leven met de lange allowlist.

Die beperking is weg. Sinds Azure Local 2610, waarvan de eerste build op 22 oktober 2026 beschikbaar kwam, kun je de gateway ook achteraf aanzetten. Het is nog preview en er zit een addertje onder het gras: **je kunt het niet meer uitzetten**. In deze blog leg ik uit hoe het werkt, wat je vooraf regelt en waar het mis kan gaan. Ik baseer me daarbij op de documentatie van Microsoft.

## Wat er precies verandert:

Als je de gateway aanzet, start Azure een job die de hele instance omzet. Die job doet het volgende:

* Hij koppelt elke machine en de Azure Arc resource bridge aan de gateway.
* Hij configureert de Connected Machine agent, zodat het HTTPS verkeer via de lokale Arc proxy op `localhost:40343` loopt.
* Hij stelt het cluster IP in als proxy voor de resource bridge.
* Hij past WinINet, WinHTTP en de lifecycle configuratie van de instance aan.
* Hij controleert of de HTTPS tunnel werkt.

Bij losse Arc servers koppel je alleen de agent. Hier gaat het hele platform mee, en dat verklaart waarom dit langer op zich liet wachten.

Niet alles gaat door de tunnel. HTTP verkeer wordt niet ondersteund en houdt zijn eigen route. HTTPS naar een adres dat de gateway niet toestaat, valt terug op je enterprise proxy of firewall.

## Wat je vooraf regelt:

| Onderdeel | Eis |
| --- | --- |
| Versie | Solution version 2610 of hoger |
| Gezondheid | Alle machines op *Connected*, resource bridge op *Running*, instance gezond |
| Gateway | Bestaat al, in dezelfde tenant én dezelfde subscription als de instance |
| Firewall | TCP 443 uitgaand vanaf elke machine naar `<gateway-id>.gw.arc.azure.com` |
| TLS inspectie | Uitgeschakeld voor de gateway URL |
| Administratie | Huidige bypass lists, `gatewayBypass` waarden en AKS proxy instellingen vastgelegd |

Let vooral op de subscription. Staat je gateway centraal in een connectivity subscription en Azure Local in een eigen subscription, dan verschijnt hij niet in de lijst. Je hebt dan een gateway nodig in de subscription van Azure Local.

Heb je nog geen gateway, dan maak je die aan in de portal of met de Azure CLI.

### Via de portal

1. Ga in de Azure portal naar **Azure Arc** en open in het menu *Additional setup* > **Azure Arc gateway**.
2. Klik op **Create**.

![Het overzicht van Azure Arc gateways in de portal met linksboven de knop Create](/Images/arcgateway-azurelocal/portal-create-gateway-start.png)

3. Kies bij *Subscription* de subscription waar je Azure Local instance in staat en selecteer een resource group.
4. Vul een naam in, bijvoorbeeld `arcgw-azl-prd-weu-01`, en kies de locatie.

![Het tabblad Basics met de velden Subscription, Resource group, Name en Location](/Images/arcgateway-azurelocal/portal-create-gateway-basics.png)

Let op de tekst boven de velden. Daar staat dat de gateway niet in dezelfde subscription hoeft te staan als je Arc resources. Voor gewone Arc servers klopt dat, maar voor Azure Local moet het dus wel dezelfde subscription zijn.

5. Voeg op het tabblad *Tags* eventueel je tags toe.
6. Controleer alles bij *Review + create* en klik op **Create**.

![Het tabblad Review + create met de samenvatting en de knop Create](/Images/arcgateway-azurelocal/portal-create-gateway-review.png)

Onderaan zie je ook *Download a template for automation*. Handig als je de gateway later via Infrastructure as Code wilt uitrollen.

### Via de Azure CLI

```bash
az extension add -n arcgateway

az arcgateway create --name arcgw-azl-prd-weu-01 \
    --resource-group rg-azl-prd-weu-01 \
    --location westeurope
```

Het aanmaken duurt ongeveer tien minuten, maar het kan oplopen tot twee uur. Doe dit dus niet pas aan het begin van je onderhoudsvenster.

## Hands on: de gateway aanzetten

### Stap 1: open de configuratie

Ga in de Azure portal naar je Azure Local resource en open *Overview*. Onder **Networking** zie je *Arc Gateway (preview)* met de status *Not configured*. Klik op **Configure**.

![De Overview pagina van Azure Local met onder Networking de Arc gateway op Not configured](/Images/arcgateway-azurelocal/cluster-overview-arc-gateway-not-configured.png)

### Stap 2: kies je gateway

Selecteer de bestaande gateway en klik op **Configure**. Dit is het moment waarop je niet meer terug kunt.

![Het Configure Arc gateway venster waarin je een bestaande gateway selecteert](/Images/arcgateway-azurelocal/select-arc-gateway-resource.png)

### Stap 3: wachten en nergens aankomen

De voortgang volg je onder *Jobs (preview)*. De agents kosten ongeveer een kwartier, en voor een instance met meerdere machines rekent Microsoft op 30 tot 60 minuten. Wijzig in die tijd niets aan je firewall of proxy. Haal je tijdens de job endpoints weg, dan kan hij mislukken en blijft je instance half geconfigureerd achter.

![De afgeronde job met alle stappen op Success en bovenaan de melding dat je de AKS clusters nog moet bijwerken](/Images/arcgateway-azurelocal/arc-gateway-enablement-job-completed.png)

Zie je die blauwe balk bovenaan? Daarin staat dat je de proxy configuratie van je AKS clusters nog moet bijwerken. Lees daar niet overheen, ik kom er zo op terug.

## Controleren of het werkt:

Een groene job is een goed begin, maar controleer het ook op de machines zelf. Draai dit op elke node in een PowerShell sessie als administrator:

```powershell
azcmagent show
azcmagent check
```

*Agent Status* moet op *Connected* staan, *Using HTTPS Proxy* op `http://localhost:40343` en bij *Gateway URL* zie je je eigen gateway. In de check wil je overal *Reachable* op *true* zien.

Daarna de proxy instellingen van Windows:

```powershell
Get-WinInetProxyConfiguration | Format-List ConnectionURI, @{Label="BypassList"; Expression={$_.BypassList -join ","}}
Get-WinHttpProxyConfiguration | Format-List ConnectionURI, @{Label="BypassList"; Expression={$_.BypassList -join ","}}
```

![PowerShell uitvoer: HTTP loopt via de enterprise proxy en HTTPS via localhost:40343](/Images/arcgateway-azurelocal/verify-windows-proxy-configuration.png)

In dit voorbeeld zie je mooi hoe het verkeer zich splitst. HTTP gaat nog naar de enterprise proxy op poort 8080, HTTPS gaat naar de Arc proxy.

En als laatste de resource bridge:

```powershell
Get-ARBProxyConfiguration
```

![PowerShell uitvoer van Get-ARBProxyConfiguration met het cluster IP op poort 40343](/Images/arcgateway-azurelocal/verify-azure-arc-resource-bridge-proxy.png)

Hier hoort bij HTTPS het cluster IP te staan op poort 40343, en niet localhost.

## Vergeet je AKS clusters niet:

Bestaande AKS clusters krijgen de nieuwe proxy instellingen **niet** automatisch. De job kan dus helemaal groen zijn terwijl je clusters nog de oude route gebruiken. Haal je daarna de oude firewall regels weg, dan kunnen bijvoorbeeld image pulls stilvallen.

Microsoft raadt aan om de clusters te verwijderen en opnieuw aan te maken. Kan dat niet, dan is er een workaround waarbij je de node pool opschaalt, de oude nodes markeert voor verwijdering en weer terugschaalt. Die werkt alleen de worker nodes bij: de control plane houdt de oude proxy configuratie. Test dit dus eerst buiten productie.

Nog iets om mee te wegen: de Arc gateway voor AKS op Azure Local is zelf ook nog preview. Voor de infrastructuur en voor Azure Local VM's is de gateway wel GA, alleen het achteraf aanzetten niet.

## De allowlist opruimen:

Hier doe je het uiteindelijk voor, maar doe het rustig aan. Deze adressen moeten sowieso open blijven:

| Endpoint | Doel |
| --- | --- |
| `<gateway-id>.gw.arc.azure.com` | Je eigen gateway URL |
| `management.azure.com` | Azure Resource Manager |
| `login.microsoftonline.com` en `<regio>.login.microsoft.com` | Microsoft Entra ID |
| `gbl.his.arc.azure.com` en `<regio>.his.arc.azure.com` | Azure Arc |
| `<regio>.obo.arc.azure.com:8084` | Alleen voor bepaalde AKS extensies |
| `aka.ms` en `azurestackreleases.download.prss.microsoft.com` | Downloads en updates |
| `<keyvault>.vault.azure.net` | De Key Vault van je instance |
| `<storageaccount>.blob.core.windows.net` | Cloud witness |
| CRL en OCSP adressen | Certificaatcontrole, via HTTP |

De portal heeft het over "only 7 endpoints required", maar voor Azure Local is de lijst dus langer. Neem dat mee in het gesprek met je netwerkteam.

Zo pak je het opruimen aan:

1. Bewaar een kopie van de huidige allowlist.
2. Laat de regels staan voor alles op een bypass list en voor AKS clusters die nog de oude route gebruiken.
3. Haal de rest in stappen weg, één categorie tegelijk.
4. Wacht 24 tot 48 uur tussen de stappen.
5. Draai na elke stap `azcmagent check` en bekijk de status van je extensies.
6. Wordt er iets unhealthy? Zet dan direct de laatst verwijderde regels terug.

## Uitzonderingen met gatewayBypass:

Wil je bepaald verkeer juist niet door de gateway sturen? Daarvoor is er `gatewayBypass`, ook preview en vanaf 2610. Deze instelling staat op de gateway resource in Azure, niet op de machines. Je bekijkt hem zo:

```powershell
$gateway = Invoke-AzRestMethod -ResourceGroupName "rg-azl-prd-weu-01" `
    -Name "arcgw-azl-prd-weu-01" `
    -ResourceProviderName "Microsoft.HybridCompute" `
    -ResourceType "gateways" `
    -ApiVersion "2026-06-04-preview" `
    -Method GET

($gateway.Content | ConvertFrom-Json).properties.gatewayBypass
```

Drie dingen om te onthouden. De lijst geldt voor **alles** wat aan die gateway hangt, dus ook voor je andere Arc servers. Wildcards werken niet, je geeft exacte FQDN's op. En bij een wijziging vervang je de hele lijst, dus neem de bestaande waarden altijd mee.

## Valkuilen:

**Denken dat je terug kunt.** In deze preview kun je de gateway niet uitschakelen. Een rollback van je firewall regels kan wel, een rollback van de gateway zelf niet.

**Group Policy.** Zet een GPO de WinINet of WinHTTP instellingen terug, dan mislukt de job. Pauzeer die policy voordat je het opnieuw probeert.

**TLS inspectie.** Net als bij gewone Arc servers werkt de gateway niet met een proxy die TLS openbreekt. Regel de uitzondering vooraf.

**Geen onderhoudsvenster plannen.** De documentatie van deze functie zegt niets over reboots of downtime. Dat is iets anders dan de belofte dat het er niet is, dus plan gewoon een venster.

## Conclusie:

Voor mij is dit het ontbrekende puzzelstuk van de Arc gateway. Juist bestaande omgevingen hebben de langste allowlists, en juist die vielen buiten de boot.

Toch zou ik het nu nog niet op een productie instance aanzetten. Het is preview en er is geen weg terug, en die combinatie past slecht bij een platform waar je workloads op draaien. Heb je een test of lab omgeving, begin dan daar.

Mijn advies:

1. Werk je instance bij naar 2610 of hoger, dat moet toch.
2. Controleer of je een gateway hebt in de juiste subscription.
3. Breng je AKS clusters en bypass lists in kaart.
4. Test het in een lab en wacht voor productie op GA.

Rol je een nieuwe Azure Local uit? Zet de gateway dan meteen bij de deployment aan. Dat is GA en scheelt je dit hele traject.
