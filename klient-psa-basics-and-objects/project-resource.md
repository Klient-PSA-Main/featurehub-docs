---
title: "Project Resource"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008vM7KAI"
keywords: "who can be assigned to projects, add a person to klient, resource record fields, placeholder resource for planning, bill rate and cost rate defaults, link a salesforce user to a resource, subcontractor without login, resource role team practice region, timesheet user checkbox, create a new resource, external resource record, resource for utilization tracking"
---

# Project Resource

> The Project Resource object (Krow__Project_Resources__c) represents a person or placeholder resource in Klient PSA. It stores default rates, roles, and organizational data for resource assignment, utilization tracking, a

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008vM7KAI)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Field Sets](#field-sets)
  - [Buttons & Components](#buttons-components)

    - [Delete Protection](#comp-delete-protection)
    - [Onboarding Wizard](#comp-onboarding)
    - [Upload Image](#comp-upload-image)
    - [Project Resource Record Page](#comp-record-page)

  - [Validation Rules](#validation-rules)

    - [Cost Rate Should Not Be Negative](#vr-cost-rate)
    - [Duplicate User](#vr-duplicate-user)

- [Related Articles](#related-articles)

---

# Project Resource Object - Klient PSA Basics

Project Resources are the central resource records in Klient PSA. Each record represents a person (or placeholder) who can be assigned to projects and tasks, log time, and be tracked for utilization.

---

# Description

The **Project Resource** object (`Krow__Project_Resources__c`) represents an individual resource within Klient PSA. It stores the resource's default billing and cost rates, organizational classification (team, practice, region, location), project role, and utilization settings. Project Resources serve as the foundation for resource management — they are linked to projects through **Project Assignments** and to tasks through **Task Assignments**.

A Project Resource can represent a real Salesforce User or a **Placeholder** resource used for planning purposes before a specific person is identified. The object supports integrations with external systems including Jira, Sage Intacct and QuickBooks.

​

## Good to know

- A Project Resource can optionally be linked to a **Salesforce User** record. A Salesforce User is only required for resources who will access Klient PSA. External resources, such as subcontractors, can exist without an associated User. A user can be associated to only one Project Resource.
- Project Resources are assigned to projects through **Project Assignments** (`Krow__Project_Assignment__c`) and to tasks through **Task Assignments** (`Krow__Task_Assignment__c`). A single Project Resource can participate in multiple projects simultaneously.
- Every resource requires a default **Project Role** (`Krow__Project_Role__c`) but can be assigned to projects using different roles.
- The **Bill Rate** (`Krow__Bill_Rate__c`) and **Cost Rate** (`Krow__Cost_Rate__c`) on the Project Resource serve as default rates for time tracking. These rates can be overridden at the Project Assignment level for project-specific pricing.
- **Placeholder** resources can be used for resource planning before a specific person is identified. A resource that is not linked to a Salesforce User can have a custom image, uploaded with the **Upload Image** action, to visually distinguish it in resource views. Once a real resource is available, the placeholder can be replaced on assignments.
- The **Timesheet User** (`Krow__Timesheet_User__c`) checkbox marks the people who fill in timesheets. When unchecked, the resource is automatically excluded from missing timesheet notifications, no holiday time is created for it, and managers cannot pick it in the timesheet resource list.
- **Utilization Start Date** (`Krow__Start_Date__c`) and **Utilization End Date** (`Krow__End_Date__c`) define the active period for utilization calculations, allowing accurate availability tracking for the resource's first and last periods. These dates also control the period for which holiday timesheets are created. The Utilization Start Date must be set before the resource is associated with a holiday schedule for this to take effect.
- A Project Resource can be classified by **Primary Team**, **Practice**, **Region**, and **Location** for organizational filtering and reporting.
- The **Active** (`Krow__Active__c`) checkbox controls whether the resource appears in resource lists and can be assigned to new tasks. Deactivating a resource does not remove existing assignments, but it does remove the resource's holiday time entries dated after its Utilization End Date (unless their timesheet is approved).
- **Resource Role Rates** (`Krow__Resource_Role_Rate__c`) allow setting different cost rates based on the role a resource plays on different projects.
- A Project Resource can also represent an **AI agent** rather than a person. Checking **AI Agent** (`Krow__AI_Agent__c`) marks the record as an agent identity, **Agent Developer Name** (`Krow__Agent_Developer_Name__c`) identifies which agent it belongs to (for example `TOUCHY1` or `PLANNY1`), and **Agent Instructions** (`Krow__Agent_Instructions__c`) holds the plain-English rules that agent follows as its global defaults. Create exactly one active resource per agent — if more than one exists, it is ambiguous which instructions apply.
- In Salesforce Classic, deleting a Project Resource that has Timesheets, Expense Reports, Time Off requests, Project Assignments or Task Assignments is blocked, and a message lists the linked records. A resource with none of these is deleted together with its team memberships. In Lightning Experience the standard Delete action is used, so this check does not apply there; the Onboarding Wizard’s Project Resources step runs the same check. A delete error in your company’s own words comes from automation in your org, not from Klient PSA (see Delete Protection).
- When a Project Resource is created with an **Organization**, a **Work Schedule** is created automatically from that Organization's weekly hours and Default Holiday Schedule. When it is created with a **Primary Team**, a matching **Project Resource Team** membership is created.

​

## Data Model

The Project Resource object is at the center of the resource management model. Below are its key related objects:

| **Related Object** | **API Name** | **Relationship** | **Description** |
| --- | --- | --- | --- |
| **Master-Detail Children** |  |  |  |
| Project Resource Skill | `Krow__Project_Resource_Skill__c` | Master-Detail | Skills and competencies assigned to the resource. |
| Resource Schedule | `Krow__Resource_Schedule__c` | Master-Detail | Dated overrides that replace the resource's Work Schedule for a specific date range. A resource may have any number of them, provided their ranges do not overlap. Used across capacity, availability, utilization, assignment scheduling, timesheets and time off, which resolve the governing schedule per calendar date. |
| Resource Role Rate | `Krow__Resource_Role_Rate__c` | Master-Detail | Role-specific cost rates for the resource. |
| Resource Utilization | `Krow__Resource_Utilization__c` | Master-Detail | Utilization data and metrics for the resource. |
| **Key Lookup Children** |  |  |  |
| Application | `Krow__Application__c` | Lookup | Applications linked to the resource. |
| Candidate | `Krow__Candidate__c` | Lookup | Resource candidacy records for staffing and resource requests. |
| Expense | `Krow__Expense_Krow__c` | Lookup | Expense records submitted by the resource. |
| Invoice Expense Item | `Krow__Invoice_Expense_Item__c` | Lookup | Invoice expense items associated with the resource. |
| Invoice Line Item | `Krow__Invoice_Line_Item__c` | Lookup | Invoice line items associated with the resource's billable work. |
| Klient Project | `Krow__Project__c` | Lookup (Resource Manager) | Projects on which the resource is the Resource Manager. |
| Klient Task | `Krow__Task__c` | Lookup (Task Assignment Owner) | Tasks on which the resource is the Task Assignment Owner. |
| Missing Timesheet | `Krow__Missing_Timesheet__c` | Lookup | Records tracking weeks where the resource has not submitted a timesheet. |
| Project Assignment | `Krow__Project_Assignment__c` | Lookup | Links the resource to specific projects with project-level assignments. |
| Project Assignment Utilization | `Krow__Project_Assignment_Utilization__c` | Lookup | Per-project utilization data for the resource. |
| Project Resource Team | `Krow__Project_Resource_Team__c` | Lookup | Additional team memberships for the resource beyond the primary team. |
| Project Timeline | `Krow__Project_Activity__c` | Lookup | Project timeline entries related to the resource. |
| Proposal Line | `Krow__Proposal_Line__c` | Lookup | Proposal lines that name the resource. |
| Task Assignment | `Krow__Task_Assignment__c` | Lookup | Maps the resource to tasks with scheduled hours, bill rates, and cost rates. |
| Team | `Krow__Team__c` | Lookup (Team Lead) | Teams on which the resource is the Team Lead. |
| Time Off | `Krow__Time_Off__c` | Lookup | Time off and vacation records for the resource. |
| Timesheet | `Krow__Timesheet__c` | Lookup | Weekly timesheet records for the resource's time entries. |
| Timesheet Detail | `Krow__Timesheet_Detail__c` | Lookup | Daily time entry details for the resource. |
| Timesheet Split | `Krow__Timesheet_Split__c` | Lookup | Individual time allocations within a timesheet, recording hours by project, task, and resource. |
| Vendor Expense Item | `Krow__Vendor_Expense_Item__c` | Lookup | Vendor expense items associated with the resource. |
| Vendor Line Item | `Krow__Vendor_Line_Item__c` | Lookup | Vendor line items associated with the resource. |
| Work Schedule | `Krow__Work_Schedule__c` | Lookup | Defines weekly work hours and availability patterns for the resource. |

The Project Resource itself looks up to **User**, **Project Role** (`Krow__Krow_Role__c`), **Primary Team** (`Krow__Team__c`), **Practice** (`Krow__Practice__c`), **Region** (`Krow__Region__c`), **Location** (`Krow__Location__c`), and twice to **Organization** (`Krow__Organization__c`): once as its Organization and once as its Vendor.

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Project_Resources__c | ***Project Resource*** | ***a0v*** | ***40*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Project Resource Name | Text(80) | The name shown in planners, assignment pickers and timesheets: usually the person’s name, or a descriptive name for a placeholder (for example "Senior Developer - TBD"). Resources created automatically for a user take the user’s full name. |
| `Krow__User__c` | User | Lookup(User) | The Salesforce user this resource represents; it is what lets the person log their own time and see their own assignments. Leave blank for placeholders and people without a Salesforce login. Each user can be linked to only one Project Resource: saving a second one for the same user is blocked. Changing the user moves the resource’s existing project and task assignments to the new user in the background.<br>⚙ **Setting: One resource per user; changing it re-points existing assignments to the new user** — [How it works](#calc-links) |
| `Krow__Project_Role__c` | Project Role | Lookup(Project Role) | The resource’s default role. Only active Project Roles can be selected. A new Project Assignment created without a role takes this one. It is also the role on holiday time lines, the fallback role on time entries, and how resource requests and planners match placeholders and resources by role.<br>⚙ **Setting: Default role for new assignments of this resource** — [How it works](#calc-rates) |
| `Krow__Active__c` | Active | Checkbox | Tick while the person works for you; untick when they leave. Inactive resources drop out of resource searches, assignment pickers, planners, timesheet approval lists, forecasts and missing-timesheet notifications, and cannot log time. Unticking also deletes the resource’s holiday time lines dated after the Utilization End Date (after today if blank), except on approved timesheets, so set that date first. Default: ticked.<br>⚙ **Setting: Unticking hides it from pickers, forecasts and notices and clears future holiday time** — [How it works](#calc-flags) |
| `Krow__External_Resource__c` | External Resource | Checkbox | Tick for contractors or consultants from outside your company. Only external resources’ logged time goes on vendor invoices and vendor payments for the resource’s Vendor (expenses count for every resource of that vendor). In the Sage Intacct resource sync, external resources are sent as contractors (IDs starting with C) rather than employees (E). Default: unticked.<br>⚙ **Setting: controls whether logged time counts toward vendor invoices and payments** — [How it works](#calc-vendor) |
| `Krow__Placeholder__c` | Placeholder | Checkbox | Tick for a stand-in resource, such as a role you have not staffed yet, used to plan work before a named person is chosen. Placeholders are listed separately from real people in the resource lookup and planners, their hours are not counted as available capacity, and no holiday time is created for them. They usually have no User; onboarding unticks Timesheet User when it creates one. Default: unticked.<br>⚙ **Setting: Marks a stand-in resource; changes how it is listed and counted in planning** — [How it works](#calc-flags) |
| `Krow__Placeholder_Custom_Image_Id__c` | Placeholder Custom Image Id | Text(25) | Holds the ID of the image uploaded with the Upload Image action, shown in planners, Gantt and assignment lists instead of a user photo. Uploading the image fills it; you do not normally type here. Mostly used for placeholders. |
| `Krow__Placeholder_Custom_Image__c` | Placeholder Custom Image | Formula(Text) | Shows the image uploaded for this resource. Blank when no image has been uploaded.<br>⚙ **Formula: image of the file in Placeholder Custom Image Id** |
| `Krow__Timesheet_User__c` | Timesheet User | Checkbox | Tick for people who fill in timesheets. When unticked, the resource is always left out of missing-timesheet notifications, whatever Exclude From Missing Timesheet says, no holiday time is created for them, and managers cannot pick them in the timesheet resource list. People can still open their own timesheet. Default: ticked.<br>⚙ **Setting: Unticked: no missing-timesheet notices or holiday time; hidden from timesheet lists** — [How it works](#calc-flags) |
| **Utilization & Scheduling** |  |  |  |
| `Krow__Start_Date__c` | Utilization Start Date | Date | The date the person starts working. Resource Utilization is only calculated from this date, so the first week or month counts only the days from this date on, and holiday time is only created for holidays on or after it. Leave blank if there is no start limit.<br>⚙ **Setting: Limits utilization and holiday time to dates on or after this date** — [How it works](#calc-util) |
| `Krow__End_Date__c` | Utilization End Date | Date | The person’s last working day. Resource Utilization stops at this date, so the last week or month counts only the days up to it, and holiday time is only created up to it. When you untick Active, holiday time lines after this date are deleted unless their timesheet is approved. Leave blank while the person is still employed.<br>⚙ **Setting: Limits utilization and holiday time to dates up to it; the cut-off when deactivating** — [How it works](#calc-util) |
| `Krow__Exclude_from_Utilization__c` | Exclude from Utilization | Checkbox | Tick to leave this resource out of the scheduled and all-resource Resource Utilization runs, for people whose utilization you do not track. Utilization records already created are not deleted and still show in reports, and you can still run utilization for this one resource on its own. Project Utilization is not affected. Default: unticked.<br>⚙ **Setting: Skips the resource in the scheduled and all-resource utilization runs** — [How it works](#calc-util) |
| **Hours & Time Tracking** |  |  |  |
| `Krow__Total_Weekly_Expected_Hours__c` | Total Weekly Expected Hours | Number(18, 2) | Hours this person should submit each week; a week logged below it is flagged as missing. If blank, the Work Schedule’s Total Hours is used. The Gantt uses it as weekly capacity.<br>⚙ **A Resource Schedule covering the week overrides it** — [How it works](#calc-missing) |
| `Krow__Exclude_From_Missing_Timesheet__c` | Exclude From Missing Timesheet | Checkbox | Tick to stop missing-timesheet emails and Missing Timesheet records for this resource. Resources that are not Timesheet Users, are inactive or have no active User are left out anyway, whatever this box says. Default: unticked.<br>⚙ **Setting: Ticked: no missing-timesheet emails or records for this resource** — [How it works](#calc-missing) |
| **Financial & Billing** |  |  |  |
| `Krow__Bill_Rate__c` | Bill Rate | Currency(18, 2) | The resource’s default hourly bill rate for new Project Assignments. A project Rate Card, and on task assignments the assignment’s or task’s own rate, take priority.<br>⚙ **Copied once to new assignments; changing it does not update existing ones** — [How it works](#calc-rates) |
| `Krow__Cost_Rate__c` | Cost Rate | Currency(18, 2) | The resource’s default hourly cost; it cannot be negative. A new Project Assignment takes the Resource Role Rate for its role first, then this rate.<br>⚙ **Copied once to new assignments; changing it does not update existing ones** — [How it works](#calc-rates) |
| `Krow__Vendor__c` | Vendor | Lookup(Organization) | The supplier company this resource works through. Only Organizations with Vendor ticked can be selected. Vendor invoices and vendor payments for that vendor include this resource’s expenses, and also its logged time when External Resource is ticked.<br>⚙ **Setting: Links the resource’s time and expenses to the vendor’s invoices and payments** — [How it works](#calc-vendor) |
| **Organization & Classification** |  |  |  |
| `Krow__Organization__c` | Organization | Lookup(Organization) | The company the resource belongs to. The linked user sees only public project templates with no Organization or the same one. It also sets the Sage Intacct accounting company.<br>⚙ **Creates the Work Schedule when the resource is created** — [How it works](#calc-links) |
| `Krow__Team__c` | Primary Team | Lookup(Team) | The resource’s main team, used to filter resources in planners and timesheet team lists. Klient PSA keeps the resource’s Project Resource Team records in step: the matching membership is marked Primary (created if needed) and the others lose the flag. Clearing the field removes the Primary flag from all of them.<br>⚙ **Setting: Keeps the Primary team membership in step** — [How it works](#calc-links) |
| `Krow__Practice__c` | Practice | Lookup(Practice) | The practice (business unit or department) the resource belongs to. Used to filter resources in the Resource Planner and when comparing resources. It does not change any calculation. |
| `Krow__Region__c` | Region | Lookup(Region) | The region the resource belongs to, usually set up in the Onboarding Wizard. Used to filter resources in the Resource Planner and Resource Request Planner and shown when comparing resources. Cleared if the Region record is deleted. |
| `Krow__Location__c` | Location | Lookup(Location) | The location the resource works from, usually set up in the Onboarding Wizard. Used to filter resources in the Resource Planner and Resource Request Planner and shown when comparing resources. Cleared if the Location record is deleted. |
| `Krow__External_ID__c` | External ID | Text(255) (External ID) | An identifier for this resource from another system, used to match records when importing or updating resources with a data loader (upsert). It is not unique, and Klient PSA never fills it in. |
| **AI Agent** |  |  |  |
| `Krow__AI_Agent__c` | AI Agent | Checkbox | Tick when the resource represents a Klient AI agent (such as TOUCHY1 or PLANNY1) rather than a person. The agent reads its global default settings from the resource that has this box ticked and its Agent Developer Name. Default: unticked. |
| `Krow__Agent_Developer_Name__c` | Agent Developer Name | Text(255) | The developer name of the agent this resource represents, for example TOUCHY1 or PLANNY1. Only relevant when AI Agent is ticked. Keep exactly one active resource per agent, or it is unclear whose instructions apply. |
| `Krow__Agent_Instructions__c` | Agent Instructions | Long Text Area(32768) | The agent’s global default rules, one per line, for example "exclude status: On Hold" for PLANNY1. The agent uses the first level with rules (Klient Task, Klient Project, then this resource) and never combines them. Needs AI Agent ticked. |
| **Integration Fields** |  |  |  |
| `Krow__Intacct_Contact_Name__c` | Intacct Contact Name | Text(50) | The name of the Sage Intacct contact created for this resource, used to update that contact on later syncs. Do not edit it by hand.<br>⚙ **Set by the Sage Intacct resource sync** — [How it works](#calc-accounting) |
| `Krow__Intacct_Employee_Id__c` | Intacct Employee Id | Text(20) | The resource’s Employee ID in Sage Intacct. While blank, the sync tries to create the employee; once filled, later syncs update it. Assignments are only sent to Intacct once it is filled.<br>⚙ **Set by the Sage Intacct resource sync** — [How it works](#calc-accounting) |
| `Krow__QB_Vendor_Id__c` | QB Vendor Id | Text(25) | The QuickBooks vendor that represents this resource when its expenses are sent to QuickBooks as bills, matched or created by resource name. Also links returning bills to the resource.<br>⚙ **Set by the QuickBooks expense sync** — [How it works](#calc-accounting) |
| `Krow__Jira_Username__c` | Jira User Id | Text(255) | The resource’s Jira account ID. The Jira integration uses it to set the assignee on tasks sent to Jira, to own tasks created from Jira issues, and to recognise the Jira project lead. It can also be typed in.<br>⚙ **Usually set by the Jira integration** |
| `Krow__Jira_Email_Id__c` | Depreciated | Text(255) | The resource’s Jira email address. Despite its label, the Jira integration still uses it, with Jira User Id, to recognise the lead of an imported Jira project, and fills it in when a lead is matched. Do not edit it by hand.<br>⚙ **Set by the Jira integration** |
| `Krow__Zendesk_Email__c` | Zendesk Email | Email | Legacy field from the retired Zendesk integration. No longer used. |
| `Krow__Zendesk_Member_Id__c` | Zendesk_Member_Id | Text(100) | Legacy field from the retired Zendesk integration. No longer used. |
| `Krow__Update_Accounting_System_Data__c` | Update Accounting System Data | Checkbox | Sage Intacct flag: ticked when a resource already in Intacct needs updating there, unticked once the update is sent. The scheduled Intacct sync sends only ticked resources. Default: unticked.<br>⚙ **Ticked when Active, Project Role or Organization changes on a resource in Sage Intacct** — [How it works](#calc-accounting) |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area(32768) | The outcome of the last send to your accounting system (Sage Intacct or QuickBooks): a success message or the error. Check it first when a resource is missing from the accounting system.<br>⚙ **Written by the Sage Intacct and QuickBooks syncs** — [How it works](#calc-accounting) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique identifier for this record, assigned automatically. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns this record. A resource created from Klient PSA’s New Project Resource page is owned by its creator. Project Resource sharing is Read Only by default, so ownership controls who can edit the record. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. Set automatically by Salesforce. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. Set automatically by Salesforce. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last changed, by a user or by Klient PSA automation such as an integration sync. Set automatically by Salesforce. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary change how Klient PSA treats the resource, or are filled in by Klient PSA. Two rules apply throughout:

- **Defaults are copied once.** Project Role, Bill Rate and Cost Rate are copied to a new assignment when it is created, and the Work Schedule is built from the Organization when the resource is created. Changing the resource later does not update what was already copied.
- **Integration fields belong to the sync.** Intacct Contact Name, Intacct Employee Id, QB Vendor Id, Update Accounting System Data and Sync Result are written by the Sage Intacct and QuickBooks integrations. Do not edit them by hand.

### 1. Active, Placeholder and Timesheet User

These three boxes decide where the resource appears and what is created for it.

| **Box** | **What changes** |
| --- | --- |
| Active unticked | Left out of resource searches and lookups, the resource and project planners, team lists and mass timesheet approval. Forecasts leave out its assignment schedules. No missing-timesheet notices or records. The person cannot log time. No holiday time is created. |
| Placeholder ticked | Listed in its own section of the resource lookup and resource request tools, with its scheduled hours totalled separately and its availability not added to available hours. Resource request searches match it by role only. No holiday time is created. Planners show its uploaded image instead of a user photo. |
| Timesheet User unticked | No missing-timesheet notices or records, whatever Exclude From Missing Timesheet says. No holiday time is created. Not listed when a manager or team picklist is used on the timesheet page (the person still sees their own timesheet). |

- **Deactivating clears future holiday time.** When Active changes from ticked to unticked, holiday time lines dated after the Utilization End Date (today if it is blank) are deleted, unless their timesheet is Approved. Set the Utilization End Date before you untick Active.
- **Utilization still runs for inactive resources** unless Exclude from Utilization is ticked (topic 2).

**Example.** Utilization End Date = 30 June; the resource is deactivated on 20 June. The holiday lines for 4 July and 25 December are deleted if their timesheets are not approved. A holiday line on 15 June is kept.

### 2. Utilization dates and Exclude from Utilization

Resource Utilization is worked out per week or month. Each period starts at the later of the period start and the Utilization Start Date, and ends at the earlier of the period end and the Utilization End Date. Periods wholly outside the dates get no record, and schedule hours outside them are not counted. Holiday time lines are only created for holidays between the two dates. A blank date sets no limit.

- **Exclude from Utilization** leaves the resource out of the nightly utilization schedules, the Run Utilization action for all resources and the delete-all action. Running utilization for this one resource ignores the box.
- **Old figures stay.** Existing Resource Utilization records of an excluded resource are neither recalculated nor deleted, so they still show in reports until you delete them. Project Utilization is not affected.

**Example.** Utilization Start Date = Wednesday 15 May, monthly utilization: the May record covers 15–31 May, so capacity and scheduled hours for 1–14 May are not counted.

**Example.** Utilization End Date = Tuesday 10 September, weekly utilization with weeks starting Monday: the week of 9 September counts only 9–10 September.

### 3. Missing timesheets

Missing-timesheet emails and Missing Timesheet records cover only resources that are Active, have Timesheet User ticked, have Exclude From Missing Timesheet unticked and have a User. For each week, the expected hours are:

| **Order** | **Expected hours come from** |
| --- | --- |
| 1 | The Resource Schedule covering that week, if there is one |
| 2 | Total Weekly Expected Hours |
| 3 | The Work Schedule’s Total Hours |

The week is flagged when the hours logged are below the expected hours, or when the timesheet is not Submitted or Approved. A week with no timesheet at all is always flagged. Missing Timesheet records use Total Weekly Expected Hours, else the most recent Work Schedule’s Total Hours.

**Example.** Total Weekly Expected Hours = 32, no Resource Schedule, 30 hours submitted: the week is flagged (30 < 32). With the field blank and a 40-hour Work Schedule, 38 submitted hours are also flagged.

### 4. Default role and rates on new assignments

When the resource is added to a project, the new Project Assignment takes whatever it does not already have from the resource:

| **Assignment field** | **Where the value comes from** |
| --- | --- |
| Role | The resource’s Project Role |
| Bill Rate | The resource’s Bill Rate; a Rate Card on the project replaces it with the Rate Card’s role rate |
| Cost Rate | A Resource Role Rate for the assignment’s role, else the resource’s Cost Rate |

- **Task assignments** use the resource’s Bill Rate only when neither the assignment nor the task’s rate gives one, and the Project Assignment’s cost rate before the resource’s.
- **Multi-currency:** the resource rate is converted to the project’s currency.
- **Copied once:** changing a rate on the resource later does not update existing assignments.

**Example.** Cost Rate = 80 and a Resource Role Rate for "Developer" = 90: a new Developer assignment gets **90**, a new Tester assignment gets **80**.

**Example.** Bill Rate = 150 USD, project in EUR, no Rate Card: the new Project Assignment gets 150 USD converted to EUR at that day’s rate. With a Rate Card on the project, the Rate Card’s role rate is used instead.

### 5. User, Primary Team and Organization

| **Field** | **What Klient PSA does** |
| --- | --- |
| User | On save, blocks a second Project Resource for the same user with the error "Project Resource record cannot have the same User twice." When the User is changed, every Project Assignment and Task Assignment of the resource is updated to the new user, as a background job, so it can take a short while. |
| Primary Team | On creation with a team, a Project Resource Team membership is created with Primary ticked. On change, the membership for the new team becomes Primary (created if missing) and every other membership loses Primary. Clearing the field removes Primary from all memberships. |
| Organization | When the resource is created, its Work Schedule is created from the Organization’s daily hours (Monday to Sunday) and Default Holiday Schedule. Changing the Organization later does not change that Work Schedule. |

Admins can pause the Primary Team updates for very large data volumes with the Disable Timesheet Trigger setting in Klient Trigger Settings; while it is ticked, team memberships are not kept in step.

**Example.** A resource with 3 Project Assignments and 12 Task Assignments is moved from user A to user B: all 15 assignments show user B once the background job finishes. The resource belongs to teams Sales and Delivery, with Sales Primary; setting Primary Team to Delivery makes Delivery Primary and Sales not Primary.

### 6. Vendor invoices and payments

Vendor invoices and vendor payments find every resource whose Vendor is that vendor, then those resources’ project assignments.

| **Resource** | **Expenses** | **Logged time** |
| --- | --- | --- |
| External Resource ticked | Included | Included |
| External Resource unticked | Included | Not included |

**Example.** Vendor *Acme Consulting* has two resources: Ana (External Resource ticked) with 10 hours and 200 of expenses, and Ben (unticked) with 8 hours and 50 of expenses. The vendor payment collects Ana’s **10 hours** and expenses of **250**; Ben’s 8 hours are left out.

### 7. Sage Intacct and QuickBooks

**Sage Intacct** (Sync Resources ticked in the Intacct Integration settings):

- **Creating.** Saving an active resource, or deactivating one, that has no Intacct Employee Id sends it to Intacct in two steps: a Contact built from the linked User’s name, email, phone and address (its name is stored in Intacct Contact Name), then an Employee linked to it (its ID is stored in Intacct Employee Id). If the employee step fails, the contact is deleted from Intacct, Intacct Contact Name is emptied and the error goes to Sync Result. A sync run from the Intacct utility also picks up every resource with a blank Intacct Employee Id.
- **Updating.** Update Accounting System Data is ticked on save when the resource has an Intacct Employee Id, is active (or is being deactivated) and Active, Project Role or Organization changed. The scheduled sync sends ticked resources, then unticks the box once Intacct confirms. If the sync fails, the box stays ticked and the resource is retried on the next run. Other changes, such as the User’s contact details or the Team, do not tick it.
- **Assignments** are only sent to Intacct for resources that have an Intacct Employee Id. External resources are sent with IDs starting with C, internal ones with E.

**QuickBooks:** when expenses are sent, the bill uses the resource’s QB Vendor Id. If it is blank, Klient PSA looks for a QuickBooks vendor with the resource’s name, or creates one, and stores its ID. Bills and purchases pulled from QuickBooks are matched to the resource by this ID.

**Sync Result** is overwritten on every run: for Intacct, "Last Synced Date : <date>" followed by the success message or "Error :- <Intacct message>"; for QuickBooks, "Record Synced Successfully." or the QuickBooks error.

**Example.** A resource with Intacct Employee Id EMP-104 moves from Organization UK to US: Update Accounting System Data is ticked. The scheduled sync sends the update, Intacct confirms it, the box is unticked and Sync Result shows "Last Synced Date : 2026-9-28" plus the success message. Changing only the resource’s Primary Team does not tick the box.

​

## Field Sets

### Resource Planner - Fields Below Resource Name

Controls which Project Resource fields appear in the info-icon tooltip and beneath the resource name on Resource Planner rows. By default it shows Project Role, Region, Practice, Location and Organization. Primary Team, Vendor, External Resource, Utilization Start Date, Utilization End Date, Bill Rate, Cost Rate and User can be added.

​

## Buttons & Components

### Delete Protection

In Salesforce Classic, the Delete button on a Project Resource runs a safeguard. If the resource has any Timesheets, Expense Reports, Time Off requests, Project Assignments or Task Assignments, the deletion is stopped and a message lists how many of each are linked; click OK to return to the record. If none exist, the resource is deleted along with its Project Resource Team memberships. In Lightning Experience the standard Delete action is used and this safeguard does not run. The **Onboarding Wizard**’s Project Resources step runs the same check before it deletes a resource.

Klient PSA’s message starts with “Your attempt to delete project resource could not be completed because it is associated with the following records” and lists the counts. If a delete fails with a message written by your company, typically after `FIELD_CUSTOM_VALIDATION_EXCEPTION`, the block comes from a flow or Apex trigger in your own org that runs when a Project Resource is deleted. This is true even when the error appears on Klient’s delete page (`KlientPreventProjectResourceDelete`): that page performs the delete, and your automation then stops it. Ask your Salesforce administrator to look in **Setup > Flows** for record-triggered flows on Project Resource that run when a record is deleted, and under **Setup > Object Manager > Project Resource > Triggers**. To stop using a resource without deleting it, uncheck **Active** (`Krow__Active__c`) instead.

​

### Onboarding Wizard

The Klient onboarding process includes a dedicated Project Resources step. It lets administrators create resources in bulk, setting the name, User, Project Role, Organization, Practice, Region, Location, External Resource and Active for each. Work schedules are set up in their own separate onboarding step.

​

### Upload Image

An action on the Project Resource record that opens a Change/Update image window for uploading a PNG or JPG image (100 x 100 px recommended) as the resource's placeholder picture. It only works for resources not linked to a Salesforce User; for others it shows a message that custom placeholder images can only be uploaded for resources without a user.

​

### Project Resource Record Page

The Lightning record page has Details, Related, Charts, Chatter, Activity and Klient Advisor tabs. The Charts tab shows three report charts for the resource: Resource Utilization by Month, Hours Logged vs Available by Month, and Scheduled vs Total vs Scheduled Billable vs Billable Hours by Month. The Klient Advisor tab gives quick access to Help Articles, Klient Advisory and Release Notes.

​

## Validation Rules

### Cost Rate Should Not Be Negative

The Cost Rate (`Krow__Cost_Rate__c`) value must not be negative. If a Cost Rate is entered, it must be zero or greater.

### Duplicate User

A Salesforce User can be linked to only one Project Resource. Saving a Project Resource with a User who is already on another Project Resource is blocked with the error "Project Resource record cannot have the same User twice." This check is built into Klient PSA rather than set up as a validation rule.

---

# Related Articles

[Project Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-roles-object-reference&tab=helparticle)
[Organization](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=organization-object-reference&tab=helparticle)
[Location](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=location-object-reference&tab=helparticle)
[Practice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=practices-object-reference&tab=helparticle)
[Region](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=region-object-reference&tab=helparticle)
[Team](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=team-object-reference&tab=helparticle)
