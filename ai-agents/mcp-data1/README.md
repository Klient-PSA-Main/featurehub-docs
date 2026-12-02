# MCP Data1

**Category:** AI Agents · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=MCP%20Data1)

> MCP Data1 is the MCP for Salesforce PSA that lets you run Klient PSA projects, tasks, resourcing and time — and now clone template projects and read back messaging transcripts — by talking to your AI assistant.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [eLearning](#elearning) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 9 |
| [FAQ](#faq) | 11 |

## Feature Spotlight

- [MCP Data1 - Feature Spotlight](feature-spotlight.md) — MCP Data1 is the MCP for Salesforce PSA that lets you run Klient PSA projects, tasks, resourcing and time — and now clone template projects and read back messag

## Quick Start Guide

- [MCP Data1 - Quick Start Guide](quick-start.md) — Connect your AI assistant to live Klient PSA data and run project work by talking to it. Get set up and complete your first tasks in minutes.

## eLearning

- [MCP Data1 - eLearning](elearning.md) — Interactive course on MCP Data1: the one-time browser sign-in, whose Salesforce permissions apply, the four things the server will not do (object scope, no writ

## Feature Reference

- [MCP Data1 - Feature Reference](feature-reference.md) — Complete reference for MCP Data1, the MCP for Salesforce PSA: 35 operations across projects, tasks, checklists, sections, resourcing, time, messaging, identity,

## Admin Guide

- [MCP Data1 - Admin Guide](admin-guide.md) — Step-by-step setup for MCP Data1 in three tracks: A local install, B hosted as one Claude connector (Google Cloud or Azure), C hosted for Microsoft Copilot Stud

## Release Notes

- [MCP Data1 - Release Notes - 1.3.3](release-notes/mcp-data1-release-notes-1-3-3.md) — On Track C, Copilot can now renew each person's Salesforce sign-in instead of asking them to sign in again every day.
- [MCP Data1 - Release Notes - 1.3.2](release-notes/mcp-data1-release-notes-1-3-2.md) — The hosted Claude connector now renews an expired Salesforce session on its own, and queries can list child records inline.
- [MCP Data1 - Release Notes - 1.3.1](release-notes/mcp-data1-release-notes-1-3-1.md) — Reconnecting the hosted Claude connector now works: before 1.3.1, Claude's Reconnect could end on a "Page not found" page.
- [MCP Data1 - Release Notes - 1.3.0](release-notes/mcp-data1-release-notes-1-3-0.md) — MCP Data1 can now be added to Claude as one connector for your whole organization: an Owner adds it once, and every member works in Klient PSA as themselves.
- [MCP Data1 - Release Notes - 1.0.5](release-notes/mcp-data1-release-notes-1-0-5.md) — MCP Data1 1.0.5 fixes hosted mode hiding its tools from Microsoft Copilot Studio. Tools can now be listed before a user signs in, while running a tool still req
- [MCP Data1 - Release Notes - 1.0.4](release-notes/mcp-data1-release-notes-1-0-4.md) — MCP Data1 1.0.4 fixes hosted mode listening on loopback only, which left the server running but unreachable when deployed in a container. It now binds all inter
- [MCP Data1 - Release Notes - 1.0.3](release-notes/mcp-data1-release-notes-1-0-3.md) — MCP Data1 1.0.3 adds getCurrentUser (34 tools), a CLI-free browser sign-in (the Salesforce CLI is now optional), an optional hosted mode for team AI agents with
- [MCP Data1 - Release Notes - 1.0.1](release-notes/mcp-data1-release-notes-1-0-1.md) — MCP Data1 1.0.1 adds two tools (31 to 33): clone a Klient PSA template project, and fetch any Enhanced Messaging conversation transcript.
- [MCP Data1 - Release Notes - Baseline](release-notes/mcp-data1-release-notes-baseline.md) — Connect your AI assistant to live Klient PSA data and run projects, tasks, resourcing, and time tracking by talking to it.

## FAQ

- [Do I need to write code or SOQL to use MCP Data1?](faq/do-i-need-to-write-code-or-soql-to-use-mcp-data1.md) — No.
- [How does MCP Data1 authenticate to Salesforce?](faq/how-does-mcp-data1-authenticate-to-salesforce.md) — MCP Data1 signs you in under your own Salesforce login with a one-time browser sign-in (OAuth). The Salesforce CLI is optional, kept only as a fallback.
- [How is MCP Data1 different from a generic Salesforce MCP server?](faq/how-is-mcp-data1-different-from-a-generic-salesforce-mcp-server.md) — Generic Salesforce MCP servers expose raw record create, read, and update operations and leave the data model to the AI, which often gets Klient PSA operations 
- [How to set up an MCP for Copilot on Azure](faq/how-to-set-up-an-mcp-for-copilot-on-azure.md) — Step by step: host MCP Data1 in Azure Container Apps for a Microsoft 365 Copilot agent (Track C, Step C2).
- [How to set up an MCP for Copilot on Cloudflare Tunnel](faq/how-to-set-up-an-mcp-for-copilot-on-cloudflare-tunnel.md) — Step by step: run MCP Data1 on your own Windows machine behind Cloudflare Tunnel for a Microsoft 365 Copilot agent (Track C, Step C2).
- [How to set up an MCP on Azure](faq/how-to-set-up-an-mcp-on-azure.md) — Step by step: host MCP Data1 in Azure Container Apps and add it to Claude as one connector for your whole organization.
- [How to set up an MCP on Google Cloud Run](faq/how-to-set-up-an-mcp-on-google-cloud-run.md) — Step by step: host MCP Data1 on Google Cloud Run and add it to Claude as one connector for your whole organization.
- [Is MCP Data1 safe to use on a production Salesforce org?](faq/is-mcp-data1-safe-to-use-on-a-production-salesforce-org.md) — Yes.
- [Is MCP Data1 the same as the Klient AI agents like Project Agent?](faq/is-mcp-data1-the-same-as-the-klient-ai-agents-like-project-agent.md) — No.
- [What is MCP Data1 and how does it connect AI assistants to Klient PSA?](faq/what-is-mcp-data1-and-how-does-it-connect-ai-assistants-to-klient-psa.md) — MCP Data1 is a Model Context Protocol server that lets AI assistants like Claude, Cursor, and Copilot run Klient PSA project operations directly in Salesforce.
- [Which Klient PSA operations can MCP Data1 perform?](faq/which-klient-psa-operations-can-mcp-data1-perform.md) — MCP Data1 provides 35 operations across projects, tasks, checklists, sections, resources, resourcing and assignments, time tracking, messaging, and identity, pl
