---
title: "Accounting Seed Accounting Integration Quick Start Guide"
type: "Quick Start Guide"
feature: "Accounting Seed Accounting Integration"
category: "Accounting Connectors"
published: "2026-06-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGUvKAO"
keywords: "Accounting Seed, send to accounting seed, sync project, sync invoice, quick start, accounting integration"
---

# Accounting Seed Accounting Integration Quick Start Guide

> Sync your first project, tasks, and invoice from Klient PSA to Accounting Seed in three steps.

*Quick Start Guide · [Accounting Seed Accounting Integration](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGUvKAO)*

---

Quick Start Guide

# Accounting Seed Accounting Integration

Sync your first project, tasks, and invoice from Klient PSA to Accounting Seed. Before you start, confirm with your administrator that the integration has been enabled and that the Accounting Seed fields have been added to your Project and Invoice layouts.

### In This Guide

- [1. Turn On Syncing for a Project](#sync-project)
- [2. Confirm Your Tasks Are Synced](#confirm-tasks)
- [3. Post an Invoice and Check the Result](#post-invoice)
- [4. Quick Reference](#quick-reference)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Turn On Syncing for a Project

### Flag a project to sync to Accounting Seed

1. Open the **App Launcher** and go to **Projects**
2. Open the project you want to sync to Accounting Seed
3. Check the **Send to Accounting Seed** field on the project
4. Click **Save**

When you save, Klient creates a matching project in Accounting Seed automatically. The project's **Accounting Seed Id** field is populated with a reference to the new Accounting Seed record.

Q1

Pending capture

**Title:** Send to Accounting Seed checkbox on a Klient project record

**Alt:** Project record showing the Send to Accounting Seed checkbox enabled

**Filename:** Q1.png

**Location:** App Launcher → Projects → open a project

## 2. Confirm Your Tasks Are Synced

### Check that project tasks reached Accounting Seed

Project tasks sync to Accounting Seed as project tasks when they are created on a project that has **Send to Accounting Seed** checked.

1. Open your project's tasks in Klient
2. For each task, check that the **Accounting Seed Id** field is populated, which confirms a matching Accounting Seed project task was created

#### Important

Tasks sync at the moment they are created while the project's **Send to Accounting Seed** flag is set. If you enabled the flag after some tasks already existed, those earlier tasks will not sync automatically. Ask your administrator for help syncing existing tasks before invoicing.

## 3. Post an Invoice and Check the Result

### Post the invoice and confirm the sync

1. Generate and post an invoice for the project as you normally would
2. Open the posted invoice
3. Review the **Accounting Seed Billing Id** field. When it contains a value, the invoice was created in Accounting Seed as a billing record
4. Review the **Accounting Seed Message** field. A success message confirms the sync; an error message describes what to fix

You have now synced a project, its tasks, and an invoice to Accounting Seed. Repeat step 1 for any other projects you want to keep aligned with your accounting records.

## 4. Quick Reference

| Action | How |
| --- | --- |
| Sync a project | Check **Send to Accounting Seed** on the project and save |
| Confirm a task synced | Check the task's **Accounting Seed Id** field is populated |
| Confirm an invoice synced | Check the **Accounting Seed Billing Id** and **Accounting Seed Message** fields on the invoice |

## 5. Troubleshooting

### Common Issues

#### Issue: An invoice shows an error in the Accounting Seed Message field

**Cause:** A configuration value, such as the Account Code on a Billing Type, is not set correctly, or the project's tasks were not synced before the invoice was posted.

**Solution:**

1. Read the error in the **Accounting Seed Message** field, which describes what to fix
2. Contact your administrator, or see the Admin Guide troubleshooting section

#### Issue: A project task did not appear in Accounting Seed

**Cause:** The task was created before **Send to Accounting Seed** was checked on the project.

**Solution:**

1. Confirm the project's **Send to Accounting Seed** field is checked
2. Ask your administrator to help sync tasks that were created before the flag was set
