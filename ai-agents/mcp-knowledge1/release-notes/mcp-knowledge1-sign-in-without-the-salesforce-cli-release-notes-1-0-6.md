---
title: "MCP Knowledge1 - Sign-In Without the Salesforce CLI - Release Notes - 1.0.6"
type: "Release Notes"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-10-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dOld0AE"
keywords: ""
---

# MCP Knowledge1 - Sign-In Without the Salesforce CLI - Release Notes - 1.0.6

> MCP Knowledge 1 now signs in with its own one-time browser sign-in, because current Salesforce CLI versions no longer provide a usable token.

*Release Notes · [MCP Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dOld0AE)*

---

Release 1.0.6 — Fix

# MCP Knowledge 1: Sign In Without the Salesforce CLI

MCP Knowledge 1 now signs in with its own one-time browser sign-in. Current Salesforce CLI versions hide the access token, so signing in through the CLI ended in `INVALID_AUTH_HEADER`.

- **One-time sign-in:** before, the only way to sign in was the Salesforce CLI, unless MCP Data1 was installed on the same computer; now, run `node mcp-knowledge1.mjs login` once and the sign-in renews itself. It uses the same *Klient MCP Local* app as MCP Data1.
- **Clear message:** before, a CLI that hid the token gave `INVALID_AUTH_HEADER`; now, the server says to run the sign-in.
- **Install guide:** INSTALL.md in the download now describes MCP Knowledge 1 (it described MCP Data1) and no longer needs the Salesforce CLI.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** users need the Consumer Key of the *Klient MCP Local* app and your My Domain address to sign in. If MCP Data1 is already signed in on the same computer, nothing changes.
- **Users will notice:** after replacing `mcp-knowledge1.mjs`, a user who signed in only through the Salesforce CLI is asked to run the one-time sign-in (INSTALL.md, Step 2).

*Release 1.0.6 — October 24, 2026*
