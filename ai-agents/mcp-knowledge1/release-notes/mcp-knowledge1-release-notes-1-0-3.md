---
title: "MCP Knowledge1 - Release Notes - 1.0.3"
type: "Release Notes"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-08-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BAldKAG"
keywords: ""
---

# MCP Knowledge1 - Release Notes - 1.0.3

> MCP Knowledge 1 v1.0.3 fixes INVALID_AUTH_HEADER on macOS and the Claude Desktop bundle by adopting MCP Data 1's stored-credential loader. Drop-in update.

*Release Notes · [MCP Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BAldKAG)*

---

Release 1.0.3 — Update

# MCP Knowledge 1 — Reliable Authentication on macOS & Claude Desktop

Connections no longer fail with `INVALID_AUTH_HEADER` on hosts without a usable Salesforce CLI token.

**What's New in 1.0.3**

MCP Knowledge 1 now authenticates through the same **stored-credential loader as MCP Data 1** — a shared OAuth login store with automatic token refresh — instead of relying only on the Salesforce CLI. This fixes `INVALID_AUTH_HEADER` failures on macOS and inside the Claude Desktop bundle. It is a drop-in update: the 11 tools and their parameters are unchanged.

### What Changed

- **Fixes `INVALID_AUTH_HEADER`** — the server previously authenticated only via the Salesforce CLI (`sf org display`), so on hosts where no usable CLI token is available (recent CLI releases redact it, and GUI-launched clients often have no CLI on their PATH) connections failed.
- **Shared login store** — adopts MCP Data 1's OAuth credential loader (`~/.klient-mcp`) with automatic token refresh. A single `login` through MCP Data 1 now serves all three servers.
- **SF CLI still supported** — the Salesforce CLI is kept as a backward-compatible fallback, and the server now probes for the `sf` executable so GUI-launched clients can still find it.

**Upgrade**

Drop-in update — no changes to tools, parameters, or setup. Download MCP Knowledge 1 v1.0.3 from the Klient Customer Community (My Products) and reinstall it in your MCP client. If you use MCP Data 1, you are already logged in; otherwise run `login` once.

*Release 1.0.3 — August 26, 2026*
