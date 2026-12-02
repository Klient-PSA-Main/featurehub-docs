---
title: "MCP Knowledge1 - Admin Guide"
type: "Admin Guide"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-10-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYlBKAW"
keywords: "MCP Knowledge 1, admin, permissions, Lightning Knowledge, setup"
---

# MCP Knowledge1 - Admin Guide

> Setup, authentication, permissions, and safety for MCP Knowledge1 — author Lightning Knowledge articles via standard fields on any Knowledge org.

*Admin Guide · [MCP Knowledge1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYlBKAW)*

---

# MCP Knowledge1 - Admin Guide

Admin Guide

## What MCP Knowledge1 is (for admins)

MCP Knowledge1 lets an AI assistant author and govern **Salesforce Lightning Knowledge** articles on your behalf. It works entirely through **standard** Lightning Knowledge fields and objects, so it runs on any Knowledge-enabled org with **no custom schema** to deploy. This guide covers what you need, how to install it, how authentication works, what the server can touch, the safety model, a permissions checklist, and troubleshooting.

## Prerequisites

- **Lightning Knowledge enabled** in the org (Setup → Knowledge Settings). MCP Knowledge1 operates on the standard **Knowledge__kav** lifecycle, which requires Lightning Knowledge.
- A Salesforce user with **API Enabled** on their profile, plus the appropriate **Knowledge permissions** — a **Knowledge User** license where applicable, and **Manage Articles** for create, edit, publish, and archive actions.
- The **Consumer Key** of the **Klient MCP Local** External Client App, and your My Domain address. It is the same app MCP Data1 uses: to create it, follow Step A1 of the MCP Data1 Admin Guide. The Salesforce CLI is not used: current versions hide the access token.

## Install (each user)

Step 1 — Get the sign-in app (Salesforce admin, once) ▼

**Why:** One app lets every user sign in to Salesforce from their own machine, as themselves. MCP Knowledge1 uses the same app as MCP Data1.

**Where:** Salesforce, signed in as a **System Administrator**.

1. If your org already has the **Klient MCP Local** External Client App (from MCP Data1), use it. Otherwise create it with Step A1 of the [MCP Data1 Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS9VKAW).
2. Send your users its **Consumer Key** (it starts with `3MVG9`) and your **My Domain** address. The key is not a secret.

Step 2 — Install the files (each user) ▼

**Why:** The server is one file that runs on the user's own machine.

**Where:** The user's own computer, in **File Explorer** (Windows) or **Finder** (macOS).

1. Open your user folder. Windows: in File Explorer, type `%USERPROFILE%` in the address bar and press Enter. macOS: in Finder, click **Go** → **Home**.
2. Create a folder named `klient-mcp` there.
3. Extract the MCP Knowledge1 zip into that folder (Windows: right-click the zip → **Extract All** → **Browse** to `klient-mcp`). The file `mcp-knowledge1.mjs` must sit directly in `klient-mcp`, not in a subfolder.

Step 3 — Sign in once (each user) ▼

**Why:** Saves the user's own Salesforce sign-in on this machine, so no daily login is needed.

**Where:** The user's own computer, in a terminal: on Windows, open **PowerShell** from the Start menu; on macOS, open **Terminal**.

Already signed in for MCP Data1 on this computer? Skip this step: the Klient MCP servers share one sign-in.

Have the Consumer Key and My Domain address from your admin ready. Copy each line with its copy button, paste it in the terminal, and press Enter. When a line asks for a value, paste it and press Enter.

#### Windows (PowerShell)

`cd $env:USERPROFILE\klient-mcp`

`$env:KLIENT_MCP_SF_CLIENT_ID = (Read-Host 'Paste the Consumer Key').Trim()`

`$u = (Read-Host 'Paste your My Domain URL').Trim().Split(' ')[0].TrimEnd('/'); if ($u -notlike 'https://*') { $u = "https://$u" }; $env:KLIENT_MCP_SF_LOGIN_URL = $u; "Using $u"`

`node mcp-knowledge1.mjs login`

#### macOS / Linux

`cd ~/klient-mcp`

`printf "Paste the Consumer Key: "; read KLIENT_MCP_SF_CLIENT_ID; export KLIENT_MCP_SF_CLIENT_ID`

`printf "Paste your My Domain URL: "; read U; U=${U%% *}; U=https://${U#https://}; export KLIENT_MCP_SF_LOGIN_URL=${U%/}`

`node mcp-knowledge1.mjs login`

Sign in in the browser that opens. The terminal then shows `Logged in as you@company.com`. Lines with `DeprecationWarning` before it are normal. Keep it open for Step 4. To switch users later, run the last line again.

Step 4 — Connect your AI tool (each user) ▼

**Why:** Registers MCP Knowledge1 with the AI tool so its Knowledge tools appear.

**Where:** The user's own computer, with the terminal from Step 3 still open.

**Claude Desktop** (Windows or macOS):

1. Quit Claude Desktop completely (on Windows, also from its icon next to the clock).
2. In the terminal from Step 3, paste this line and press Enter. It adds Klient MCP to Claude Desktop, keeps your other settings and saves a backup of the file:

`node -e "const fs=require('fs'),p=require('path');if(fs.existsSync('mcp-knowledge1.mjs')===false)throw new Error('Run this in the klient-mcp folder');let f;if(process.platform==='win32'){const L=process.env.LOCALAPPDATA,c=[],add=(b,pre,...r)=>{if(fs.existsSync(b))for(const d of fs.readdirSync(b))if(d.startsWith(pre))c.push(p.join(b,d,...r))};add(p.join(L,'Claude-Data'),'claude_');add(p.join(L,'Packages'),'Claude_','LocalCache','Roaming','Claude');c.push(p.join(process.env.APPDATA,'Claude'));const e=c.map(d=>p.join(d,'claude_desktop_config.json')).filter(x=>fs.existsSync(x)).sort((a,b)=>fs.statSync(b).mtimeMs-fs.statSync(a).mtimeMs);f=e[0]||p.join(c.find(d=>fs.existsSync(d))||c[c.length-1],'claude_desktop_config.json')}else{f=p.join(require('os').homedir(),'Library','Application Support','Claude','claude_desktop_config.json')}let c={};if(fs.existsSync(f)){c=JSON.parse(fs.readFileSync(f,'utf8'));fs.copyFileSync(f,f+'.bak')}c.mcpServers=c.mcpServers||{};c.mcpServers['klient-mcp-knowledge1']={command:'node',args:[p.resolve('mcp-knowledge1.mjs')]};fs.mkdirSync(p.dirname(f),{recursive:true});fs.writeFileSync(f,JSON.stringify(c,null,2));console.log('Added Klient MCP to '+f)"`

3. It shows `Added Klient MCP to …`. Reopen Claude Desktop.

**Claude Code:**

1. In the terminal from Step 3, paste the line for your computer and press Enter. Windows:

`claude mcp add --scope user klient-mcp-knowledge1 -- node "$env:USERPROFILE\klient-mcp\mcp-knowledge1.mjs"`

2. macOS:

`claude mcp add --scope user klient-mcp-knowledge1 -- node ~/klient-mcp/mcp-knowledge1.mjs`

3. Restart Claude Code. If the `claude` command is not found (for example with only the VS Code extension), add the same entry under `"mcpServers"` in `.claude.json` in your user folder.

**Cursor, VS Code or Visual Studio:**

1. Open the configuration file. Cursor: `%USERPROFILE%\.cursor\mcp.json` (macOS: `~/.cursor/mcp.json`). VS Code: `.vscode/mcp.json` in your project folder. Visual Studio 2022: `%USERPROFILE%\.mcp.json`. Create the file if it is missing.
2. If the file is empty, paste the line for your tool and computer. If it already lists other servers, add only the `"klient-mcp-knowledge1": { … }` part inside that list.

  - **Cursor, on Windows:**

`{ "mcpServers": { "klient-mcp-knowledge1": { "command": "node", "args": ["C:\\Users\\YOURNAME\\klient-mcp\\mcp-knowledge1.mjs"] } } }`

  - **Cursor, on macOS:**

`{ "mcpServers": { "klient-mcp-knowledge1": { "command": "node", "args": ["/Users/YOURNAME/klient-mcp/mcp-knowledge1.mjs"] } } }`

  - **VS Code or Visual Studio, on Windows:**

`{ "servers": { "klient-mcp-knowledge1": { "type": "stdio", "command": "node", "args": ["C:\\Users\\YOURNAME\\klient-mcp\\mcp-knowledge1.mjs"] } } }`

  - **VS Code, on macOS:**

`{ "servers": { "klient-mcp-knowledge1": { "type": "stdio", "command": "node", "args": ["/Users/YOURNAME/klient-mcp/mcp-knowledge1.mjs"] } } }`

3. Replace `YOURNAME` with your user name. On Windows, the terminal from Step 3 shows it: `PS C:\Users\YOURNAME\klient-mcp>`. On macOS, run `whoami`.
4. Save the file, then restart the tool.

Step 5 — Confirm it works (each user) ▼

**Why:** A read-only check proves the connection and the user's Knowledge access without changing any data.

1. In the AI tool's chat (in Cursor and VS Code, switch to Agent mode), ask a read-only question, such as to find a published article by its URL name or list recent drafts. A correct answer means MCP Knowledge1 is installed and connected.
2. Do not test with a write — that would create a real draft article.

## Authentication model

MCP Knowledge1 runs under the user's own Salesforce login, from a one-time browser sign-in (**node mcp-knowledge1.mjs login**). There is **no stored password and no security token** — the server acts **as that user**, so the user's own Knowledge permissions, field-level security, and record sharing apply to everything it does.

## What it can touch

- Standard **Lightning Knowledge** objects — the **Knowledge__kav** article lifecycle (draft, online/published, archived versions).
- **Salesforce CMS content** (**ManagedContent**) for images referenced by articles.
- **Standard fields only** — Title, UrlName, Summary, Language, channel visibility, and the rich-text body. Because it never relies on custom fields or custom objects, it works on **any** Knowledge org with no schema changes.
- **Publish and archive** are carried out through the Salesforce **Knowledge Management REST API** — standard Lightning Knowledge platform actions, not custom code.

## Safety model (what admins should know)

- **Read and write only — no hard deletes.** Articles are never destroyed.
- **archiveKnowledgeArticle** retires (unpublishes) an Online article rather than deleting it, preserving the version history.
- **Publishing** targets only the channels the org has enabled — **Community** (*Visible to Customer*), **Public** (*Visible In Public Knowledge Base*), and/or **Partner** (*Visible to Partner*). *Visible In Internal App* is always on and read-only in the API.
- **The channel list at publish is a full opt-in list** — any channel not named is switched off. The publish response reports the visibility it wrote and names any channel it removed.
- **Publish and archive run through the Salesforce Knowledge Management REST API** as the signed-in user, using standard Knowledge permissions. **No Author Apex (execute-anonymous) access is required** — **Manage Articles** is enough for create, publish, version, and archive.
- All actions run as the authenticated Salesforce user, so **sharing rules, field-level security, and the audit trail apply**.
- Lightning Knowledge governance is respected: one draft per article at a time, and a new version is required to change a published article.

## Permissions checklist

| Requirement | Why it is needed |
| --- | --- |
| **API Enabled** (on the user's profile or a permission set) | The MCP reaches the org through the API. |
| **Knowledge User** license (where applicable) | Required to access and author Lightning Knowledge articles. |
| **Manage Articles** permission | Required to create drafts, edit, publish, version, and archive. This is the only permission needed for publish and archive — no Author Apex / execute-anonymous access. |
| **Lightning Knowledge** enabled in the org | Enables the Knowledge__kav lifecycle the MCP operates on. |
| **Klient MCP Local** app (External Client App) | The one-time sign-in uses it. Create it once (MCP Data1 Admin Guide, Step A1) and give users its Consumer Key. |
| Access to the target **channels** (Community / Public / Partner) | Determines which audiences an article can be published to. |

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| **"API not enabled"** error on requests. | Add **API Enabled** to the user's profile or a permission set, then reconnect. |
| **"No Knowledge license"** / cannot see or create articles. | Assign the **Knowledge User** license and the **Manage Articles** permission to the user. |
| **Not signed in to Salesforce** | Run the one-time sign-in: **node mcp-knowledge1.mjs login** (Step 3). |
| Connected to the wrong org, or unexpected articles appear. | Run the sign-in again with the right My Domain address (Step 3). |
| Cannot publish to a channel. | Confirm the org has that **channel** (Community / Public / Partner) enabled and the user has access to it. Note that **Community** means *Visible to Customer* (signed-in community users), while **Public** means the open guest knowledge base. |
| "Draft already exists" when editing a published article. | Lightning Knowledge allows one draft at a time. Finish or discard the existing draft, or create a new version, before editing. |
