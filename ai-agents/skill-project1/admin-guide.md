---
title: "SKILL Project1 - Admin Guide"
type: "Admin Guide"
feature: "SKILL Project1"
category: "AI Agents"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATgfKAG"
keywords: "Klient Project Planner install, Klient MCP Data server, Klient skill installation, Customer Community My Products"
---

# SKILL Project1 - Admin Guide

*Admin Guide · [SKILL Project1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATgfKAG)*

---

Admin Guide

# SKILL Project1

How to install, connect, and verify the SKILL Project1 skill and the Klient MCP Data 1 server that powers it.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Using in Other MCP-Capable Clients (Cursor, Copilot)](#other-clients)
- [3. Lane & Permissions Notes](#lane-permissions)
- [4. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

Step 1: Install and connect the Klient MCP Data 1 server ▼

**Why:** The skill is inert on its own; it drives this server, and without it the skill's actions report tools unavailable.

1. Sign in to the **Customer Community**.
2. Open the **My Products** page.
3. Locate **Klient MCP Data 1** and follow its listed steps to install and connect the server.
4. Confirm the server is connected before installing the skill.

Step 2: Install SKILL Project1 ▼

**Why:** Installing the skill makes it available and auto-activating inside Claude.

Download the SKILL Project1 zip from the Feature Hub, then install it.

Pick the one option that matches how you use Claude.

**A. Whole Claude organization** (Team or Enterprise plan, Owner or Admin role)

1. In claude.ai, open **Admin settings → Plugins & skills**.
2. Click **Add → Upload a skill** and pick the zip exactly as downloaded. Do not unzip it.
3. Everyone in the organization finds it under **Customize → Skills → From your organization**.

Full steps: [How do I add Klient Skills to Claude for my whole team?](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cb4z0AA)

**B. Just you, in claude.ai or Claude Desktop**

1. Open **Customize → Skills → Add → Upload skill**.
2. Pick the zip exactly as downloaded. Do not unzip it.

**C. Claude Code**

1. Unzip the download into `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`). For one project only, unzip into `<your-project>/.claude/skills/` instead.
2. Check that `~/.claude/skills/klient-skill-project1/SKILL.md` exists.
3. Restart Claude Code.

Step 3: Verify activation ▼

**Why:** This confirms the skill loaded and the MCP Data server is connected and reachable.

1. Ask Claude **What Klient skills do I have?** and confirm SKILL Project1 is listed.
2. Alternatively, ask Claude to **plan a new project in Klient** and confirm the skill responds.

## 2. Using in Other MCP-Capable Clients (Cursor, Copilot)

### Adding the skill to Cursor or Copilot

SKILL Project1 can be used in other MCP-capable assistants such as Cursor and Copilot. These clients do not auto-activate skills the way Claude does, but the skill is still fully usable.

1. Confirm the Klient MCP Data 1 server is installed and connected in your client (see Step 1).
2. Add the skill's **SKILL.md** to the assistant's context or rules so the skill's behavior is available to the assistant.
3. Invoke the skill explicitly in your prompts, since it will not auto-activate in these clients.

## 3. Lane & Permissions Notes

### What the skill Writes

SKILL Project1 stays in the planning lane. It creates and updates projects, phases, tasks, subtasks, dependencies, milestones, sprints, and checklists, and it does this only through the Klient MCP Data server.

The skill can also run a read-only insights mode that reports project health and portfolio attention items without changing any data.

### Guardrails

- **Never deletes** project or task data.
- **Never sets ownership** or formula and rollup fields (for example, Klient roll-up summary fields).
- **Never assigns resources, schedules hours, or logs time** - those belong to other lanes.
- **Never invents project content** - it brings structure; you bring the content.

The Klient MCP Data server enforces the underlying Klient data-model rules. The skill creates and requires no custom permission set of its own.

## 4. Troubleshooting

### Common Issues

#### Issue: Skill actions report tools unavailable

**Cause:** The Klient MCP Data 1 server is not installed or not connected, so the skill has nothing to drive.

**Solution:**

1. Re-run **Step 1** to reinstall and reconnect the server.
2. Retry the skill action.

#### Issue: Skill doesn't auto-activate

**Cause:** Skill not uploaded (claude.ai, Claude Desktop) or not unzipped into the skills folder (Claude Code), or Claude Code not restarted.

**Solution:**

1. Re-run **Step 2**, then re-check with **Step 3**.
