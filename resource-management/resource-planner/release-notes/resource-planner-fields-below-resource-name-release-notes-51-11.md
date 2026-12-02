---
title: "💡 Resource Planner - Fields Below Resource Name - Release Notes - 51.11"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000Fj01KAC"
keywords: "resource planner, resource attributes, field set, project resource fields, Salesforce resource planning, Klient PSA resource planner, resource role region practice location organization"
---

# 💡 Resource Planner - Fields Below Resource Name - Release Notes - 51.11

> Admins choose which Project Resource fields appear beneath each resource's name and in the resource row tooltip on the Resource Planner, using a field set.

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000Fj01KAC)*

---

Release 51.11 — Update

# Resource Planner: Choose the Fields Shown Below a Resource Name

**What changed:** Administrators now decide which Project Resource fields appear beneath each resource's name on the Resource Planner, so planners see the attributes that matter to them — role, region, practice, and more — without leaving the planning grid.

- Pick the fields from the **Resource Planner - Fields Below Resource Name** field set on **Project Resource**. No code and no development work required.
- The fields you choose render as a **Label: Value** line under the resource name, and in the tooltip that opens from the information icon on the resource row.
- Available in both the **Group by Resource** and **Group by Role** views.
- Fields a planner is not allowed to read are left out automatically, so each person only sees the resource attributes their permissions allow.

**Where it appears:** the selected fields render on a single line directly under each resource name in the planner grid. Where the line is too long for the column it is shortened with an ellipsis — click the information icon (ⓘ) on that resource's row to see every selected field in full, as **Label: Value** pairs.

![Resource Planner grid where the resource Blake Gurpreet shows the configured Project Resource fields on a line beneath the name, highlighted and labelled NEW IN 51.11, with that same resource's information icon tooltip open alongside listing Project Role Integrator, Region Asia Pacific, Practice Managed Services, Location Remote and Organization Klient PSA as Label colon Value pairs](https://klient.com/wp-content/uploads/2026/08/resource-planner-fields-below-resource-name-tooltip-51-11.png)

#### 🚨 Upgrade Considerations 🚨

- The field set ships with **Project Role**, **Region**, **Practice**, **Location**, and **Organization** already selected, so resource rows display these attributes as soon as you upgrade.
- In the **Group by Resource** view this line takes the place of the role line that previously appeared under the resource name. Project Role is included by default, so the role remains visible.
- To change or remove the attributes, go to **Setup → Object Manager → Project Resource → Field Sets** and edit **Resource Planner - Fields Below Resource Name**. Removing every field restores the original role-only line.

**Learn more:** [Resource Planner Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xu9KAA)

*Release 51.11 — August 20, 2026*
