# MCP Knowledge1

**Category:** AI Agents · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=MCP%20Knowledge1)

> Official Salesforce MCP servers can read Knowledge but can't run it. MCP Knowledge1 gives your AI the full lifecycle: draft, publish, version, archive.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [eLearning](#elearning) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 6 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [MCP Knowledge1: The Salesforce Knowledge Lifecycle, Driven by AI](feature-spotlight.md) — Official Salesforce MCP servers can read Knowledge but can't run it. MCP Knowledge1 gives your AI the full lifecycle: draft, publish, version, archive.

## Quick Start Guide

- [MCP Knowledge1 - Quick Start Guide](quick-start.md) — Connect your AI assistant to your live Salesforce Knowledge base and search, write, publish, and version articles by talking to it. Set up in minutes.

## eLearning

- [MCP Knowledge1 - eLearning](elearning.md) — Interactive course on MCP Knowledge1: CLI authentication and the standard-fields-only, no-hard-delete safety model, searching and querying articles, the four-st

## Feature Reference

- [MCP Knowledge1 - Feature Reference](feature-reference.md) — Complete reference for MCP Knowledge 1: 11 tools for the Salesforce Knowledge lifecycle - search, create, draft, publish, version, archive, plus CMS images.

## Admin Guide

- [MCP Knowledge1 - Admin Guide](admin-guide.md) — Setup, authentication, permissions, and safety for MCP Knowledge1 — author Lightning Knowledge articles via standard fields on any Knowledge org.

## Release Notes

- [MCP Knowledge1 - Sign-In Without the Salesforce CLI - Release Notes - 1.0.6](release-notes/mcp-knowledge1-sign-in-without-the-salesforce-cli-release-notes-1-0-6.md) — MCP Knowledge 1 now signs in with its own one-time browser sign-in, because current Salesforce CLI versions no longer provide a usable token.
- [MCP Knowledge1 - Republish Versioning Fix - Release Notes - 1.0.5](release-notes/mcp-knowledge1-republish-versioning-fix-release-notes-1-0-5.md) — Re-publishing an article that is already live now always creates a new version and archives the previous one, instead of overwriting the live version.
- [MCP Knowledge1 - Release Notes - 1.0.4](release-notes/mcp-knowledge1-release-notes-1-0-4.md) — MCP Knowledge 1 v1.0.4 restores the Content-Type header on REST writes, fixing "Missing Content-Type HTTP header" failures on createArticleVersion and publishKn
- [MCP Knowledge1 - Release Notes - 1.0.3](release-notes/mcp-knowledge1-release-notes-1-0-3.md) — MCP Knowledge 1 v1.0.3 fixes INVALID_AUTH_HEADER on macOS and the Claude Desktop bundle by adopting MCP Data 1's stored-credential loader. Drop-in update.
- [MCP Knowledge1 - Release Notes - 1.0.1](release-notes/mcp-knowledge1-release-notes-1-0-1.md) — MCP Knowledge 1 v1.0.1 publishes and archives through the Knowledge Management REST API instead of anonymous Apex, so Author Apex is no longer required.
- [MCP Knowledge1 - Release Notes - 1.0.0](release-notes/mcp-knowledge1-release-notes-1-0-0.md) — MCP Knowledge1 connects your AI assistant to your Salesforce Knowledge base with the full article lifecycle — search, draft, publish, version, archive — plus CM

## FAQ

- [Do I need to write code or SOQL to use MCP Knowledge 1?](faq/do-i-need-to-write-code-or-soql-to-use-mcp-knowledge-1.md) — No. You use MCP Knowledge 1 with plain-language requests to your AI client; there is no code to write and no SOQL to compose.
- [How does MCP Knowledge 1 authenticate to Salesforce?](faq/how-does-mcp-knowledge-1-authenticate-to-salesforce.md) — MCP Knowledge 1 signs in once through your browser and runs as you, the signed-in user, with no separate token to store.
- [How is MCP Knowledge 1 different from the official Salesforce MCP servers?](faq/how-is-mcp-knowledge-1-different-from-the-official-salesforce-mcp-serv.md) — The official Salesforce MCP servers only read Knowledge; MCP Knowledge 1 runs the full lifecycle (create, version, publish, archive) plus CMS images.
- [Is MCP Knowledge 1 safe to use on a production org?](faq/is-mcp-knowledge-1-safe-to-use-on-a-production-org.md) — Yes. MCP Knowledge 1 is read and write only with no hard delete, archives to retire articles, and runs as you with your field-level security and sharing.
- [What is MCP Knowledge 1 and what does it do?](faq/what-is-mcp-knowledge-1-and-what-does-it-do.md) — MCP Knowledge 1 is a Model Context Protocol server that lets AI assistants run the full Salesforce Knowledge lifecycle directly in your org with 11 tools.
- [Which Knowledge operations can MCP Knowledge 1 perform?](faq/which-knowledge-operations-can-mcp-knowledge-1-perform.md) — MCP Knowledge 1 provides 11 tools across search and query, authoring and lifecycle (create, version, edit, publish, archive), and CMS image handling.
- [Which Salesforce orgs does MCP Knowledge 1 work on?](faq/which-salesforce-orgs-does-mcp-knowledge-1-work-on.md) — MCP Knowledge 1 works on any Lightning Knowledge org. It uses standard fields only, so it is not tied to Klient PSA or any specific package.
