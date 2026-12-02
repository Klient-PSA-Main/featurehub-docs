---
title: "How to set up an MCP on Azure"
type: "FAQ"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-11-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000chiH0AQ"
keywords: "MCP to Claude failure, unable to finalize the connection, page can't be found, 404, services/oauth2/authorize, Azure, Claude connector, My Domain"
---

# How to set up an MCP on Azure

> Step by step: host MCP Data1 in Azure Container Apps and add it to Claude as one connector for your whole organization.

*FAQ · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000chiH0AQ)*

---

## Question

How do I set up an MCP on Azure?

## Answer

Host MCP Data1 in Azure Container Apps, then add it to Claude as one connector for your whole organization. About 20 minutes, all in your browser.

**You need**

- The MCP Data1 zip (1.3.0 or later) from the Feature Hub. Keep it zipped.
- An Azure user who can create resources, on a **Pay-As-You-Go or enterprise** subscription. A free trial will not work: upgrade it first (your credit is kept).
- Your Salesforce **My Domain** address. To find it in Salesforce: gear icon → **Setup** → Quick Find **My Domain**, then copy the address next to **Current My Domain URL** (for example `acme.my.salesforce.com`). You paste it when a command asks for it.

![Salesforce Setup, My Domain page, with the Current My Domain URL highlighted](https://klient.com/wp-content/uploads/2026/10/salesforce-my-domain-current-url.png)

Nothing to install: every command runs in **Cloud Shell**, the terminal built into the Azure portal. Copy each line with its copy button, paste it, press Enter, and wait for it to finish before the next one. When a line asks for a value, paste it and press Enter. Lines that start with `WARNING` or a notice are normal progress messages; stop only at a line that starts with `ERROR`.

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

Check that the line it prints reads `Using https://yourdomain.my.salesforce.com`. If it reads `Using https:/`, run the lines again and paste your address.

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

`az containerapp create --name klient-mcp-data1 --resource-group $RG --environment $ENV --image $REG.azurecr.io/klient-mcp-data1:$TAG --registry-server $REG.azurecr.io --registry-identity system --ingress external --target-port 8787 --max-replicas 1 --env-vars KLIENT_MCP_MODE=hosted KLIENT_MCP_AUTH=direct KLIENT_MCP_HTTP_PORT=8787 KLIENT_MCP_SF_INSTANCE_URL=$MYDOMAIN`

7.

**Turn on Claude sign-in**

`FQDN=$(az containerapp show --name klient-mcp-data1 --resource-group $RG --query properties.configuration.ingress.fqdn -o tsv)`

`az containerapp update --name klient-mcp-data1 --resource-group $RG --set-env-vars KLIENT_MCP_PUBLIC_URL=https://$FQDN`

`echo "Connector URL: https://$FQDN/mcp"`

Copy the connector URL it prints. You need it in Claude.

8.

**Check it**

Wait one minute, then run:

`curl -s https://$FQDN/.well-known/oauth-protected-resource`

It must show your My Domain URL.

`curl -s -i -X POST https://$FQDN/mcp | head -1`

It must show `401 Unauthorized`.

`curl -s https://$FQDN/.well-known/oauth-authorization-server`

The `revocation_endpoint` must start with your My Domain address. If it reads `https:/services/oauth2/revoke`, the My Domain question was left empty: run

`az containerapp update --name klient-mcp-data1 --resource-group $RG --set-env-vars KLIENT_MCP_SF_INSTANCE_URL=https://yourdomain.my.salesforce.com`

and check again.

9.

**Finish in Salesforce and Claude**

Continue with the MCP Data1 Admin Guide, **Track B, Steps B3 to B5**, using the connector URL from step 7.

**To upgrade later**

Open Cloud Shell, upload the new zip, and run:

`rm -rf mcp-data1 && unzip -o "$(ls -t mcp-data1-v*.zip | head -1)" -d mcp-data1 && cd mcp-data1`

Paste the six lines from step 2 again (give your My Domain address when asked), then:

`az acr build --registry $REG --image klient-mcp-data1:$TAG .`

`az containerapp update --name klient-mcp-data1 --resource-group $RG --image $REG.azurecr.io/klient-mcp-data1:$TAG`

Your settings and Claude connector are kept.

Using Google Cloud instead? See [How to set up an MCP on Google Cloud Run](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cbJV0AY).

**Question:** How do I set up an MCP on Azure?

**Answer:** Host MCP Data1 in Azure Container Apps, then add it to Claude as one connector for your whole organization. About 20 minutes, all in your browser.

**You need**

- The MCP Data1 zip (1.3.0 or later) from the Feature Hub. Keep it zipped.
- An Azure user who can create resources, on a **Pay-As-You-Go or enterprise** subscription. A free trial will not work: upgrade it first (your credit is kept).
- Your Salesforce **My Domain** address. To find it in Salesforce: gear icon → **Setup** → Quick Find **My Domain**, then copy the address next to **Current My Domain URL** (for example `acme.my.salesforce.com`). You paste it when a command asks for it.

![Salesforce Setup, My Domain page, with the Current My Domain URL highlighted](https://klient.com/wp-content/uploads/2026/10/salesforce-my-domain-current-url.png)

Nothing to install: every command runs in **Cloud Shell**, the terminal built into the Azure portal. Copy each line with its copy button, paste it, press Enter, and wait for it to finish before the next one. When a line asks for a value, paste it and press Enter. Lines that start with `WARNING` or a notice are normal progress messages; stop only at a line that starts with `ERROR`.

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

Check that the line it prints reads `Using https://yourdomain.my.salesforce.com`. If it reads `Using https:/`, run the lines again and paste your address.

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

`az containerapp create --name klient-mcp-data1 --resource-group $RG --environment $ENV --image $REG.azurecr.io/klient-mcp-data1:$TAG --registry-server $REG.azurecr.io --registry-identity system --ingress external --target-port 8787 --max-replicas 1 --env-vars KLIENT_MCP_MODE=hosted KLIENT_MCP_AUTH=direct KLIENT_MCP_HTTP_PORT=8787 KLIENT_MCP_SF_INSTANCE_URL=$MYDOMAIN`

7.

**Turn on Claude sign-in**

`FQDN=$(az containerapp show --name klient-mcp-data1 --resource-group $RG --query properties.configuration.ingress.fqdn -o tsv)`

`az containerapp update --name klient-mcp-data1 --resource-group $RG --set-env-vars KLIENT_MCP_PUBLIC_URL=https://$FQDN`

`echo "Connector URL: https://$FQDN/mcp"`

Copy the connector URL it prints. You need it in Claude.

8.

**Check it**

Wait one minute, then run:

`curl -s https://$FQDN/.well-known/oauth-protected-resource`

It must show your connector URL, ending in `/mcp`.

`curl -s -i -X POST https://$FQDN/mcp | head -1`

It must show `401 Unauthorized`.

`curl -s https://$FQDN/.well-known/oauth-authorization-server`

The `revocation_endpoint` must start with your My Domain address. If it reads `https:/services/oauth2/revoke`, the My Domain question was left empty: run

`az containerapp update --name klient-mcp-data1 --resource-group $RG --set-env-vars KLIENT_MCP_SF_INSTANCE_URL=https://yourdomain.my.salesforce.com`

and check again.

9.

**Finish in Salesforce and Claude**

Continue with the MCP Data1 Admin Guide, **Track B, Steps B3 to B5**, using the connector URL from step 7.

**To upgrade later**

Open Cloud Shell, upload the new zip, and run:

`rm -rf mcp-data1 && unzip -o "$(ls -t mcp-data1-v*.zip | head -1)" -d mcp-data1 && cd mcp-data1`

Paste the six lines from step 2 again (give your My Domain address when asked), then:

`az acr build --registry $REG --image klient-mcp-data1:$TAG .`

`az containerapp update --name klient-mcp-data1 --resource-group $RG --image $REG.azurecr.io/klient-mcp-data1:$TAG`

Your settings and Claude connector are kept.

Using Google Cloud instead? See [How to set up an MCP on Google Cloud Run](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cbJV0AY).
