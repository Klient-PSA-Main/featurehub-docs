---
title: "Clone Template Project API"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000003LBBKA2"
keywords: "clone template project api, create project from template, invocable apex project, flow create klient project, insert task templates, clonetemplateprojectapi, project template automation, task template api, programmatically create project, process builder project, task template start date, cascade task dates, relative start days, reschedule tasks, insert task template start date"
---

# Clone Template Project API

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000003LBBKA2)*

---

##### Table Of Contents

- [Description](#XPaACAiSUOd)
- [Parameters](#XPaACAFaYOG)

  - [Good to Know](#XPaACAOaRef)
  - [How Task Dates Are Set](#TaskDatesSet)

- [Return Parameters](#XPaACAn5ll4)

---

# Clone Template Project API

## Description

The **CloneTemplateProjectAPI** invocable Apex Action can be used in a flow or a process builder to create a new Klient Project from an existing template or to insert single or multiple Task templates into a new or an existing Klient Project.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000KvvXW&d=%2Fa%2FN3000002WFUD%2FKYh6Ww6uBDM3On1v_vuiSIUFQcnlbLoPWmpyNF2tz_E&asPdf=false)

​

## Parameters

| API Name | Parameter | Description | Data Type | Value Format | Required for Project Template | Required for Task Template |
| --- | --- | --- | --- | --- | --- | --- |
| Account_Record_Id | Account Id | The Account associated with the new Klient Project. | Text | Variable | No | No |
| CurrencyIsoCode | Currency ISO Code | The Currency of the new Klient Project | Text | 3-letter code | No | No |
| Linked_Field_Object_API | Linked Field Object API | Not used by the API. To link a record, **Project Linked Field API** and **Linked Field Record Id** are enough. | Text | Object API Name | No | No |
| Linked_Field_Record_Id | Linked Field Record Id | The Id of the record you wish to link to the new Klient Project. | Text | Salesforce Record ID | No | No |
| New_Project_Id | New Project Id | The Id of the Klient Project record in which you wish to insert Task Templates. | Text | Salesforce Record ID | No | Yes |
| New_Project_Name | New Project Name | The name of the new Klient Project | Text | Max 80 characters | No | No |
| Project_Account_Field_API | Project Account Field API | ​ | Text | Lookup Field API Name | No | No |
| Project_Linked_Field_API | Project Linked Field API | The API name of the Klient Project lookup field in which you want to insert the record specified under Linked Field Record Id. | Text | Lookup Field API Name | No | No |
| ProjectOwnerId | Project Owner Id | The User defined as the owner of the new Klient Project. | Text | Variable | No | No |
| taskTemplateProjectIds | comma separated task template project ids | The Id of one or several Klient Projects to use as Task Templates within the new Klient Project. | Text | If multiple Klient Project Ids are specified, they must be comma-separated, without spaces. E.g. “1111111,2222222,3333333”. It does not support using a Collection variable.<br>***Note:** The API does not check whether these projects are marked as Task Templates.* | No | Yes |
| Template_Project_Id | Template Project Id | The Id of the Template Project used to create the new Klient Project. | Text | Variable | Yes | No |

### Good to Know

- There is no Global Template setting. The API accepts the Id of any Klient Project as the **Template Project Id** or in **taskTemplateProjectIds**, whether or not the project is marked as a template. Within cloning, the **Project Template**, **Public Project Template** and **Task Template** checkboxes only decide which projects Klient offers in its own template lists, such as the Project Import Wizard.
- If no **New Project Id** is specified, the API will generate a new Klient Project from the selected template.
- If you pass a **Template Project Id** and task template Ids without a **New Project Id**, the new Klient Project takes the template's project details and is linked to it, but only the tasks from the task templates are added; the template's own tasks are not copied.
- If a **New Project Id** is included, the API does not create a new Klient Project from a template. Instead, it only inserts the specified task templates into the specified project.
- You can link a record of a standard or custom object to your Klient Project (e.g. an Opportunity) by specifying the two following parameters:

  - **Project Linked Field API**: API name of the Klient Project lookup field from which the record is linked.
  - **Linked Field Record Id**: Id of the specific record

- To insert task templates, you only need to specify values for the **New Project Id** and **taskTemplateProjectIds** parameters.

  - To add multiple task templates, enter a comma-separated list of all desired Klient Project Ids under **taskTemplateProjectIds**.

- The API maintains the integrity of your project plan including assignees, placeholders, and dependencies between tasks. **Tasks**, **Task Assignments**, **Project Assignments** (and their respective assignees), and predecessors from the specified Task Templates are copied over to the new and existing project.

### How Task Dates Are Set

- The API has no start date parameter. Tasks inserted from task templates are scheduled from the **Project Start Date** of the Klient Project they are inserted into, or from today if that project has no start date.
- Each task starts the number of days after that date given by its **Relative Start Days** field on the task template. These are working days, unless both the project and the task include weekends. A task with no Relative Start Days value starts on the project start date.
- Each task keeps the duration it has in the task template.
- To start a project plan on a specific date, create the Klient Project with that **Project Start Date** first, then call the API with its Id in **New Project Id** and your task templates in **taskTemplateProjectIds**.
- *Example: in a project starting Monday 2 November, a 2-day task with no Relative Start Days runs 2–3 November, and a 5-day task with Relative Start Days = 5 runs 9–13 November.*

**Important:** when a project is created from a template, or a task template is added to an existing project, the tasks do not automatically move to the right spot given their dependencies. The dependencies are copied, but a task can end up starting before the task it depends on. To fix this, open the project in the Workspace and click **Reschedule Tasks** in the toolbar; the dependencies then move each task to its expected spot. Alternatively, set **Relative Start Days** on the tasks in the task template so they are placed correctly as they are inserted.

## Return Parameters

This API has no return parameters.

## Good to Know: Errors

- The API runs in the background, returns nothing to the flow and does not report errors. If no project is created, check that the user running the flow can create Klient Projects and edit the fields being set (such as Name, Owner, Account and Currency), and that no validation rule or required field blocks the new record.
- When a full clone from a Template Project Id fails part-way, the error is added to the new Klient Project's **Description**.
