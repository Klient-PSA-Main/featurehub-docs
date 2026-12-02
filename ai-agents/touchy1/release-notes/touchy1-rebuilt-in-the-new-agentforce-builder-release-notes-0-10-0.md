---
title: "TOUCHY1 - Rebuilt in the New Agentforce Builder - Release Notes - 0.10.0"
type: "Release Notes"
feature: "TOUCHY1"
category: "AI Agents"
published: "2026-11-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eQ3p0AE"
keywords: ""
---

# TOUCHY1 - Rebuilt in the New Agentforce Builder - Release Notes - 0.10.0

> TOUCHY1 0.10.0 rebuilds the TOUCHY1 agent in Salesforce's new Agentforce Builder. Your administrator creates it from Klient's Agent Script, with no support case, and it keeps the same capabilities, chat panel and Agent I

*Release Notes · [TOUCHY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eQ3p0AE)*

---

Release 0.10.0 — Update

# TOUCHY1: Rebuilt in the New Agentforce Builder

TOUCHY1 0.10.0 rebuilds the TOUCHY1 agent in Salesforce's new Agentforce Builder. Your administrator creates it from Klient's Agent Script, with no support case, and it keeps the same capabilities, chat panel and Agent Instructions.

## What changes for you

- **Your admin sets it up.** No support case: your administrator creates TOUCHY1 from the TOUCHY1 Agent Script.
- **Upgrades are one paste.** Your administrator pastes each release's new script into TOUCHY1, then publishes and activates it, instead of removing and re-adding topics.
- **Same name.** The agent is still TOUCHY1, so the chat panel, the Touchy Project Resource and Agent Instructions keep working.

## How it is built

TOUCHY1 is now an Agent Script agent: a router hands each message to one of eight subagents, one per TOUCHY1 capability, which call the TOUCHY1 actions. A package cannot install an Agent Script agent, so your administrator creates it from the [TOUCHY1 Agent Script](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068JR00000ytuf0&d=%2Fa%2FJR000005fyuz%2Fgwgx9KV06jOEbhHHS2zkBCM1.2vdN9Ljcn6fohJygnk&asPdf=false).

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** create the TOUCHY1 agent from the [TOUCHY1 Agent Script](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068JR00000ytuf0&d=%2Fa%2FJR000005fyuz%2Fgwgx9KV06jOEbhHHS2zkBCM1.2vdN9Ljcn6fohJygnk&asPdf=false) in Agentforce Builder, publish and activate it, and send it one test message (TOUCHY1 Admin Guide, Step 4).
- **Admin action:** if Klient built TOUCHY1 in your org before this release, deactivate and delete that agent first, because the new agent needs its API name, TOUCHY1.

*Release 0.10.0*
