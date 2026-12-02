---
title: "How to set up an MCP for Copilot on Azure"
type: "FAQ"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dYLB0A2"
keywords: ""
---

# How to set up an MCP for Copilot on Azure

> Step by step: host MCP Data1 in Azure Container Apps for a Microsoft 365 Copilot agent (Track C, Step C2).

*FAQ · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dYLB0A2)*

---

**Question:** How do I set up an MCP for Copilot on Azure?

**Answer:** Run MCP Data1 in Azure Container Apps, so Copilot Studio can reach it from Microsoft's cloud. This is Step C2 of Track C in the MCP Data1 Admin Guide. About 20 minutes, all in your browser.

**You need**

- The MCP Data1 zip (1.3.3 or later) from the Feature Hub. Keep it zipped.
- An Azure user who can create resources, on a **Pay-As-You-Go or enterprise** subscription. A free trial will not work: upgrade it first (your credit is kept).
- Your Salesforce **My Domain** address. To find it in Salesforce: gear icon → **Setup** → Quick Find **My Domain**, then copy the address next to **Current My Domain URL** (for example `acme.my.salesforce.com`). You paste it when a command asks for it.

![Salesforce Setup, My Domain page, with the Current My Domain URL highlighted](https://klient.com/wp-content/uploads/2026/10/salesforce-my-domain-current-url.png)

Nothing to install: every command runs in **Cloud Shell**, the terminal built into the Azure portal. Copy each line with its copy button, paste it, press Enter, and wait for it to finish before the next one. Lines that start with `WARNING` or a notice are normal progress messages; stop only at a line that starts with `ERROR`.

**Steps**

1.

**Open Cloud Shell and upload the zip**

In the Azure portal (`portal.azure.com`), click the **Cloud Shell** icon (**>_**) in the top bar and choose **Bash**. The first time, keep **No storage account required**, pick your **Subscription** and click **Apply**.

In the Cloud Shell toolbar, click **Manage files → Upload** and pick the MCP Data1 zip. Then run:

`unzip -o "$(ls -t mcp-data1-v*.zip | head -1)" -d mcp-data1 && cd mcp-data1`

2.

**Set your values**

The first line asks for your My Domain address: paste it and press Enter. The other five lines need no changes.

`read -p "Paste your My Domain URL: " MYDOMAIN; MYDOMAIN=${MYDOMAIN%% *}; MYDOMAIN=https://${MYDOMAIN#https://}; MYDOMAIN=${MYDOMAIN%/}; echo "Using $MYDOMAIN"`

`REGION=canadacentral`

`RG=klient-mcp`

`ENV=klient-mcp-env`

`REG=klientmcp$(az account show --query id -o tsv | tr -d '-' | cut -c1-12)`

`TAG=$(date +%Y%m%d%H%M)`

If Cloud Shell closes or restarts, reopen it, run `cd mcp-data1` (upload and unzip again if the folder is gone), and paste these six lines again.

3.

**Prepare the subscription**

`az extension add --name containerapp --upgrade`

`az provider register --namespace Microsoft.App`

`az provider register --namespace Microsoft.OperationalInsights`

`az provider register --namespace Microsoft.ContainerRegistry`

Then run this until it shows `Registered` (about a minute):

`az provider show --namespace Microsoft.App --query registrationState -o tsv`

4.

**Create the resources**

`az group create --name $RG --location $REGION`

`az acr create --resource-group $RG --name $REG --sku Basic`

`az containerapp env create --name $ENV --resource-group $RG --location $REGION`

5.

**Build the server** (about 3 minutes)

`az acr build --registry $REG --image klient-mcp-data1:$TAG .`

If you get `TasksOperationsNotAllowed`, the subscription is still a free trial.

6.

**Start the server**

`az containerapp create --name klient-mcp-data1 --resource-group $RG --environment $ENV --image $REG.azurecr.io/klient-mcp-data1:$TAG --registry-server $REG.azurecr.io --registry-identity system --ingress external --target-port 8787 --max-replicas 1 --env-vars KLIENT_MCP_MODE=hosted KLIENT_MCP_AUTH=direct KLIENT_MCP_HTTP_PORT=8787 KLIENT_MCP_TOKEN_RELAY=1 KLIENT_MCP_SF_INSTANCE_URL=$MYDOMAIN`

`KLIENT_MCP_TOKEN_RELAY=1` lets Copilot renew each person's Salesforce sign-in: Copilot sends its token requests to this server, which passes them to your Salesforce unchanged and adds how long the token lasts. Nothing is stored. Do not set `KLIENT_MCP_PUBLIC_URL`: it turns on the Claude sign-in (Track B), and Copilot Studio then cannot list the tools.

7.

**Check it and print your values**

Wait one minute for the server to start, then run:

`FQDN=$(az containerapp show --name klient-mcp-data1 --resource-group $RG --query properties.configuration.ingress.fqdn -o tsv)`

`curl -s -i -X POST -H 'Content-Type: application/json' -d '{}' https://$FQDN/mcp | head -1`

It must show `400 Bad Request`: the server is running and refusing an empty request. `504 Gateway Timeout` means it is still starting: wait a minute and run the line again.

`echo "Server URL: https://$FQDN/mcp"; echo "Authorization URL: $MYDOMAIN/services/oauth2/authorize"; echo "Token URL: https://$FQDN/token"`

It prints three lines: **Server URL**, **Authorization URL** and **Token URL**. Keep them.

8.

**Finish in Copilot Studio and Salesforce**

Continue with the MCP Data1 Admin Guide, **Track C, Steps C3 to C6**, using the three values from step 7.

**To upgrade later**

Open Cloud Shell, upload the new zip, and run:

`rm -rf mcp-data1 && unzip -o "$(ls -t mcp-data1-v*.zip | head -1)" -d mcp-data1 && cd mcp-data1`

Paste the six lines from step 2 again (give your My Domain address when asked), then:

`az acr build --registry $REG --image klient-mcp-data1:$TAG .`

`az containerapp update --name klient-mcp-data1 --resource-group $RG --image $REG.azurecr.io/klient-mcp-data1:$TAG`

Upgrading from 1.3.2 or earlier? Also run this line, then change the tool's Token URL as **To upgrade Track C** in the MCP Data1 Admin Guide describes:

`az containerapp update --name klient-mcp-data1 --resource-group $RG --set-env-vars KLIENT_MCP_TOKEN_RELAY=1`

The server keeps its address.

**Troubleshooting**

| Symptom | Fix |
| --- | --- |
| `az acr build` fails with `TasksOperationsNotAllowed` | The subscription is a free trial. Upgrade it to Pay-As-You-Go; the credit is kept. |
| `--environment is required`, or the image pull fails with `UNAUTHORIZED` | Use the step 6 line exactly: it passes `--environment` and `--registry-server … --registry-identity system`. |
| `504 Gateway Timeout` on the check | The server is still starting. Wait a minute and run the check again. |
| Copilot Studio cannot reach the server | The Server URL must be public HTTPS ending in `/mcp`, with external ingress and target port 8787 (step 6). |

Using your own Windows machine instead? See [How to set up an MCP for Copilot on Cloudflare Tunnel](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dYMn0AM).
