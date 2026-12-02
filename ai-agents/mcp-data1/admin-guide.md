---
title: "MCP Data1 - Admin Guide"
type: "Admin Guide"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-11-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS9VKAW"
keywords: "MCP for Salesforce PSA, MCP Data1, install MCP Data1, AI-assisted install, Klient PSA MCP server, Model Context Protocol Salesforce, page can't be found, 404, services/oauth2/authorize, Azure, Claude connector"
---

# MCP Data1 - Admin Guide

> Step-by-step setup for MCP Data1 in three tracks: A local install, B hosted as one Claude connector (Google Cloud or Azure), C hosted for Microsoft Copilot Studio.

*Admin Guide · [MCP Data1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS9VKAW)*

---

Admin Guide

# MCP Data1

Setup and troubleshooting for administrators. Choose one track and follow only that track.

### In This Guide

- [Track A — Local install (one person, one machine)](#track-a)
- [Track B — Hosted install for Claude (whole organization)](#track-b)
- [Track C — Hosted install for Microsoft 365 Copilot and Teams (whole team)](#track-c)
- [Security and scope](#security)

#### TRACK A — Local install

**One person, one machine.** Each user installs MCP Data1 and signs in once in the browser.

Works with: Claude, Cursor, VS Code and Visual Studio Copilot.

**Time:** 5 minutes for the admin once, then 10 minutes per person.

➜ Open [**Track A**](#track-a)

#### TRACK B — Hosted install for Claude

**Your whole organization, one connector.** You host MCP Data1 in your own cloud and a Claude Owner adds it once.

Works with: Claude Team or Enterprise — claude.ai, Claude Desktop and Claude Code.

**Time:** 30–45 minutes.

➜ Open [**Track B**](#track-b)

#### TRACK C — Hosted install for Microsoft 365 Copilot and Teams

**Your whole team, one shared agent.** You host MCP Data1 in Azure or behind Cloudflare Tunnel, and publish a Copilot Studio agent.

Works with: Microsoft 365 Copilot and Teams, through a Copilot Studio agent.

**Time:** about 1 hour.

➜ Open [**Track C**](#track-c)

In every track, each action runs under the person's own Salesforce login. There is no shared service account.

---

### TRACK A — Local install (one person, one machine)

▼

**You need**

- Node.js 18 or later on each computer. To check, run `node --version` in a terminal. If it is missing, install the LTS version from `nodejs.org`.
- The MCP Data1 zip from the Feature Hub (**My Products**).
- Your Salesforce **My Domain** address. To find it in Salesforce: gear icon → **Setup** → Quick Find **My Domain**, then copy the address next to **Current My Domain URL** (for example `acme.my.salesforce.com`). You paste it when a command asks for it. The admin sends it to users in Step A1.

![Salesforce Setup, My Domain page, with the Current My Domain URL highlighted](https://klient.com/wp-content/uploads/2026/10/salesforce-my-domain-current-url.png)

### Step A1 — Create the local sign-in app (Salesforce admin, once)

▼

**Why:** One app lets every user sign in to Salesforce from their own machine, as themselves.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**.
2. In **Quick Find** (top left), type **External Client App Manager** and open it.
3. Click **New External Client App**.
4. External Client App Name: `Klient MCP Local`. Contact Email: yours. Distribution State: leave it on **Local**.
5. Expand **API (Enable OAuth Settings)** and tick **Enable OAuth**. More fields appear.
6. Callback URL: paste this:

`http://localhost:1717/oauth/callback`

7. OAuth Scopes: under **Available OAuth Scopes**, click **Manage user data via APIs (api)**, then the right arrow ▸ to move it to **Selected OAuth Scopes**. Do the same for **Perform requests at any time (refresh_token, offline_access)**.
8. Flow Enablement: leave every box unticked.
9. Security: leave it as it is. Both **Require secret** boxes stay unticked; the PKCE box is ticked and locked.
10. Click **Create**.
11. The app opens on its **Policies** tab. Open the **Settings** tab, click **OAuth Settings** to expand it, then click **Consumer Key and Secret**. Salesforce may email you a verification code.
12. Copy the **Consumer Key** (it starts with `3MVG9`) and send it to your users with your My Domain address. The key is not a secret. This track does not use the Consumer Secret.

![Klient MCP Local app: Settings tab, OAuth Settings expanded, with the Consumer Key and Secret button highlighted](https://klient.com/wp-content/uploads/2026/10/mcp-data1-local-app-oauth-settings-scaled.png)

If a field is missing, save and reopen the app. Never delete or regenerate this app later: every user's sign-in would break. A new app can take about 5 minutes to accept sign-ins.

### Step A2 — Install the files (each user)

▼

**Why:** The server is one file that runs on the user's own machine.

**Where:** The user's own computer, in **File Explorer** (Windows) or **Finder** (macOS).

1. Open your user folder. Windows: in File Explorer, type `%USERPROFILE%` in the address bar and press Enter. macOS: in Finder, click **Go** → **Home**.
2. Create a folder named `klient-mcp` there.
3. Extract the MCP Data1 zip into that folder (Windows: right-click the zip → **Extract All** → **Browse** to `klient-mcp`). The file `mcp-data1.mjs` must sit directly in `klient-mcp`, not in a subfolder.

### Step A3 — Sign in once (each user)

▼

**Why:** Saves the user's own Salesforce sign-in on this machine, so no daily login is needed.

**Where:** The user's own computer, in a terminal: on Windows, open **PowerShell** from the Start menu; on macOS, open **Terminal**.

Have the Consumer Key and My Domain address from your admin ready. Copy each line with its copy button, paste it in the terminal, and press Enter. When a line asks for a value, paste it and press Enter.

#### Windows (PowerShell)

`cd $env:USERPROFILE\klient-mcp`

`$env:KLIENT_MCP_SF_CLIENT_ID = (Read-Host 'Paste the Consumer Key').Trim()`

`$u = (Read-Host 'Paste your My Domain URL').Trim().Split(' ')[0].TrimEnd('/'); if ($u -notlike 'https://*') { $u = "https://$u" }; $env:KLIENT_MCP_SF_LOGIN_URL = $u; "Using $u"`

`node mcp-data1.mjs login`

#### macOS / Linux

`cd ~/klient-mcp`

`printf "Paste the Consumer Key: "; read KLIENT_MCP_SF_CLIENT_ID; export KLIENT_MCP_SF_CLIENT_ID`

`printf "Paste your My Domain URL: "; read U; U=${U%% *}; U=https://${U#https://}; export KLIENT_MCP_SF_LOGIN_URL=${U%/}`

`node mcp-data1.mjs login`

Sign in in the browser that opens. The terminal then shows `Logged in as you@company.com`. Lines with `DeprecationWarning` before it are normal. Keep it open for Step A4. To switch users later, run the last line again.

### Step A4 — Connect your AI tool (each user)

▼

**Why:** Registers MCP Data1 with the AI tool so its Klient tools appear.

**Where:** The user's own computer, with the terminal from Step A3 still open.

**Claude Desktop** (Windows or macOS):

1. Quit Claude Desktop completely (on Windows, also from its icon next to the clock).
2. In the terminal from Step A3, paste this line and press Enter. It adds Klient MCP to Claude Desktop, keeps your other settings and saves a backup of the file:

`node -e "const fs=require('fs'),p=require('path');if(fs.existsSync('mcp-data1.mjs')===false)throw new Error('Run this in the klient-mcp folder');let f;if(process.platform==='win32'){const L=process.env.LOCALAPPDATA,c=[],add=(b,pre,...r)=>{if(fs.existsSync(b))for(const d of fs.readdirSync(b))if(d.startsWith(pre))c.push(p.join(b,d,...r))};add(p.join(L,'Claude-Data'),'claude_');add(p.join(L,'Packages'),'Claude_','LocalCache','Roaming','Claude');c.push(p.join(process.env.APPDATA,'Claude'));const e=c.map(d=>p.join(d,'claude_desktop_config.json')).filter(x=>fs.existsSync(x)).sort((a,b)=>fs.statSync(b).mtimeMs-fs.statSync(a).mtimeMs);f=e[0]||p.join(c.find(d=>fs.existsSync(d))||c[c.length-1],'claude_desktop_config.json')}else{f=p.join(require('os').homedir(),'Library','Application Support','Claude','claude_desktop_config.json')}let c={};if(fs.existsSync(f)){c=JSON.parse(fs.readFileSync(f,'utf8'));fs.copyFileSync(f,f+'.bak')}c.mcpServers=c.mcpServers||{};c.mcpServers['klient-mcp-data1']={command:'node',args:[p.resolve('mcp-data1.mjs')]};fs.mkdirSync(p.dirname(f),{recursive:true});fs.writeFileSync(f,JSON.stringify(c,null,2));console.log('Added Klient MCP to '+f)"`

3. It shows `Added Klient MCP to …`. Reopen Claude Desktop.

**Claude Code:**

1. In the terminal from Step A3, paste the line for your computer and press Enter. Windows:

`claude mcp add --scope user klient-mcp-data1 -- node "$env:USERPROFILE\klient-mcp\mcp-data1.mjs"`

2. macOS:

`claude mcp add --scope user klient-mcp-data1 -- node ~/klient-mcp/mcp-data1.mjs`

3. Restart Claude Code. If the `claude` command is not found (for example with only the VS Code extension), add the same entry under `"mcpServers"` in `.claude.json` in your user folder.

**Cursor, VS Code or Visual Studio:**

1. Open the configuration file. Cursor: `%USERPROFILE%\.cursor\mcp.json` (macOS: `~/.cursor/mcp.json`). VS Code: `.vscode/mcp.json` in your project folder. Visual Studio 2022: `%USERPROFILE%\.mcp.json`. Create the file if it is missing.
2. If the file is empty, paste the line for your tool and computer. If it already lists other servers, add only the `"klient-mcp-data1": { … }` part inside that list.

  - **Cursor, on Windows:**

`{ "mcpServers": { "klient-mcp-data1": { "command": "node", "args": ["C:\\Users\\YOURNAME\\klient-mcp\\mcp-data1.mjs"] } } }`

  - **Cursor, on macOS:**

`{ "mcpServers": { "klient-mcp-data1": { "command": "node", "args": ["/Users/YOURNAME/klient-mcp/mcp-data1.mjs"] } } }`

  - **VS Code or Visual Studio, on Windows:**

`{ "servers": { "klient-mcp-data1": { "type": "stdio", "command": "node", "args": ["C:\\Users\\YOURNAME\\klient-mcp\\mcp-data1.mjs"] } } }`

  - **VS Code, on macOS:**

`{ "servers": { "klient-mcp-data1": { "type": "stdio", "command": "node", "args": ["/Users/YOURNAME/klient-mcp/mcp-data1.mjs"] } } }`

3. Replace `YOURNAME` with your user name. On Windows, the terminal from Step A3 shows it: `PS C:\Users\YOURNAME\klient-mcp>`. On macOS, run `whoami`.
4. Save the file, then restart the tool.

### Step A5 — Verify (each user)

▼

**Why:** Confirms the user is connected as themselves before real work starts.

**Where:** The chat of the user's AI tool (in Cursor and VS Code, switch the chat to **Agent** mode).

1. In the AI tool's chat, ask *"run getCurrentUser"*. It must return the user's own name, resource and work schedule.
2. Use read-only questions only. A test write creates real data.

### Track A troubleshooting

| Symptom | Fix |
| --- | --- |
| `invalid_client` during sign-in | Untick both Require secret options on the app (Step A1). |
| `invalid_client_id` | The app was deleted or its key regenerated. Get the current Consumer Key and run login again. |
| `redirect_uri_mismatch` | The Callback URL must be exactly `http://localhost:1717/oauth/callback` (Step A1). |
| `invalid_scope`, or no refresh token | Add both scopes to the app (Step A1). |
| Users are blocked at sign-in although the app is correct | The app's Policies restrict it. Allow these users, or set Permitted Users to self-authorize. |
| The browser did not open | Copy the URL printed in the terminal into your browser. |
| Sign-in rejected, or the wrong org | Set `KLIENT_MCP_SF_LOGIN_URL` to your own My Domain and sign in again. |
| The tools do not appear | Check the full path in the configuration file, then fully restart the AI tool. |
| Permission errors | The user needs API Enabled, and the org needs the Klient PSA package. |

### TRACK B — Hosted install for Claude (whole organization)

▼

**You need**

- Claude **Team or Enterprise**, and a Claude **Owner** for Step B4.
- A cloud admin for Steps B1–B2 (Google Cloud or Azure).
- A Salesforce admin for Step B3.
- The MCP Data1 zip, 1.3.0 or later, from the Feature Hub. Keep it zipped.
- Your Salesforce **My Domain** address. To find it in Salesforce: gear icon → **Setup** → Quick Find **My Domain**, then copy the address next to **Current My Domain URL** (for example `acme.my.salesforce.com`). You paste it when a command asks for it.

![Salesforce Setup, My Domain page, with the Current My Domain URL highlighted](https://klient.com/wp-content/uploads/2026/10/salesforce-my-domain-current-url.png)

### Steps B1–B2 — Host the server (cloud admin)

▼

**Why:** Claude needs a server on the internet to reach. It runs in your own cloud account.

**Where:** Your cloud's **Cloud Shell** in the browser (Google Cloud or Azure), signed in as a user who can create resources. Nothing to install.

1. Choose where to run it, and follow that guide to the end:

  - **Option 1 — Google Cloud:** [How to set up an MCP on Google Cloud Run](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cbJV0AY)
  - **Option 2 — Azure:** [How to set up an MCP on Azure](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000chiH0AQ)

2. The guide ends by printing your **connector URL** (it ends in `/mcp`). Keep it for Step B4.

**Another platform?** AWS (App Runner or ECS), Heroku or any service running a container on a public HTTPS address should work, but only Google Cloud Run and Azure have tested steps. Build the Dockerfile from the download, run one instance at most, and set `KLIENT_MCP_SF_INSTANCE_URL` to your My Domain and `KLIENT_MCP_PUBLIC_URL` to the server's address. A request to `<address>/mcp` must then return `401`.

### Step B3 — Create the Salesforce app (Salesforce admin)

▼

**Why:** One app signs every member in to Salesforce as themselves.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**.
2. In **Quick Find** (top left), type **External Client App Manager** and open it.
3. Click **New External Client App**.
4. External Client App Name: `Klient MCP Claude`. Contact Email: yours. Distribution State: leave it on **Local**.
5. Expand **API (Enable OAuth Settings)** and tick **Enable OAuth**. More fields appear.
6. Callback URL: paste this:

`https://claude.ai/api/mcp/auth_callback`

7. OAuth Scopes: under **Available OAuth Scopes**, click **Manage user data via APIs (api)**, then the right arrow ▸ to move it to **Selected OAuth Scopes**. Do the same for **Perform requests at any time (refresh_token, offline_access)**.
8. Flow Enablement: leave every box unticked.
9. Security: tick **Require secret for Web Server Flow** and **Require secret for Refresh Token Flow**. Both are off by default. Leave greyed-out settings as they are.

![Klient MCP Claude app: every Flow Enablement box unticked, both Require secret boxes ticked](https://klient.com/wp-content/uploads/2026/10/mcp-data1-claude-app-security.png)

10. Click **Create**.
11. The app opens on its **Policies** tab. Click **Edit**.
12. Click **OAuth Policies** to expand it. Set **Permitted Users** to **Admin approved users are pre-authorized**, click **OK** in the confirmation, then click **Save**.
13. Click **Edit** again. In **App Policies** at the top, under **Select Permission Sets** (it appears only after the first save), move your team's permission set to **Selected Permission Sets** and click **Save**. Use a permission set your org created: Salesforce refuses permission sets that come with the Klient PSA package. You can pick profiles under **Select Profiles** instead.

![Klient MCP Claude app, Policies tab: Admin approved users are pre-authorized, with an org-created permission set selected](https://klient.com/wp-content/uploads/2026/10/mcp-data1-claude-app-policies-scaled.png)

14. Open the **Settings** tab, click **OAuth Settings** to expand it, then click **Consumer Key and Secret**. Salesforce may email you a verification code.
15. Keep this page open for Step B4: you copy the **Consumer Key** and **Consumer Secret** straight from here into Claude. Don't paste them into an AI chat or an email.

![Klient MCP Claude app: Settings tab, OAuth Settings expanded, with the Consumer Key and Secret button highlighted](https://klient.com/wp-content/uploads/2026/10/mcp-data1-claude-app-oauth-settings-scaled.png)

A new app can take up to 10 minutes to accept sign-ins.

### Step B4 — Add the organization connector (Claude Owner)

▼

**Why:** One connector, added once, makes MCP Data1 available to every member.

**Where:claude.ai** in your browser, signed in as an **Owner** (or Primary Owner) of your Claude organization.

1. In claude.ai, click your name (bottom left) → **Admin settings** → **Connectors**. This is your organization's list, not your personal **Settings → Connectors**.
2. Click **Add** and choose to add a custom connector.
3. Name: `Klient MCP Data 1` (members see this name). URL: the connector URL from Steps B1–B2.
4. Authentication: leave **Sign in now** selected.
5. OAuth client: Claude preselects *Register automatically*. Change it to **Use your own OAuth client**.
6. Client ID: paste the **Consumer Key** from Step B3. Client secret: paste the **Consumer Secret**.
7. Leave request headers empty and the transport on **Streamable HTTP**. Click **Add**.
8. The connector now appears in the organization's list. Each member connects to it once, in Step B5.

### Step B5 — Connect and verify (two members)

▼

**Why:** Proves each member works as themselves, not as a shared identity.

**Where:claude.ai** or the Claude Desktop app, signed in as an ordinary **member** (the Owner is also a member).

1. A member opens **Settings → Connectors**, connects MCP Data1, signs in to Salesforce and clicks **Allow**.
2. In a new chat with the connector on, they ask *"who am I in Klient?"*. It must return their own name, resource and work schedule.
3. A second, different member does the same. Each must see themselves.

In Claude Code the connector appears by itself in new sessions; `/mcp` lists it.

### To upgrade Track B

Redeploy the new release as your cloud's setup guide describes. The connector, the Salesforce app and every member's sign-in stay as they are. On Google Cloud, never add `--set-env-vars` when redeploying.

Upgrading from 1.3.0: after the redeploy, a member whose connector shows as disconnected clicks **Reconnect** once.

### Track B troubleshooting

| Symptom | Fix |
| --- | --- |
| Claude does not offer **Sign in now** | `KLIENT_MCP_PUBLIC_URL` is not set on the server (Steps B1–B2). |
| Claude rejects the connector, or sign-in loops | The connector URL must match `KLIENT_MCP_PUBLIC_URL` exactly, plus `/mcp` (Steps B1–B2). |
| `redirect_uri_mismatch` | The app's Callback URL must be exactly `https://claude.ai/api/mcp/auth_callback` (Step B3). |
| `invalid_client_id` or `invalid_client` | Wrong key or secret on the connector, *Register automatically* still selected, or the app is under 10 minutes old (Steps B3–B4). |
| Saving the Policies fails with `MANAGED_INSTALLED` | The permission set comes with a package. Pick one your org created, or a profile (Step B3). |
| A member is refused at the Salesforce login | They are not in the permission set on the app's Policies (Step B3). |
| Sign-in broke after an upgrade | On Google Cloud the redeploy used `--set-env-vars`. Set `KLIENT_MCP_PUBLIC_URL` again with `--update-env-vars`. |
| A member sees the tools twice | They also have a Track A install. Remove the local one. |
| Reconnect ends on "Page not found" | The server runs 1.3.0. Upgrade it to 1.3.1 or later (To upgrade Track B), then click Reconnect again. |
| Connect ends on "page can't be found", at an address on your own server ending in `/services/oauth2/authorize` | The server was set up without your My Domain address (the My Domain question was answered with an empty line). Open `https://<your server>/.well-known/oauth-authorization-server`: if `revocation_endpoint` reads `https:/services/oauth2/revoke`, set the address.<br>Azure: `az containerapp update --name klient-mcp-data1 --resource-group klient-mcp --set-env-vars KLIENT_MCP_SF_INSTANCE_URL=https://yourdomain.my.salesforce.com`<br>Google Cloud: `gcloud run services update klient-mcp-data1 --region $REGION --update-env-vars KLIENT_MCP_SF_INSTANCE_URL=https://yourdomain.my.salesforce.com`<br>Then click **Connect** again in Claude. |
| Every tool call fails with "Session expired or invalid" | The server runs 1.3.1 or earlier. Upgrade it to 1.3.2 or later (To upgrade Track B). Claude then renews the sign-in on its own. Until then, the member clicks Reconnect. |
| Everyone must sign in again after a month | Salesforce signs people out after 30 days without use. Nothing is broken. |

### TRACK C — Hosted install for Microsoft 365 Copilot and Teams (whole team)

▼

Microsoft 365 Copilot and Teams reach MCP Data1 through a Copilot Studio agent. The server runs in your own Azure, or on a Windows machine of yours behind Cloudflare Tunnel, and each employee signs in to Salesforce as themselves. About one hour.

**You need**

- A Salesforce **System Administrator** login.
- **Copilot Studio** with permission to create and publish agents, signed in with your **work** account. A personal Microsoft account (Hotmail, Outlook.com) is refused.
- A Copilot Studio environment with **Dataverse**. Without it, creating an agent loads forever. To check: Power Platform admin center → **Manage → Environments** → your environment; click **Add Dataverse** if offered and wait until it shows **Ready**.
- **Copilot credits** for that environment, even for testing. Without them the first test answers *"This environment is out of credits"*. Allocate prepaid credits, or create a pay-as-you-go plan in the Power Platform admin center → **Billing → Billing plans**.
- A place to run the server: an **Azure** subscription, or a Windows machine and a domain on **Cloudflare**. Step C2 has both.
- The MCP Data1 zip (1.3.3 or later) from the Feature Hub.
- Your Salesforce **My Domain** address. To find it in Salesforce: gear icon → **Setup** → Quick Find **My Domain**, then copy the address next to **Current My Domain URL** (for example `acme.my.salesforce.com`). You paste it when a command asks for it.

![Salesforce Setup, My Domain page, with the Current My Domain URL highlighted](https://klient.com/wp-content/uploads/2026/10/salesforce-my-domain-current-url.png)

**Microsoft screens in another language?** This track uses the English names of every button. Switch to English before you start, and back when you are done:

- **Salesforce:** click your photo (top right) → **Settings** → **Language & Time Zone**. Set **Language** to **English** and click **Save**.
- **Microsoft (Copilot Studio, Teams, Microsoft 365):** go to `myaccount.microsoft.com` → **Settings & Privacy** → **Language**. Set the display language to **English**, then sign out and back in.
- **Azure portal:** click the **gear icon** in the top bar → **Language + region**. Set **Language** to **English** and click **Apply**.

If a Microsoft screen is still in another language, open your browser's settings and move English to the top of the language list.

### Step C1 — Create the Salesforce app (Salesforce admin)

▼

**Why:** Copilot Studio uses this app to sign each employee in to Salesforce individually.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**.
2. In **Quick Find** (top left), type **External Client App Manager** and open it.
3. Click **New External Client App**. Create a new app; do not reuse one from another setup, including the Track A app.
4. External Client App Name: `Klient MCP Copilot`. Contact Email: yours. Distribution State: leave it on **Local**. If Salesforce says the name already exists, your org may have been created from a template that holds a copied `Klient MCP Copilot` app, which does not work in your org. Do not reuse it: name yours with a suffix, for example `Klient MCP Copilot ACME`.
5. Expand **API (Enable OAuth Settings)** and tick **Enable OAuth**. More fields appear.
6. Callback URL: paste this placeholder. You replace it in Step C4.

`https://login.salesforce.com/services/oauth2/success`

7. OAuth Scopes: under **Available OAuth Scopes**, click **Manage user data via APIs (api)**, then the right arrow ▸ to move it to **Selected OAuth Scopes**. Do the same for **Perform requests at any time (refresh_token, offline_access)**.
8. Flow Enablement: leave every box unticked.
9. Security: tick **Require secret for Web Server Flow**. It is off by default.

![Klient MCP Copilot app: every Flow Enablement box unticked, only Require secret for Web Server Flow ticked](https://klient.com/wp-content/uploads/2026/10/mcp-data1-copilot-app-security.png)

10. Click **Create**.
11. The app opens on its **Policies** tab. Open the **Settings** tab, click **OAuth Settings** to expand it, then click **Consumer Key and Secret**. Salesforce may email you a verification code.
12. Keep this page open for Step C3: you copy the **Consumer Key** and **Consumer Secret** straight from here into Copilot Studio. Don't paste them into an AI chat or an email.

![Klient MCP Copilot app: Settings tab, OAuth Settings expanded, with the Consumer Key and Secret button highlighted](https://klient.com/wp-content/uploads/2026/10/mcp-data1-copilot-app-oauth-settings-scaled.png)

### Step C2 — Host the server (server admin)

▼

**Why:** Copilot Studio calls the server from Microsoft's cloud, so it needs a public HTTPS address.

**Where:** Azure's **Cloud Shell** in the browser, or the Windows machine that will run the server.

1. Choose where to run it, and follow that guide to the end:

  - **Option 1 — Azure:** [How to set up an MCP for Copilot on Azure](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dYLB0A2)
  - **Option 2 — Cloudflare Tunnel** (a Windows machine you control, no Azure): [How to set up an MCP for Copilot on Cloudflare Tunnel](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dYMn0AM)

2. The guide ends by printing three values: **Server URL**, **Authorization URL** and **Token URL**. Keep them for Step C3.

### Step C3 — Create the agent and add the tool (Copilot Studio maker)

▼

**Why:** The agent is what employees talk to; its tool calls MCP Data1 as each employee.

**Where:Copilot Studio** (`copilotstudio.microsoft.com`) in your browser, in the environment that has Dataverse and credits (shown at the bottom left).

1. Click **Agents**, then **Other ways to build → Agent (Standard)**. Name it `Klient PSA Assistant` and click the **Save** (disk) icon before going further. Copilot Studio no longer has a **Tools** entry in the left menu: you add the tool from inside the agent.
2. In the agent's right-hand panel, click **+** next to **Tools** → **New tool** → **Model Context Protocol**.
3. Name: `Klient MCP Data 1`. Description: *Klient PSA projects, tasks, resourcing and time.* Server URL: the one Step C2 printed.
4. Authentication: choose **OAuth 2.0** (manual) and fill in:

  - **Client ID:** the Consumer Key, from the Salesforce page you kept open in Step C1
  - **Client secret:** the Consumer Secret, from the same page
  - **Authorization URL:** the one Step C2 printed
  - **Token URL:** the one Step C2 printed
  - **Refresh URL:** the Token URL again
  - **Scopes:** paste this:

`api refresh_token offline_access`

The Authorization URL is your Salesforce sign-in page. The Token URL is your own server: it passes Copilot's token requests to your Salesforce and tells Copilot how long each token lasts, so Copilot renews it without asking people to sign in again.
5. Set the connection type to **End user account**, so each employee signs in as themselves. Never choose one shared connection.
6. Click **Create**, then copy the **Redirect URL** Copilot Studio shows. You need it in Step C4. *"We couldn't load this tool's contract"* can appear once while the tool list loads; it clears on the next open.

### Step C4 — Paste the redirect URL into Salesforce (Salesforce admin)

▼

**Why:** Salesforce only signs users in when the redirect URL matches exactly.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Gear icon → **Setup** → Quick Find **External Client App Manager**. Click your app from Step C1.
2. Open the **Settings** tab and click **Edit** (top right). Click **OAuth Settings** to expand it.
3. Replace the Callback URL with the Redirect URL from Step C3. If it contains `%3A` or `%2F`, change them to `:` and `/`.
4. Click **Save**, then wait two minutes.

### Step C5 — Finish, test and publish the agent (Copilot Studio maker)

▼

**Why:** Connects the tool, makes the agent answer from Salesforce, and gives your users access.

**Where:Copilot Studio**, in the agent from Step C3.

1. Back in the tool dialog, create the **connection** when asked: sign in to Salesforce and click **Allow**. The connection turns green. Leave **Allow all** on and click **Done**.
2. Check that `Klient MCP Data 1` is listed under **Tools** in the agent's right-hand panel. If it is not, click **+** next to **Tools** and pick the existing `Klient MCP Data 1`. Never create a second tool: it gets a new Redirect URL, and Step C4 must be done again.
3. Under **Knowledge**, remove **Search all websites** (×). Otherwise the agent may answer from the web instead of Salesforce.
4. Replace the sample **Instructions** with this text:

`You are the Klient PSA assistant. For any question about the user's identity, projects, tasks, time entries, resources or schedules, always call the Klient MCP Data 1 tools — never answer from the Microsoft 365 profile. For "who am I", call getCurrentUser. Always confirm with the user before creating or changing any record.`

Without "never answer from the Microsoft 365 profile", the agent answers *"who am I?"* from the employee's Microsoft 365 profile and never calls Salesforce.
5. Click the **Save** (disk) icon and check that your changes are still there.
6. Click **Preview** → **New chat** and ask *"who am I?"*. It must answer with your Salesforce user, Klient resource and work schedule.
7. Click **Publish**. Then open **Channels** (+) → **Teams + Microsoft 365** → **Add channel**, and click **Publish** again. Every later change needs **Save** and **Publish** to reach Teams and Copilot.
8. Click **Share** and share the agent with a Microsoft Entra group of your Klient PSA users. Copilot Studio warns *"Shared with everyone"* if it is open to the whole organization. Publishing alone gives nobody access.
9. Open it with **See agent in Microsoft 365** on the channel. A newly published agent can take a while to appear in the Copilot **Agents** list; the link works right away.

### Step C6 — Verify with two people

▼

**Why:** Proves each employee works as themselves, not as a shared identity.

**Where:** Teams or Microsoft 365 Copilot, signed in as two different employees.

1. A colleague opens the agent in Teams or Microsoft 365 Copilot, signs in to Salesforce when asked, and asks *"who am I?"*. It must answer with **their** name, not yours. If it shows yours, the connection is shared: go back to Step C3 and set it to **End user account**.
2. Test with questions only. Asking it to create or change something creates real data.

### To upgrade Track C

Follow **To upgrade later** in the guide you used in Step C2. The server keeps its address.

**Upgrading from 1.3.2 or earlier:** the guide's upgrade steps turn on the token relay. Then, in Copilot Studio, open the agent's `Klient MCP Data 1` tool and set both the **Token URL** and the **Refresh URL** to your server's address ending in `/token` (the Server URL with `/mcp` replaced by `/token`). If Copilot Studio does not let you change them, create the tool again with Step C3; it gets a new Redirect URL, so do Step C4 again. Each person then signs in once more.

### Track C troubleshooting

| Symptom | Fix |
| --- | --- |
| Creating an agent loads forever | The environment has no Dataverse. Add it in the Power Platform admin center (You need). |
| *"Login is not supported for consumer users"* | You are signed in with a personal Microsoft account. Sign out and use your work account. |
| *"This environment is out of credits"* (`EnforcementUsageCredits`) | Allocate Copilot credits, or create a pay-as-you-go billing plan (You need). |
| The name `Klient MCP Copilot` already exists | Name your app with a suffix (Step C1). |
| *"who am I?"* returns only a name, email and time zone | The agent answered from Microsoft 365, not Salesforce. Check that the tool is attached and the instructions are saved and published (Step C5). |
| The tool disappears from the agent | Re-attach the existing tool; do not create a new one (Step C5). |
| The agent is missing from the Copilot **Agents** list | Open it with **See agent in Microsoft 365**. If your organization requires approval, approve it in the Microsoft 365 admin center → **Copilot → Agents**. |
| Copilot Studio shows a vague failure | Press **F12**, open the **Network** tab, and retry. The real error is listed there. |
| `redirect_uri_mismatch` | The app's Callback URL must exactly match Copilot Studio's Redirect URL (Step C4). |
| `invalid_client` | Wrong key or secret, or the app has no secret. Tick Require secret for Web Server Flow (Step C1). |
| Both test users see the same Salesforce user | The tool uses one shared connection. Set it to **End user account** (Step C3). |
| "Unauthorized: missing Bearer token" | The tool is not sending the user's token. Re-check its OAuth settings (Step C3). |
| Copilot Studio cannot reach the server | The Server URL must be public HTTPS ending in `/mcp`. See the troubleshooting in the guide you used in Step C2. |
| Users must sign in to Salesforce again about once a day, while the connection still shows Connected | The tool's Token URL points to Salesforce instead of your server, or the server runs 1.3.2 or earlier. Upgrade (**To upgrade Track C**). If it still happens, lengthen the session on the app from Step C1: **External Client App Manager** → your app → **Policies** → **Edit** → **OAuth Policies** → **Session Timeout In Minutes**, up to `1440` (24 hours), then **Save**. People who use the agent at least once a day then stay signed in. A longer session also keeps a stolen token usable longer: use the shortest value that works for your users. |
| Sessions stop working after a while | Add the refresh_token, offline_access scope to the app (Step C1). |
| One user is refused, colleagues are fine | That user lacks API Enabled, or the app's Policies block them (Step C1). |

## Security and scope

- **Every action runs as the signed-in person**, so their Salesforce permissions, sharing rules, field-level security and audit trail apply. No track uses a shared service account.
- **Where the sign-in lives.** Track A: on the user's computer, so anyone using that computer can act as that user; keep it locked. Track B: with Claude, per member. Track C: with Copilot Studio, per employee. Hosted servers store no tokens.
- **Revoking access.** One person: in Salesforce Setup, type **Connected Apps OAuth Usage** in Quick Find, open the app, and revoke that user. Everyone: disable the app or rotate its secret.
- **Built-in limits.** No delete operations exist. The AI must confirm before it creates or changes anything. Record ownership and protected calculated fields cannot be changed.
- **Your custom fields need no setup.** Tools that create or update a Klient PSA record accept an `extraFields` map for any writable field, custom ones included. `describeKlientObject` lists the field API names.
- **Widening the object scope (optional).** The general-purpose tools (`queryRecords`, `getRecord`, `createSObject`, `updateSObject`) cover Klient PSA objects plus Account and Contact. Set `KLIENT_MCP_EXTRA_READABLE` or `KLIENT_MCP_EXTRA_WRITABLE` to a comma-separated list of objects (e.g. `Opportunity`), then restart the local server, or redeploy the hosted one with the variable added. Name only the objects you need: if your users are Salesforce administrators, opening everything gives the AI their full access.
