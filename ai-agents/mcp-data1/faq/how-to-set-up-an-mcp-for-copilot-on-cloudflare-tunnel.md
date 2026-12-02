---
title: "How to set up an MCP for Copilot on Cloudflare Tunnel"
type: "FAQ"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dYMn0AM"
keywords: ""
---

# How to set up an MCP for Copilot on Cloudflare Tunnel

> Step by step: run MCP Data1 on your own Windows machine behind Cloudflare Tunnel for a Microsoft 365 Copilot agent (Track C, Step C2).

*FAQ · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dYMn0AM)*

---

**Question:** How do I set up an MCP for Copilot on Cloudflare Tunnel?

**Answer:** Run MCP Data1 on a Windows machine you control, and let **Cloudflare Tunnel** give it a public HTTPS address that Copilot Studio can reach. No inbound port is opened and no Azure resource is created. This is Step C2 of Track C in the MCP Data1 Admin Guide, instead of Azure. About 30 minutes.

Use it to try Track C before committing to Azure, or when your company already runs Cloudflare and an always-on Windows server or VM. A laptop is fine for a pilot, but the agent stops answering whenever the laptop sleeps.

Tested on 2026-10-26 with MCP Data1 1.3.2, Windows 11, Node.js 24 and cloudflared 2026.10.4, with one user. The two-person check (Step C6) was not run on this setup.

**You need**

- A Windows machine where you are a **local administrator**, with **Node.js 18 or later** (`node --version`).
- A domain whose DNS is on **Cloudflare** (nameservers ending in `ns.cloudflare.com`), and a Cloudflare user who can create tunnels on that account. The Free plan is enough.
- The MCP Data1 zip (1.3.3 or later) from the Feature Hub.
- Your Salesforce **My Domain** address. To find it in Salesforce: gear icon → **Setup** → Quick Find **My Domain**, then copy the address next to **Current My Domain URL** (for example `acme.my.salesforce.com`). You paste it when a command asks for it.

![Salesforce Setup, My Domain page, with the Current My Domain URL highlighted](https://klient.com/wp-content/uploads/2026/10/salesforce-my-domain-current-url.png)

Copy each line with its copy button, paste it into PowerShell, and press Enter. When a line asks for a value, paste it and press Enter.

**Steps**

1.

**Install the files**

Create the folder `%USERPROFILE%\klient-mcp` and extract the MCP Data1 zip into it (right-click the zip → **Extract All**). `mcp-data1.mjs` must sit directly in that folder. A machine that already has a Track A install can use the same folder.

2.

**Create the start script and start the server**

Open **PowerShell** from the Start menu. The second line asks for your My Domain address. The third line saves a small script, `start-server.cmd`, that holds the server's settings; step 6 reuses it.

`cd $env:USERPROFILE\klient-mcp`

`$u = (Read-Host 'Paste your My Domain URL').Trim().Split(' ')[0].TrimEnd('/'); if ($u -notlike 'https://*') { $u = "https://$u" }; "Using $u"`

`Set-Content start-server.cmd -Encoding ascii -Value '@echo off', 'set KLIENT_MCP_MODE=hosted', 'set KLIENT_MCP_AUTH=direct', 'set KLIENT_MCP_HTTP_PORT=8787', 'set KLIENT_MCP_HTTP_HOST=127.0.0.1', 'set KLIENT_MCP_TOKEN_RELAY=1', "set KLIENT_MCP_SF_INSTANCE_URL=$u", "`"$((Get-Command node).Source)`" `"%~dp0mcp-data1.mjs`""`

`.\start-server.cmd`

It must show `MCP Data 1 started — 35 tools — hosted (httpStream 127.0.0.1:8787, token relay on)`. Lines with `DeprecationWarning` are normal. Leave this window open until step 6.

`KLIENT_MCP_HTTP_HOST=127.0.0.1` makes the server answer only on this machine: the tunnel reaches it, other computers on your network cannot. `KLIENT_MCP_TOKEN_RELAY=1` lets Copilot renew each person's Salesforce sign-in: Copilot sends its token requests to this server, which passes them to your Salesforce unchanged and adds how long the token lasts. Nothing is stored. Do not add `KLIENT_MCP_PUBLIC_URL`: it turns on the Claude sign-in (Track B), and Copilot Studio then cannot list the tools.

3.

**Create the tunnel**

  - Go to `one.dash.cloudflare.com` and pick the account that holds your domain. The first visit asks for a team name and a plan: choose **Free**.
  - **Networks → Tunnels → Create a tunnel → Cloudflared**. Name: `klient-mcp` → **Save tunnel**.
  - Operating System: **Windows**, Architecture: **64-bit**. Download and run `cloudflared-windows-amd64.msi`.
  - Open **PowerShell as administrator** (right-click → **Run as administrator**; the prompt shows `C:\WINDOWS\system32`). Copy the `cloudflared.exe service install …` command with its copy button in Cloudflare, paste it and press Enter. The long text after `install` is the tunnel's secret token: do not paste it anywhere else. Red lines that start with `INF` are normal.
  - Back in Cloudflare, wait until the tunnel shows **Healthy**. It now runs as a Windows service and starts with the machine.

4.

**Publish the address**

  - Open the tunnel → **Add a route** → **Published application**.
  - Subdomain: `klient-mcp`. Domain: your domain. Path: leave it empty.
  - Service URL: `http://localhost:8787` (http, not https: Cloudflare adds HTTPS on the public side).
  - Leave every section of **Additional application settings** on its defaults. Do **not** turn on **Access**: Copilot Studio cannot pass a Cloudflare Access sign-in. The server itself refuses any request without a valid Salesforce token.
  - Click **Save**. Your public hostname is `klient-mcp.` followed by your domain.

5.

**Check it and print your values**

Open a second PowerShell window. The first line asks for the public hostname from step 4; the second asks for your My Domain address again.

`$h = (Read-Host 'Paste the public hostname from step 4').Trim() -replace '^https?://', '' -replace '/.*$', ''; curl.exe -s -i -X POST -H "Content-Type: application/json" -d '{}' "https://$h/mcp" | Select-Object -First 1`

It must show `HTTP/1.1 400 Bad Request`: the server is running and refusing an empty request. `502 Bad Gateway` means the tunnel works but the server from step 2 is not running.

`$u = (Read-Host 'Paste your My Domain URL').Trim().Split(' ')[0].TrimEnd('/'); if ($u -notlike 'https://*') { $u = "https://$u" }; "Server URL: https://$h/mcp"; "Authorization URL: $u/services/oauth2/authorize"; "Token URL: https://$h/token"`

It prints three lines: **Server URL**, **Authorization URL** and **Token URL**. Keep them.

6.

**Start the server with Windows**

The tunnel restarts with Windows; the server from step 2 does not. This step makes it start at boot, before anyone signs in.

  - In the step 2 window, press **Ctrl+C** to stop the server, then close the window.
  - Open **PowerShell as administrator** and paste these lines. If you are signed in as a different administrator, replace the first line with `cd` and the folder from step 1.

`cd $env:USERPROFILE\klient-mcp`

`Register-ScheduledTask -TaskName 'Klient MCP Data1' -Action (New-ScheduledTaskAction -Execute 'cmd.exe' -Argument "/c `"`"$PWD\start-server.cmd`" >> `"$PWD\server.log`" 2>&1`"") -Trigger (New-ScheduledTaskTrigger -AtStartup) -User 'SYSTEM' -RunLevel Highest -Settings (New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1))`

`Start-ScheduledTask 'Klient MCP Data1'`

Wait ten seconds and run the first line of step 5 again: it must still show `400 Bad Request`. The server now writes its messages to `server.log` in the same folder.

7.

**Finish in Copilot Studio and Salesforce**

Continue with the MCP Data1 Admin Guide, **Track C, Steps C3 to C6**, using the three values from step 5.

**To upgrade later**

In **PowerShell as administrator**, stop the server:

`Stop-ScheduledTask 'Klient MCP Data1'; Get-NetTCPConnection -LocalPort 8787 -State Listen -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }`

Extract the new zip over the folder from step 1, replacing the files. Upgrading from 1.3.2 or earlier? Also run the first three lines of step 2 again (in a normal PowerShell window): they add the token relay to `start-server.cmd`. Then start it again:

`Start-ScheduledTask 'Klient MCP Data1'`

The address does not change. From 1.3.2 or earlier, also change the tool's Token URL as **To upgrade Track C** in the MCP Data1 Admin Guide describes.

**To remove it**

- In PowerShell as administrator, run the stop line above, then:

`Unregister-ScheduledTask 'Klient MCP Data1' -Confirm:$false`

`cloudflared.exe service uninstall`

- In Cloudflare: **Networks → Tunnels** → `klient-mcp` → delete. This also removes its route.

**Troubleshooting**

| Symptom | Fix |
| --- | --- |
| `cloudflared … Access is denied` | The window is not running as administrator (step 3). |
| The browser shows `DNS_PROBE_FINISHED_NXDOMAIN`, but Cloudflare shows the route | A lookup made before the route existed is cached. Run `ipconfig /flushdns` or wait 30 minutes. Copilot Studio is not affected. |
| `502 Bad Gateway` | The server is not running, or the Service URL is not `http://localhost:8787` (step 4). After step 6, read `server.log` in the folder from step 1. |
| `502` after the machine restarts | Step 6 was skipped: the server does not start with Windows on its own. |
| `524` after about 100 seconds | Cloudflare closed a request that ran too long. Ask for a smaller result. |

**Security**

- The server stores no tokens, but each employee's Salesforce token passes through this machine's memory. Use a machine only administrators can sign in to, and keep it updated.
- The server answers only on `127.0.0.1`, so the tunnel is its only way in. No inbound firewall rule is needed.
- Anyone with the tunnel token can run the tunnel elsewhere. If it leaks, delete the tunnel and create a new one.

Using Azure instead? See [How to set up an MCP for Copilot on Azure](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dYLB0A2).
