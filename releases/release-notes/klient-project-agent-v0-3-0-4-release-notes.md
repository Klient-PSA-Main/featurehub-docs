---
title: "Klient Project Agent - v0.3.0.4 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008uufKAA"
keywords: "project agent update fields, ai change task status, update task with natural language, agentforce edit project, change project field by chat, ai assistant update record, bulk update fields ai, conversational field edit, ai set due date, update estimated hours by command, mark project completed with ai"
---

# Klient Project Agent - v0.3.0.4 Release Notes

> This release expands Project Agent's functionality to include field update features, enabling users to modify task or project field through natural language conversations

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008uufKAA)*

---

Released on: January 27, 2026

# 🚨🔥 Project Agent: Dynamic Task & Project Field Updates

Enhanced Project Agent with comprehensive task and project update capabilities powered by Agentforce AI. This enhancement expands Project Agent's functionality to include powerful field update features, enabling users to modify task or project field through natural language conversations.

## New Capabilities

### Task Updates and Modifications

- **Update any task field** including status, priority, due dates, estimated hours, and custom fields
- **Find tasks by name** when the exact Task ID is unknown - Agent automatically searches and resolves
- **Handle multiple matches** gracefully by presenting options when multiple tasks match a search
- **Clear field values** by setting them to null or empty string
- **Batch field updates** - modify multiple fields in a single request using JSON format
- **Rich text support** - plain text descriptions are automatically converted to HTML for rich text fields

### Project Updates and Modifications

- **Update any project field** including status, priority, health, budget, dates, and custom fields
- **Smart lookup validation** - detects when names are passed instead of IDs and guides users to resolve
- **Multi-field updates** - change multiple project attributes in a single conversation turn
- **HTML conversion** - notes and descriptions support automatic formatting with bullets, numbered lists, and paragraphs

### Direct Field Access

### Project Agent now supports updating any standard or custom field on Tasks and Projects. When updating fields, users receive confirmation of exactly which fields were modified, along with transparency about any fields that were skipped due to permissions or validation.Enhanced Natural Language Queries

- Users can now use conversational prompts such as:"Update the status to In Progress for the Apollo Landing Page task"
- "Change the priority to High on project Quantum Horizon"
- "Set the due date to December 31st for the Design Review task"
- "Mark the Website Redesign project as completed"
- "Update estimated hours to 40 on task API Integration"
- "Change the project health to At Risk and add a note explaining why"
- "Set the task description to include the new acceptance criteria"
- "Update budget to 50000 and extend the end date on project Phoenix"

---

🚨**Upgrade Consideration**

Follow the steps below to get the updated topics -

**> Go to Salesforce Setup -> Search Agentforce Agents**

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000sZqmE&d=%2Fa%2FN300000HWDGU%2FlWnMVV5As7RGNHpNikh1u4eMvhSzxn8uxLqJhbzxSN0&asPdf=false)

**> Open Project Agent in Agent Builder and Deactivate the Agent> Remove all the Topics manually**

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000sZgIg&d=%2Fa%2FN300000HWDI5%2FpUfDGWaH1m3D3v089WRbPd7RX8WvYCFEZeSKGI0_bO4&asPdf=false)

**> Re-add the Topics again**

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000sZgF4&d=%2Fa%2FN300000HWDJh%2FgLF7wRiNZfEad3K3ipwySk1Pjj5pqHlCPNcZVrmT0pY&asPdf=false)

![asset library.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000tlmKs&d=%2Fa%2FN300000ICDC2%2FOKXMP5kxMEc44GGZuVE4p.SDLLCaBuqvSl9PwGQwlG8&asPdf=false)

**> Activate the Agent Again - If you see Configuration Issues Detected modal click Ignore & Activate**

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
