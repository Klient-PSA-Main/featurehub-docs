---
title: "How to set up an MCP on Google Cloud Run"
type: "FAQ"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cbJV0AY"
keywords: ""
---

# How to set up an MCP on Google Cloud Run

> Step by step: host MCP Data1 on Google Cloud Run and add it to Claude as one connector for your whole organization.

*FAQ · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cbJV0AY)*

---

## Question

How do I set up an MCP on Google Cloud Run?

## Answer

Host MCP Data1 on Google Cloud Run, then add it to Claude as one connector for your whole organization. About 20 minutes, all in your browser.

**You need**

- The MCP Data1 zip (1.3.0 or later) from the Feature Hub. Keep it zipped.
- A Google Cloud user who can create a project and link billing.
- Your Salesforce **My Domain** address. To find it in Salesforce: gear icon → **Setup** → Quick Find **My Domain**, then copy the address next to **Current My Domain URL** (for example `acme.my.salesforce.com`). You paste it when a command asks for it.

![Salesforce Setup, My Domain page, with the Current My Domain URL highlighted](https://klient.com/wp-content/uploads/2026/10/salesforce-my-domain-current-url.png)

Nothing to install: every command runs in **Cloud Shell**, the terminal built into the Google Cloud console. Copy each line with its copy button, paste it, press Enter, and wait for it to finish before the next one. When a line asks for a value, paste it and press Enter. Lines that start with `WARNING` or a notice are normal progress messages; stop only at a line that starts with `ERROR`.

**Steps**

1.

**Open Cloud Shell and upload the zip**

In the Google Cloud console (`console.cloud.google.com`), click the **Activate Cloud Shell** icon (**>_**) at the top right.

In the Cloud Shell toolbar, click **⋮ (More) → Upload** and pick the MCP Data1 zip. Then run:

`unzip -o "$(ls -t mcp-data1-v*.zip | head -1)" -d mcp-data1 && cd mcp-data1`

2.

**Set your values**

The first two lines ask for your My Domain address and a project name: paste or type each and press Enter. The last two lines need no changes.

`read -p "Paste your My Domain URL: " MYDOMAIN; MYDOMAIN=${MYDOMAIN%% *}; MYDOMAIN=https://${MYDOMAIN#https://}; MYDOMAIN=${MYDOMAIN%/}; echo "Using $MYDOMAIN"`

`read -p "Name your project (lowercase letters, digits and dashes, for example klient-mcp-acme): " PROJECT`

`REGION=northamerica-northeast1`

`BILLING=$(gcloud billing accounts list --format='value(name)' --limit=1)`

If you have several billing accounts, see them with `gcloud billing accounts list` and set `BILLING=` to the one to use. If Cloud Shell closes, reopen it, run `cd mcp-data1`, and paste these lines again.

3.

**Create the project**

`gcloud projects create $PROJECT --name="Klient MCP"`

`gcloud billing projects link $PROJECT --billing-account=$BILLING`

`gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com --project=$PROJECT`

`gcloud artifacts repositories create cloud-run-source-deploy --repository-format=docker --location=$REGION --project=$PROJECT`

The first command may print a notice that the project lacks an `environment` tag. It is only a notice: carry on. If it says the project ID is taken, paste the project line from step 2 again, give another name, then rerun this step. If you get `PERMISSION_DENIED`, wait one minute and run the same command again. It can take two or three tries on a new project.

4.

**Start the server** (about 3 minutes)

`gcloud run deploy klient-mcp-data1 --source . --project $PROJECT --region $REGION --port 8787 --max-instances 1 --allow-unauthenticated --set-env-vars KLIENT_MCP_SF_INSTANCE_URL=$MYDOMAIN`

5.

**Turn on Claude sign-in**

`URL=$(gcloud run services describe klient-mcp-data1 --project $PROJECT --region $REGION --format='value(status.url)')`

`gcloud run services update klient-mcp-data1 --project $PROJECT --region $REGION --update-env-vars KLIENT_MCP_PUBLIC_URL=$URL`

`echo "Connector URL: $URL/mcp"`

Copy the connector URL this line prints. You need it in Claude. Do not use the **Service URL** the earlier commands printed: it is a second address that does not work in Claude.

6.

**Check it**

`curl -s $URL/.well-known/oauth-protected-resource`

It must show your My Domain URL.

`curl -s -i -X POST -H 'Content-Type: application/json' -d '{}' $URL/mcp | head -1`

It must show `401 Unauthorized`.

7.

**Finish in Salesforce and Claude**

Continue with the MCP Data1 Admin Guide, **Track B, Steps B3 to B5**, using the connector URL from step 5.

**To upgrade later**

Open Cloud Shell, upload the new zip, and run:

`rm -rf mcp-data1 && unzip -o "$(ls -t mcp-data1-v*.zip | head -1)" -d mcp-data1 && cd mcp-data1`

Paste the four lines from step 2 again. When asked for the project name, type the **same name** you chose the first time. Then:

`gcloud run deploy klient-mcp-data1 --source . --project $PROJECT --region $REGION`

Do not add `--set-env-vars`: it would erase the setting from step 5.

Using Azure instead? See [How to set up an MCP on Azure](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000chiH0AQ).

**Question:** How do I set up an MCP on Google Cloud Run?

**Answer:** Host MCP Data1 on Google Cloud Run, then add it to Claude as one connector for your whole organization. About 20 minutes, all in your browser.

**You need**

- The MCP Data1 zip (1.3.0 or later) from the Feature Hub. Keep it zipped.
- A Google Cloud user who can create a project and link billing.
- Your Salesforce **My Domain** address. To find it in Salesforce: gear icon → **Setup** → Quick Find **My Domain**, then copy the address next to **Current My Domain URL** (for example `acme.my.salesforce.com`). You paste it when a command asks for it.

![Salesforce Setup, My Domain page, with the Current My Domain URL highlighted](https://klient.com/wp-content/uploads/2026/10/salesforce-my-domain-current-url.png)

Nothing to install: every command runs in **Cloud Shell**, the terminal built into the Google Cloud console. Copy each line with its copy button, paste it, press Enter, and wait for it to finish before the next one. When a line asks for a value, paste it and press Enter. Lines that start with `WARNING` or a notice are normal progress messages; stop only at a line that starts with `ERROR`.

**Steps**

1.

**Open Cloud Shell and upload the zip**

In the Google Cloud console (`console.cloud.google.com`), click the **Activate Cloud Shell** icon (**>_**) at the top right.

In the Cloud Shell toolbar, click **⋮ (More) → Upload** and pick the MCP Data1 zip. Then run:

`unzip -o "$(ls -t mcp-data1-v*.zip | head -1)" -d mcp-data1 && cd mcp-data1`

2.

**Set your values**

The first two lines ask for your My Domain address and a project name: paste or type each and press Enter. The last two lines need no changes.

`read -p "Paste your My Domain URL: " MYDOMAIN; MYDOMAIN=${MYDOMAIN%% *}; MYDOMAIN=https://${MYDOMAIN#https://}; MYDOMAIN=${MYDOMAIN%/}; echo "Using $MYDOMAIN"`

`read -p "Name your project (lowercase letters, digits and dashes, for example klient-mcp-acme): " PROJECT`

`REGION=northamerica-northeast1`

`BILLING=$(gcloud billing accounts list --format='value(name)' --limit=1)`

If you have several billing accounts, see them with `gcloud billing accounts list` and set `BILLING=` to the one to use. If Cloud Shell closes, reopen it, run `cd mcp-data1`, and paste these lines again.

3.

**Create the project**

`gcloud projects create $PROJECT --name="Klient MCP"`

`gcloud billing projects link $PROJECT --billing-account=$BILLING`

`gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com --project=$PROJECT`

`gcloud artifacts repositories create cloud-run-source-deploy --repository-format=docker --location=$REGION --project=$PROJECT`

The first command may print a notice that the project lacks an `environment` tag. It is only a notice: carry on. If it says the project ID is taken, paste the project line from step 2 again, give another name, then rerun this step. If you get `PERMISSION_DENIED`, wait one minute and run the same command again. It can take two or three tries on a new project.

4.

**Start the server** (about 3 minutes)

`gcloud run deploy klient-mcp-data1 --source . --project $PROJECT --region $REGION --port 8787 --max-instances 1 --allow-unauthenticated --set-env-vars KLIENT_MCP_SF_INSTANCE_URL=$MYDOMAIN`

5.

**Turn on Claude sign-in**

`URL=$(gcloud run services describe klient-mcp-data1 --project $PROJECT --region $REGION --format='value(status.url)')`

`gcloud run services update klient-mcp-data1 --project $PROJECT --region $REGION --update-env-vars KLIENT_MCP_PUBLIC_URL=$URL`

`echo "Connector URL: $URL/mcp"`

Copy the connector URL this line prints. You need it in Claude. Do not use the **Service URL** the earlier commands printed: it is a second address that does not work in Claude.

6.

**Check it**

`curl -s $URL/.well-known/oauth-protected-resource`

It must show your connector URL, ending in `/mcp`.

`curl -s -i -X POST -H 'Content-Type: application/json' -d '{}' $URL/mcp | head -1`

It must show `401 Unauthorized`.

7.

**Finish in Salesforce and Claude**

Continue with the MCP Data1 Admin Guide, **Track B, Steps B3 to B5**, using the connector URL from step 5.

**To upgrade later**

Open Cloud Shell, upload the new zip, and run:

`rm -rf mcp-data1 && unzip -o "$(ls -t mcp-data1-v*.zip | head -1)" -d mcp-data1 && cd mcp-data1`

Paste the four lines from step 2 again. When asked for the project name, type the **same name** you chose the first time. Then:

`gcloud run deploy klient-mcp-data1 --source . --project $PROJECT --region $REGION`

Do not add `--set-env-vars`: it would erase the setting from step 5.

Using Azure instead? See [How to set up an MCP on Azure](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000chiH0AQ).
