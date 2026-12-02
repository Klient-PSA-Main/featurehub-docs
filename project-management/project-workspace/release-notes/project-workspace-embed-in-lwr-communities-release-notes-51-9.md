---
title: "Project Workspace — Embed in LWR Communities — Release Notes — 51.9"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-07-02"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E03nKAC"
keywords: "project workspace, lwr, experience cloud, community, embed, gantt, public workspace, 51.9"
---

# Project Workspace — Embed in LWR Communities — Release Notes — 51.9

> Release notes for Klient PSA v51.9. A new Public Workspace Community Lightning Web Component lets admins embed the public Project Workspace (Gantt) directly on a Lightning Web Runtime (LWR) Experience Cloud community page. Configure the Project, Default Preset, and Height in Experience Builder. Renders for guest and community users.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E03nKAC)*

---

51.9 Release — New

# Project Workspace — Embed in LWR Communities

Embed the public Project Workspace (Gantt) directly on a Lightning Web Runtime (LWR) Experience Cloud community page.

#### What's New

A new **Public Workspace Community** Lightning Web Component is now available in Experience Builder. Drag it onto any LWR community page to display the public Project Workspace (Gantt) directly inside your community — no custom iframe wiring required. The component is exposed to **Lightning Web Runtime (LWR)** community pages and renders the workspace for guest and community users.

### Configuration (set in Experience Builder)

- **Project ID** — the project whose workspace is displayed.
- **Default Preset ID** — the saved view preset the workspace opens with.
- **Height** — the height of the embedded workspace (defaults to 800px).

### Notes

- The component renders the **public (read-only) Project Workspace** and is intended for guest/community access.
- The underlying Workspace Visualforce pages were made available in the community context to support embedding.

*Release 51.9*
