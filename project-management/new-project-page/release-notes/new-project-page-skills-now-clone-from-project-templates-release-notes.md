---
title: "New Project Page - Skills Now Clone from Project Templates - Release Notes - 51.7"
type: "Release Notes"
feature: "New Project Page"
category: "Project Management"
published: "2026-08-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACzBKAW"
keywords: "project template, task skill, skill certification, project import wizard, template cloning, TaskTemplateCloneService, release notes, 51.7, new project page, resource allocation, skill-based scheduling"
---

# New Project Page - Skills Now Clone from Project Templates - Release Notes - 51.7

> Release 51.7 update: Task skills (Task_Skill__c records) now automatically copy from project template tasks to new project tasks during template-based project creation.

*Release Notes · [New Project Page](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACzBKAW)*

---

Release 51.7 — Update

# New Project Page: Task Skills Now Clone from Project Templates

Skill requirements on template tasks automatically copy to new project tasks during template-based project creation

#### What's New

When you create a new project from a project template, any task skills assigned to the template's tasks now automatically copy to the corresponding tasks on the new project. Previously, the template cloning operation copied tasks, task teams, task checklists, project sections, and parent-child relationships — but skipped task skills, forcing users to manually re-add skill requirements after every template-based project creation.

## What Changed

### Skills Cloned Alongside Tasks

**Behavior change:** The template cloning operation (`TaskTemplateCloneService`) now includes a **Clone Task Skills** step. After cloning tasks from the source template, the service automatically copies every `Task_Skill__c` record (which links a `Skill_Certification__c` to a `Krow_Task__c`) from the template tasks to the corresponding new project tasks. The new `cloneTaskSkillsSync` method runs in both the synchronous cloning path and the asynchronous queueable path, so skills are populated whether the project is created via the Project Import Wizard on the New Project page or through bulk template-based project creation.

**Why it matters:** Skill requirements drive resource allocation across Klient PSA. Downstream features — including the Resource Search typeahead on the Task Side Panel, skill-based resource recommendations, and scheduling filters — rely on `Task_Skill__c` records to surface the right resources for each task. With skills now carried over from templates, project managers no longer have to re-enter skill requirements on every template-based project, and resource allocation works correctly from the moment the project is created.

### Where to See It

| Entry Point | Behavior |
| --- | --- |
| **New Project Page → Project Import Wizard** | Select a template that contains tasks with skills → Save. Open any cloned task's *Skills* tab in the Task Side Panel — the skills carry over. |
| **Programmatic / Flow-based template cloning** | Any flow, Apex, or automation that calls `TaskTemplateCloneService` (sync or async) now produces tasks with cloned `Task_Skill__c` records. |

## Upgrade Considerations

#### No Configuration Changes Required

This update activates automatically on upgrade. No new custom settings, permission sets, or admin configuration are required. The cloning behavior is governed by existing field-level security on `Task_Skill__c` — users running template-based project creation must have **Create** permission on `Task_Skill__c.Krow_Task__c` and `Task_Skill__c.Skill_Certification__c` (enforced via `ESAPI.accessController`). Users who already had permission to create tasks from templates will typically already have these permissions.
