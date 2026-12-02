---
title: "MCP Data1 - Release Notes - 1.2.0"
type: "Release Notes"
feature: ""
category: ""
published: "2026-09-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEfZKAW"
keywords: ""
---

# MCP Data1 - Release Notes - 1.2.0

> MCP Data1 1.2.0 fixes a task reference that could resolve to the wrong task and write to it, and adds project roles plus work schedules so a resource created here can actually be staffed.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEfZKAW)*

---

Release 1.2.0 — Fix & Feature Update

# MCP Data1 — What's New in 1.2.0

An imprecise task name can no longer be written to by mistake — and a resource created here can now actually be staffed.

#### Important — please check your data

Three operations could act on the **wrong task** and still report success. If your team has used **Add Time Entry**, **Complete Task**, or **Assign Resource to Task** through an AI assistant, review what those calls produced. The risk was highest where a task was identified by a *partial or imprecise name* rather than by picking it from a search result.

**What to look for:** time entries on a project the person does not work on, tasks marked complete that are not, and resource assignments on unexpected projects. Time entries are the ones worth checking first, because hours drive invoices.

### What's Fixed

These tools accept a task by **Id or name**, as documented. When a name matched no task exactly, they fell back to a loose "contains" match and then simply took the first result — so an imprecise name, or one shared by several tasks, could select a task nobody intended and the write went ahead with a success message.

- **A write now needs an unambiguous target.** A task Id, or a name that matches **exactly one** task. Anything looser is refused and the assistant is handed the possible matches to choose from — it no longer guesses.
- **Affected operations:** Add Time Entry, Complete Task, Assign Resource to Task. Nothing else wrote to a task this way.
- **Searching is unchanged.** Find Task and Find Project still match loosely, because finding is exactly where that belongs. Only the operations that *change* a record became strict.

Reported by a developer who passed an unfinished placeholder value and watched it succeed against a real record.

### New Capabilities

Klient requires **both** a project role and a work schedule before a resource can be assigned to a task. MCP Data1 could set neither, so any resource it created was unusable for staffing. Both gaps are now closed.

- **Project roles** — Create Resource, Update Resource and Assign Resource to Task all take a **role** (by name or Id, checked against your active roles). Assign Resource to Task also applies the role to the project assignment it creates for you, which previously had none. Leave the role out and it uses the resource's own default, so the everyday case needs nothing extra.
- **1 new operation (34 → 35): Create Work Schedule** — sets a resource's standard working week: hours per weekday, with optional target utilization and holiday schedule. One per resource, and the weekly total is calculated by Klient rather than entered.
- **The result:** creating a person and putting them on a task is now a complete, three-step conversation — create the resource with a role, give them a working week, assign them.

A resource that still has no role now gets a plain explanation of what is missing instead of a raw Salesforce validation error.

### Assignment Status Follows Your Org

Assignment and schedule status was checked against a fixed list of *Pipeline, Soft Booked, Booked, Closed*. If your administrator had added a fifth status, one part of MCP Data1 would report it as valid and another would reject it. Status is now validated against **your org's own picklist** at the moment of the call, so a customized status works. The four standard values are unchanged for everyone else.

#### Upgrade Considerations

A drop-in update: replace the product file and restart your AI client, or rebuild and redeploy your container image on the hosted setup. Your sign-in carries over and there is nothing to re-authorize.

**Backward compatible** — every new input is optional and existing instructions keep working. The one deliberate behaviour change is that an imprecise task name now asks which task you meant instead of choosing one. If a saved prompt relied on a partial name, have it search first and pass the Id.

**For the Assignment skill:** its minimum supported version is now 1.2.0, and it no longer needs the general-purpose create tool at all — every operation it performs has a purpose-built one.

*Release 1.2.0 — September 2, 2026*
