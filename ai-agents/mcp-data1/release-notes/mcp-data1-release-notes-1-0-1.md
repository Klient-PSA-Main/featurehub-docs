---
title: "MCP Data1 - Release Notes - 1.0.1"
type: "Release Notes"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-06-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWmbKAG"
keywords: "MCP Data1, release notes, 1.0.1, cloneTemplateProject, getMessagingSessionTranscript, template clone, messaging transcript"
---

# MCP Data1 - Release Notes - 1.0.1

> MCP Data1 1.0.1 adds two tools (31 to 33): clone a Klient PSA template project, and fetch any Enhanced Messaging conversation transcript.

*Release Notes · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWmbKAG)*

---

Release 1.0.1 — Feature Update

# MCP Data1 — What's New in 1.0.1

Two new tools: clone template projects and pull messaging transcripts.

#### What's New

MCP Data1 1.0.1 adds two new tools, bringing the total from 31 to 33. You can now spin up a fresh project from a Klient PSA template — full task hierarchy and checklists included — just by asking your AI assistant, and you can fetch the complete transcript of any Enhanced Messaging conversation, whether it was handled by a live agent, Agentforce, or any bot. This release is a drop-in update: there are no breaking changes, no new install steps, and no new permissions.

### New Capabilities

- **Clone a template project in plain language** — The new `cloneTemplateProject` tool copies a Klient PSA (Krow) template project's entire task hierarchy and checklists into a brand-new project or an existing one, just by describing what you want.
- **Read any messaging conversation transcript** — The new `getMessagingSessionTranscript` tool returns the full transcript of any Enhanced Messaging conversation — human Live Agent, Agentforce, or any bot — from a single Id, opening up a new Messaging capability area.

### Tool Details

- **`cloneTemplateProject` (Projects)** — Clones the complete task hierarchy and checklists of a Klient PSA (Krow) template project into a NEW project (set `newProjectName`) or an EXISTING one (set `newProjectId`). It wraps `Krow.CloneTemplateProjectAPI` via anonymous Apex and runs asynchronously in two stages, so query `Krow__Task__c` on the target project afterward to confirm the cloned tasks have landed — the checklists follow shortly after them.
- **`getMessagingSessionTranscript` (Messaging — new capability area)** — Fetches the full transcript of any Enhanced Messaging conversation by MessagingSession Id (`0Mw…`) or Conversation UUID, using the Connect REST API. Pass the optional `raw` flag to receive the unflattened payload.

#### Upgrade Considerations

None. This is a drop-in feature update — no breaking changes, no new install steps, and no new permissions. Both new tools reuse the authentication, Apex, and REST capabilities MCP Data1 already has. Update to 1.0.1 and the two new tools are immediately available to your AI assistant.

*Release 1.0.1 — June 28, 2026*
