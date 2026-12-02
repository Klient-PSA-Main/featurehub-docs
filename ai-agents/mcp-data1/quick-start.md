---
title: "MCP Data1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS7tKAG"
keywords: "MCP for Salesforce PSA, MCP Data1, Klient PSA MCP, run your projects by talking to your AI, AI project management Salesforce, MCP client for Salesforce, Model Context Protocol Salesforce"
---

# MCP Data1 - Quick Start Guide

> Connect your AI assistant to live Klient PSA data and run project work by talking to it. Get set up and complete your first tasks in minutes.

*Quick Start Guide · [MCP Data1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS7tKAG)*

---

Quick Start Guide

# MCP Data1

MCP Data1 connects your AI assistant to your live Klient PSA data in Salesforce, so you can run project work just by talking to it. This guide walks you through your first five tasks, from setup to assigning a teammate.

### In This Guide

- [1. Download and Install](#getting-started)
- [2. Confirm Your Assistant Can See Your Data](#confirm)
- [3. Check a Project's Health](#project-health)
- [4. Create a Task and Log Time](#task-time)
- [5. Assign a Teammate](#assign)
- [Quick Reference](#quick-reference)
- [Troubleshooting](#troubleshooting)

---

## 1. Download and Install MCP Data1

### Get set up

1. Download your MCP Data1 product zip from the **Klient Feature Hub**, in the **My Products** section. No license key is needed.
2. Install it and connect your AI tool by following the [**MCP Data1 Admin Guide**](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS9VKAW).

**On Claude Team or Enterprise?** Your admin may already have added MCP Data1 as an organization connector (Admin Guide, Track B). If so, skip the download: in Claude, open **Settings → Connectors**, connect MCP Data1, sign in to Salesforce, and go straight to step 2.

## 2. Confirm Your Assistant Can See Your Data

### Run a quick check

1. Open your AI assistant.
2. Ask it a read-only question — for example "Who am I?" (it returns your Salesforce user and work schedule), or ask it to **find a project** you know by name ("Find the Acme Portal project.").
3. If it answers, you are connected and ready to go.

## 3. Check a Project's Health in Plain Language

### Ask for a status update

1. Ask your assistant a plain-language question, for example "How is the Acme Portal project doing?"
2. It returns the project's status, percent complete, tasks grouped by status, and how many tasks are overdue.

## 4. Create a Task and Log Time Against It

### Do two things in one request

1. Ask your assistant to add the task and log the time, for example "Add a task called API integration to Acme Portal, then log 6 hours on it for yesterday."
2. When the assistant asks you to **confirm** the change, approve it.
3. The task is created and the time is logged. The weekly timesheet is created automatically, so you do not have to set one up first.

## 5. Assign a Teammate to the Work

### Bring in the right person

1. Ask your assistant to assign the teammate, for example "Assign Jane to the API integration task."
2. **Confirm** the change when prompted.
3. The task assignment is created. If Jane is not yet on the project, the project assignment is created automatically too.

## Key Features

#### Plain-language project work

Find projects, check health, create tasks, log time, and assign people just by asking.

#### Runs as you

Works under your own Salesforce login, so it respects exactly what you can see and do.

#### Confirmed changes

Your assistant shows you each change and waits for your go-ahead. The server backs that up by refusing any write that does not declare itself, so nothing is saved as a side effect of a question.

#### Safe by design

There are no delete operations, and routine setup like timesheets happens automatically.

## Quick Reference

| Action | What to ask your assistant |
| --- | --- |
| Find a project | **"Find the Acme Portal project."** |
| Check project health | **"How is the Acme Portal project doing?"** |
| Create a task and log time | **"Add a task called API integration to Acme Portal, then log 6 hours on it for yesterday."** |
| Assign a teammate | **"Assign Jane to the API integration task."** |

## Troubleshooting

### Common Issues

#### Issue: The assistant cannot find your project

**Cause:** The server may not be connected to your Salesforce org yet, or the project name does not match.

**Solution:**

1. Confirm setup is complete by following the **MCP Data1 Admin Guide**.
2. Try the exact project name, then a partial name, in case the title differs slightly.

#### Issue: A change was not saved

**Cause:** Changes are only written after you approve them.

**Solution:**

1. When the assistant asks you to **confirm** a change, approve it before expecting the update to appear.

#### Issue: You cannot see or change a record

**Cause:** The assistant runs under your own Salesforce login and only works with what you are allowed to access.

**Solution:**

1. Check that you have access to the project or record in Salesforce, then ask again.
