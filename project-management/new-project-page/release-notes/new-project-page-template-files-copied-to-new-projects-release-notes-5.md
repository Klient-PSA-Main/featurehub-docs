---
title: "New Project Page - Template Files Copied to New Projects - Release Notes - 51.11"
type: "Release Notes"
feature: "New Project Page"
category: "Project Management"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Au49KAC"
keywords: "new project page, project template, template files, clone project from template, copy files, project creation, Klient PSA, Salesforce project management"
---

# New Project Page - Template Files Copied to New Projects - Release Notes - 51.11

> Files attached to a project template are now copied onto every project created from that template, as independent copies that do not duplicate on re-clone.

*Release Notes · [New Project Page](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Au49KAC)*

---

Release 51.11 — Update

# New Project Page: Template Files Copied to New Projects

**What changed:** Files attached to a project template are now copied onto every project created from that template. Previously the template's tasks and field values carried over but its files did not, so teams had to re-attach the same starter documents to each new project by hand.

- Files attached to a project template are copied to the new project automatically, wherever a project is created from a template — the New Project page, the project board, the batch clone, and the Clone Template Project API.
- Each file is copied as an independent document. Editing or deleting it on the new project leaves the template's file untouched.
- Files are matched by name, so creating another project from the same template does not produce duplicates.
- Attachments already copied as before; that behavior is unchanged.

#### 🚨 Upgrade Considerations 🚨

- Files already attached to your existing project templates will start copying into new projects created from them. There is no setting to turn this off — review your templates and remove any file that should not reach a customer-facing project.
- The person creating the project needs permission to create Files. Without it, the project is still created and the file copy is skipped without an error.

**Learn more:** [New Project Page Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095RtKAI)

*Release 51.11 — August 20, 2026*
