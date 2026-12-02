---
title: "Project Gantt - Presets"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA3RCAU"
keywords: "gantt presets, save gantt view, gantt columns, critical path toggle, gantt scale days weeks months, gantt display preferences, share gantt preset, gantt chart view, project timeline preset, reduce gantt clicks, saved gantt layout"
---

# Project Gantt - Presets

> Apply pre-configured views to control the appearance of the Project Gantt display without having to reset preferences each time the Gantt is loaded. Quickly and easily create, edit, and toggle between your own preset vie

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA3RCAU)*

---

## Table of Contents

[Create a Preset](#Create_Presets)
[Use Presets](#Use_Presets)
[Modify a Preset](#Modify_Presets)
[Rename a Preset](#Rename_Presets)
[Delete a Preset](#Delete_Presets)

[Share a Preset](#SharePreset)
[Configuration Consideration(s)](#Configuration_Considerations)

Project Gantt Presets control the appearance of the Project Gantt display. Presets are per-User and allow you to save any combination of the these attributes:

- Visible columns
- Column Width
- View (Grid, Chart, or Default)
- Scale (Days, Weeks, Months, or Default)
- Task Filter
- Critical Path (On/Off)
- Expand/Collapse All

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMCH&feoid=00N1P00000A2Spm&refid=0EM4z000000lcs3)

### [**Create a Preset**]

1. From the Project Gantt, create the desired view
2. Click **Presets**, **Save As**
3. Enter a **Name **in the Save View modal, click **Save**

![Presets_2.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMCH&feoid=00N1P00000A2Spm&refid=0EM4z000000lcsr) ![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMCH&feoid=00N1P00000A2Spm&refid=0EM4z000000lctk)

```
**Note**: When Presets are in use, Toggle Baseline and Toggle Slack Time are disabled.
```

### [**Use Presets**]

1. From the Project Gantt, click **Presets **and select the desired option
2. Klient reloads the Gantt per Preset parameters

### [**Modify a Preset**]

1. From the Project Gantt using the target Preset, adjust the update the view as desired
2. Click **Presets**, then **Save**

### [**Rename a Preset**]

1. From the Project Gantt using the target Preset, click **Presets**, **Rename**
2. Enter a new Name in the Rename Preset modal, click **Save**

### [**Delete a Preset**]

1. From the Project Gantt using the target Preset, click **Presets**, **Delete**
2. Klient displays the Delete Preset modal to confirm, click **Delete **to remove the Preset

### [**Share a Preset**]

1. From the Project Gantt using the target Preset, click Presets, Share.
2. Klient displays the Share Preset modal to choose who can see the preset. select the option and click save to share the Preset.

### [**Configuration Consideration(s)**]

**Lightning Web Components (LWC):**

1. KlientFilterSection
2. KlientFilterComponent

To add this feature, permissions must be granted to the object and all fields.
**Object: **Krow__Klient_Presets__c
**Classes:**

1. KlientFilterComponentController
2. KlientFilterComponentControllerTest
3. Gantt2Ctrl
4. GanttDataProviderHandler

**Visualforce Pages:**

1. Gantt2
2. GanttDataProvider

**Version: **39.403 and above
