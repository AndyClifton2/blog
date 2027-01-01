---
title: "Arc gateway on an existing Azure Local: now you can"
date: 2027-01-01
author: Andy Clifton
tags: [Azure, Azure Arc, Azure Local, Hybrid cloud, Networking]
thumbnail: "/Images/arcgateway-azurelocal/hero.svg"
description: "Since Azure Local 2610 you can also enable the Azure Arc gateway on an instance that is already running (preview). How it works, how to verify it, what to do about AKS and why you should think it through first: you can't turn it off."
---

# Arc gateway on an existing Azure Local: now you can

## Why I'm coming back to this:

In September I wrote about the [Azure Arc gateway](/en/blog/azure-arc-gateway/), and it had an annoying limitation. For Azure Local, the gateway could only be enabled during a new deployment. If you already had an instance running you were out of luck: redeploy, or live with the long allowlist.

That limitation is gone. Since Azure Local 2610, whose first build became available on 22 October 2026, you can enable the gateway afterwards as well. It is still in preview and there is a catch: **you can't turn it off again**. In this blog I explain how it works, what to arrange beforehand and where it can go wrong. I'm basing this on Microsoft's documentation.

## What exactly changes:

When you enable the gateway, Azure starts a job that converts the whole instance. That job does the following:

* It associates every machine and the Azure Arc resource bridge with the gateway.
* It configures the Connected Machine agent, so HTTPS traffic goes through the local Arc proxy on `localhost:40343`.
* It sets the cluster IP as the proxy for the resource bridge.
* It updates WinINet, WinHTTP and the lifecycle configuration of the instance.
* It validates that the HTTPS tunnel works.

With individual Arc servers you only connect the agent. Here the whole platform comes along, which explains why this took longer to arrive.

Not everything goes through the tunnel. HTTP traffic is not supported and keeps its own route. HTTPS to an address the gateway doesn't allow falls back to your enterprise proxy or firewall.

## What to arrange beforehand:

| Item | Requirement |
| --- | --- |
| Version | Solution version 2610 or later |
| Health | All machines *Connected*, resource bridge *Running*, instance healthy |
| Gateway | Already exists, in the same tenant and the same subscription as the instance |
| Firewall | Outbound TCP 443 from every machine to `<gateway-id>.gw.arc.azure.com` |
| TLS inspection | Disabled for the gateway URL |
| Administration | Current bypass lists, `gatewayBypass` values and AKS proxy settings recorded |

Pay particular attention to the subscription. If your gateway sits centrally in a connectivity subscription and Azure Local has its own subscription, the gateway won't show up in the list. You then need a gateway in the Azure Local subscription.

If you don't have a gateway yet, create one in the portal or with the Azure CLI.

### Using the portal

1. In the Azure portal, go to **Azure Arc** and open *Additional setup* > **Azure Arc gateway** in the menu.
2. Click **Create**.

![The Azure Arc gateway overview in the portal with the Create button at the top left](/Images/arcgateway-azurelocal/portal-create-gateway-start.png)

3. Under *Subscription*, choose the subscription your Azure Local instance is in and select a resource group.
4. Enter a name, for example `arcgw-azl-prd-weu-01`, and choose the location.

![The Basics tab with the Subscription, Resource group, Name and Location fields](/Images/arcgateway-azurelocal/portal-create-gateway-basics.png)

Note the text above the fields. It says the gateway doesn't need to be in the same subscription as your Arc resources. That is true for regular Arc servers, but for Azure Local it does have to be the same subscription.

5. Add your tags on the *Tags* tab if you use them.
6. Check everything under *Review + create* and click **Create**.

![The Review + create tab with the summary and the Create button](/Images/arcgateway-azurelocal/portal-create-gateway-review.png)

At the bottom you'll also see *Download a template for automation*. Handy if you want to roll out the gateway with Infrastructure as Code later.

### Using the Azure CLI

```bash
az extension add -n arcgateway

az arcgateway create --name arcgw-azl-prd-weu-01 \
    --resource-group rg-azl-prd-weu-01 \
    --location westeurope
```

Creating the gateway takes about ten minutes, but it can run up to two hours. So don't leave it until the start of your maintenance window.

## Hands on: enabling the gateway

### Step 1: open the configuration

In the Azure portal, go to your Azure Local resource and open *Overview*. Under **Networking** you'll see *Arc Gateway (preview)* with the status *Not configured*. Click **Configure**.

![The Azure Local Overview page with the Arc gateway shown as Not configured under Networking](/Images/arcgateway-azurelocal/cluster-overview-arc-gateway-not-configured.png)

### Step 2: choose your gateway

Select the existing gateway and click **Configure**. This is the point of no return.

![The Configure Arc gateway pane where you select an existing gateway](/Images/arcgateway-azurelocal/select-arc-gateway-resource.png)

### Step 3: wait and don't touch anything

You can follow the progress under *Jobs (preview)*. The agents take about fifteen minutes, and for an instance with multiple machines Microsoft says to allow 30 to 60 minutes. Don't change anything in your firewall or proxy during that time. If you remove endpoints while the job is running, it can fail and leave your instance partially configured.

![The completed job with every step on Success and a message at the top saying you still need to update the AKS clusters](/Images/arcgateway-azurelocal/arc-gateway-enablement-job-completed.png)

See that blue bar at the top? It says you still need to update the proxy configuration of your AKS clusters. Don't skip over it, I'll get to that in a moment.

## Checking that it works:

A green job is a good start, but check the machines themselves as well. Run this on every node in an elevated PowerShell session:

```powershell
azcmagent show
azcmagent check
```

*Agent Status* should be *Connected*, *Using HTTPS Proxy* should be `http://localhost:40343` and *Gateway URL* should show your own gateway. In the check you want to see *Reachable* as *true* everywhere.

Next, the Windows proxy settings:

```powershell
Get-WinInetProxyConfiguration | Format-List ConnectionURI, @{Label="BypassList"; Expression={$_.BypassList -join ","}}
Get-WinHttpProxyConfiguration | Format-List ConnectionURI, @{Label="BypassList"; Expression={$_.BypassList -join ","}}
```

![PowerShell output: HTTP goes through the enterprise proxy and HTTPS through localhost:40343](/Images/arcgateway-azurelocal/verify-windows-proxy-configuration.png)

This example shows nicely how the traffic splits. HTTP still goes to the enterprise proxy on port 8080, HTTPS goes to the Arc proxy.

And finally the resource bridge:

```powershell
Get-ARBProxyConfiguration
```

![PowerShell output of Get-ARBProxyConfiguration with the cluster IP on port 40343](/Images/arcgateway-azurelocal/verify-azure-arc-resource-bridge-proxy.png)

Here HTTPS should show the cluster IP on port 40343, not localhost.

## Don't forget your AKS clusters:

Existing AKS clusters do **not** receive the new proxy settings automatically. So the job can be completely green while your clusters still use the old route. If you then remove the old firewall rules, image pulls for example can stop working.

Microsoft recommends deleting and recreating the clusters. If that isn't possible, there is a workaround in which you scale up the node pool, mark the old nodes for deletion and scale back down. It only updates the worker nodes: the control plane keeps the old proxy configuration. So test this outside production first.

One more thing to consider: the Arc gateway for AKS on Azure Local is itself still in preview. For the infrastructure and for Azure Local VMs the gateway is GA; only enabling it afterwards is not.

## Cleaning up the allowlist:

This is what you're doing it for in the end, but take it slowly. These addresses have to stay open in any case:

| Endpoint | Purpose |
| --- | --- |
| `<gateway-id>.gw.arc.azure.com` | Your own gateway URL |
| `management.azure.com` | Azure Resource Manager |
| `login.microsoftonline.com` and `<region>.login.microsoft.com` | Microsoft Entra ID |
| `gbl.his.arc.azure.com` and `<region>.his.arc.azure.com` | Azure Arc |
| `<region>.obo.arc.azure.com:8084` | Only for certain AKS extensions |
| `aka.ms` and `azurestackreleases.download.prss.microsoft.com` | Downloads and updates |
| `<keyvault>.vault.azure.net` | Your instance's Key Vault |
| `<storageaccount>.blob.core.windows.net` | Cloud witness |
| CRL and OCSP addresses | Certificate validation, over HTTP |

The portal says "only 7 endpoints required", but for Azure Local the list is longer. Bring that up in the conversation with your network team.

This is how to approach the cleanup:

1. Save a copy of the current allowlist.
2. Keep the rules for everything on a bypass list and for AKS clusters still using the old route.
3. Remove the rest in stages, one category at a time.
4. Wait 24 to 48 hours between stages.
5. After each stage, run `azcmagent check` and review the status of your extensions.
6. Does something become unhealthy? Restore the most recently removed rules immediately.

## Exceptions with gatewayBypass:

Do you want to keep certain traffic out of the gateway? That's what `gatewayBypass` is for, also in preview and available from 2610. This setting lives on the gateway resource in Azure, not on the machines. You view it like this:

```powershell
$gateway = Invoke-AzRestMethod -ResourceGroupName "rg-azl-prd-weu-01" `
    -Name "arcgw-azl-prd-weu-01" `
    -ResourceProviderName "Microsoft.HybridCompute" `
    -ResourceType "gateways" `
    -ApiVersion "2026-06-04-preview" `
    -Method GET

($gateway.Content | ConvertFrom-Json).properties.gatewayBypass
```

Three things to remember. The list applies to **everything** attached to that gateway, so to your other Arc servers too. Wildcards don't work, you specify exact FQDNs. And a change replaces the entire list, so always include the existing values.

## Pitfalls:

**Thinking you can go back.** In this preview you can't disable the gateway. You can roll back your firewall rules, but not the gateway itself.

**Group Policy.** If a GPO resets the WinINet or WinHTTP settings, the job fails. Pause that policy before you try again.

**TLS inspection.** Just as with regular Arc servers, the gateway doesn't work with a proxy that breaks open TLS. Arrange the exception beforehand.

**Not planning a maintenance window.** The documentation for this feature says nothing about reboots or downtime. That is not the same as a promise that there won't be any, so just plan a window.

## Conclusion:

For me this is the missing piece of the Arc gateway puzzle. Existing environments have the longest allowlists, and those were exactly the ones left out.

Still, I wouldn't enable it on a production instance yet. It is in preview and there is no way back, and that combination is a poor fit for a platform your workloads run on. If you have a test or lab environment, start there.

My advice:

1. Update your instance to 2610 or later, you need to anyway.
2. Check whether you have a gateway in the right subscription.
3. Map out your AKS clusters and bypass lists.
4. Test it in a lab and wait for GA before production.

Rolling out a new Azure Local? Then enable the gateway right at deployment. That is GA and saves you this whole process.
