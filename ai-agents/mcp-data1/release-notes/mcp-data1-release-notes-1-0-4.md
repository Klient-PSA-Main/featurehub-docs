---
title: "MCP Data1 - Release Notes - 1.0.4"
type: "Release Notes"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B1yTKAS"
keywords: "MCP Data1, release notes, 1.0.4, hosted mode, container, loopback, bind address, Copilot Studio, unreachable"
---

# MCP Data1 - Release Notes - 1.0.4

> MCP Data1 1.0.4 fixes hosted mode listening on loopback only, which left the server running but unreachable when deployed in a container. It now binds all interfaces by default.

*Release Notes · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B1yTKAS)*

---

Release 1.0.4 — Fix

# MCP Data1 — What's New in 1.0.4

Hosted deployments are now reachable from outside the container.

#### What's Fixed

In **hosted** mode the server was listening on the local loopback address only. Deployed in a container that meant it started, reported healthy, and served nothing to the outside world — so Microsoft Copilot Studio (or any other remote client) could not reach it, even when the container's own networking was configured correctly. It now listens on **all interfaces** by default, so a container deployment is reachable with no extra configuration.

### Details

- **Who is affected:** hosted deployments only (the shared server used with Copilot Studio). **Local, per-machine installs are unaffected** — nothing changes for them.
- **Symptom it removes:** a container that looks healthy while every request from Copilot Studio times out or reports that the server cannot be found.
- **New optional setting:** `KLIENT_MCP_HTTP_HOST` — set this only if you deliberately need to restrict which address the server listens on. Leave it unset for normal deployments.
- **Startup line now names the address** the server is listening on, so you can confirm it at a glance in your container logs.
- If you previously added extra networking variables to your container to work around this, they are **no longer required**.

#### Upgrade Considerations

None beyond replacing the file. Download 1.0.4, rebuild your container image, and redeploy. There are no new required settings, no permission changes, and no changes to how anyone signs in. Every action still runs as the individual user's own Salesforce identity.

*Release 1.0.4 — August 10, 2026*
