---
title: "Admin Foundations - eLearning"
type: "eLearning"
feature: "Admin Foundations"
category: "Klient PSA Basics"
published: "2026-12-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AuIfKAK"
keywords: "klient admin basics, set up klient users, deactivate a user safely, permission sets and licenses, console access, project resource setup for admins, work and holiday schedules, onboarding wizard, diagnose access issues, where configuration lives salesforce vs klient, admin responsibilities checklist"
---

# Admin Foundations - eLearning

> 25-minute course on Klient PSA administration foundations: configuration boundaries, the layered access model, license management, creating and deactivating users, Project Resources, schedules, diagnosis patterns, and a 

*eLearning · [Admin Foundations](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AuIfKAK)*

---

# Admin Foundations

**Klient PSA Admin Foundations**

This course introduces the core concepts and workflows behind Klient PSA administration, including configuration boundaries, access layers, user setup, and Project Resources. It provides a practical walkthrough of the foundational admin tasks used to manage Klient in Salesforce.

## In this course you'll learn

- Where configuration lives: Salesforce vs. the Klient PSA layer
- The layered access model: licenses, permission sets, and console access
- How to create and safely deactivate Klient users
- Key Project Resource fields, work and holiday schedules, and time off
- The five Klient permission set groups, and how to pick one for each persona
- How project assignments decide who can see and edit a project
- Resources without a Salesforce user: contractors, vendors and placeholders
- Project roles, default bill and cost rates, rate cards and Project Teams
- How to diagnose common admin issues and where to get help

## Welcome to Klient PSA Admin Foundations

This course is designed for Klient administrators responsible for setting up, maintaining, and supporting Klient PSA within their organization. It is suitable for both new administrators getting up to speed and existing admins who want to align on best practices and standard processes. It is the first course in the Klient PSA Admin track, which is made up of three courses designed to take you from core admin foundations to advanced configuration and governance.

By the end of this course, you'll understand how Klient PSA works and how to perform the core admin tasks required to manage users, resources, and access safely and consistently.

### Scope & Assumptions

This course focuses on **Klient administration**, not general Salesforce administration. It assumes basic familiarity with Salesforce navigation and core Salesforce concepts such as users and permission sets.

💡 **Tip:** *(for new Klient admins)* If you are setting up Klient for the first time, use this course alongside the Klient Onboarding Wizard, the in-app tool that guides initial Klient configuration.

## The Klient Administrator Role & Responsibilities

As a Klient administrator, your role sits at the center of how Klient is configured, accessed, and maintained across your organization. The checklist below outlines the **full scope of responsibilities Klient administrators typically own**, many of which are covered across the Klient PSA Admin track.

- ✅ Manage users, permissions, and licenses
- ✅ Configure and maintain core configuration
- ✅ Troubleshoot user access and usage issues
- ✅ Test configuration changes and new functionality before deploying
- ✅ Review release notes and deploy upgrades safely
- ✅ Document configuration, automations, and admin decisions for governance

## Salesforce vs Klient PSA: Where Configuration Lives

Klient PSA is a managed package installed on Salesforce. It extends the Salesforce platform by adding objects, interfaces, and logic for project management, resourcing, time tracking, and billing, while continuing to rely on Salesforce for core platform functionality.

The list below highlights which types of configuration belong in Salesforce and which are handled within the Klient PSA layer. Knowing where to make each type of change helps administrators keep the system simpler, more predictable, and easier to maintain over time.

- **Salesforce:** Users, Licenses, Permission Sets, Custom Settings, Page layouts, Email templates, Sandboxes, Automation
- **Klient PSA:** Projects, Project Resources, Time & Timesheets, Billing, Klient Config App and Onboarding Wizard

### Admin roles clarification

Klient administration can involve two different roles:

- A **Salesforce System Administrator** has access to Salesforce Setup and is responsible for tasks such as creating users, assigning Salesforce licenses, managing installed packages, and upgrading Klient.
- A **Klient Admin** is defined by the Klient Admin permission set group. Klient Admins can configure Klient using tools like the Klient Onboarding Wizard and Klient setup objects, but they do not automatically have access to Salesforce Setup unless they also hold a Salesforce System Administrator profile.

Depending on your organization, the same person may hold both roles, or these responsibilities may be split across different admins. Understanding where configuration lives is essential to avoiding conflicting changes and unnecessary complexity.

## Understanding Licenses and Access

Now that you understand where configuration is managed across Salesforce and Klient, the next step is understanding how users actually gain access to Klient and its interfaces.

Access to Klient is controlled through a layered access model. For a user to work in Klient successfully, every required layer must be in place. When access issues occur, they are usually caused by a missing or incomplete layer rather than an incorrect Klient configuration. *Click each section below to understand what each access layer controls and how it contributes to a user's ability to work in Klient.*

You can click any image in this course to enlarge it.

#### Salesforce License

A Salesforce license determines what a user can access on the Salesforce platform and is the foundation of all access. It must exist before any Klient access can be granted.

Users who work primarily in Klient typically use a **Salesforce Platform license paired with a Klient PSA license**. Users who also need access to Salesforce CRM objects such as opportunities and quotes require a **full Salesforce license** in addition to their Klient license.

Only users with a **Salesforce System Administrator profile** can access Salesforce Setup to create users, assign Salesforce licenses, manage installed packages, and upgrade Klient.

![Salesforce License](https://klient.com/wp-content/uploads/2026/07/salesforce-license.png)

#### Klient PSA License

A Klient PSA license allows a user to see and interact with Klient objects such as projects, tasks, and timesheets. This license can only be assigned once a Salesforce user exists.

Without a Klient PSA license, a user cannot work in Klient — even if they have a Salesforce license and a Project Resource.

![Klient PSA License](https://klient.com/wp-content/uploads/2026/07/klient-psa-license.png)

#### Klient Permission Sets

Klient access is controlled using **permission set groups**, not profiles. Permission sets determine what a user can see and do within Klient.

Most users are assigned the **Klient User** permission set group. Administrators responsible for configuring Klient are assigned the **Klient Admin** permission set group, which provides broader access to Klient objects and setup tools.

Assigning **Klient Admin** access should be intentional and limited to users responsible for administering Klient.

💡 **Tip:** Avoid creating custom permission sets to control access. Klient's out-of-the-box permission sets and permission set groups are designed to stay compatible with new features and upgrades. Custom permission sets may miss new permissions introduced in future releases, which can cause features to stop working after an upgrade.

![Klient Permission Sets](https://klient.com/wp-content/uploads/2026/07/klient-permission-sets.png)

#### Lightning Console Access (Platform users only)

Lightning Console apps are the preferred, high-productivity way to navigate Salesforce when working in Klient. Console apps keep related records—such as projects, tasks, resources, and timesheets—together in a single workspace using tabs and sub-tabs. This makes it much faster to move between records compared to opening multiple browser tabs.

Users with a **Salesforce Platform license** must be granted Lightning Console access to work in Klient. Users with a **full Salesforce license** already have console access and do not require this setup.

Klient provides **one console license for each Platform license provisioned**.

![Lightning Console Access](https://klient.com/wp-content/uploads/2026/07/lightning-console-access-1.png) ![Lightning Console Access — console app tabs](https://klient.com/wp-content/uploads/2026/07/lightning-console-access-2.png)

## Choosing a Permission Set Group for Each Persona

The access layers above mention two groups, Klient User and Klient Admin. Klient actually ships **five** standard permission set groups, each built for a persona. Start from the people, not from the permissions: list the personas in your organization (who configures Klient, who plans and logs time, who must not see rates, who only reads, who is a customer), then give each persona one of the five groups.

The screenshot below shows where you assign a group on a user.

![Salesforce Setup, Permission Set Group Assignments for user Ben Gray: Klient Admin under Enabled Permission Set Groups, and Klient User, Klient User No Currency, Klient User Read Only and Klient_Customer among the Available Permission Set Groups, with the Add and Remove arrows between the two lists](https://klient.com/wp-content/uploads/2026/11/admin-foundations-elearning-s1-permission-set-group-assignments.png)

*Click each group below to see who it is for.*

#### Klient Admin

- **Who it is for:** the trusted administrators who configure and maintain Klient day to day.
- **What they can do:** view and modify almost all Klient records, including every Klient Project, and set up shared data such as Teams.
- **Watch for:** they see all your financial information. Keep this group to the people who administer Klient.

#### Klient User

- **Who it is for:** most internal resources who use Klient every day: consultants, project managers, team leads.
- **What they can do:** the standard permissions to use Klient day to day: projects and tasks, timesheets, expenses and time off.
- **Watch for:** which projects they see depends on their project assignments, explained in the next lesson.

#### Klient User No Currency

- **Who it is for:** people who should not see sensitive financial information such as rates or margins.
- **What they can do:** almost everything Klient User can do, but no currency field is visible anywhere in the application.
- **Watch for:** this group has no access to Expenses. If these users file expense reports, the Klient Permission Set Groups article explains how to add that access.

#### Klient User Read Only

- **Who it is for:** people who consume the data without entering or changing anything, such as executives or external consultants.
- **What they can do:** read Klient records; they cannot modify any data.
- **Watch for:** Klient recommends also ticking Enable Read Only Mode Gantt and Enable Read Only Mode Resource Planner in the Klient User Configuration custom setting for these users.

#### Klient_Customer

- **Who it is for:** your own customers, as community users.
- **What they can do:** read-only access to project details, including invoices.
- **Watch for:** the community still has to be configured, and this group makes no Klient tab visible on its own.

📌 [Klient Permission Set Groups](https://krowsoftware.my.site.com/featurehub/article?urlName=Klient-Permission-Set-Groups) lists every permission set inside each group.

*A real use case: during implementation, the project champions get Klient Admin so they can try everything. Once they know how Klient works, the team maps each persona to its final group, and the champions who only run projects move to Klient User.*

## Who Sees Which Project: Access Comes From Project Assignments

The permission set group decides what a user can do with Klient objects. Which **projects** they see is decided record by record, and in Klient that comes from project assignments.

Klient recommends keeping Klient Projects **Private** in your organization-wide sharing settings. A project is then visible to:

- its **owner**
- the users of the **resources assigned to it**: when a project resource is assigned to a project, Klient automatically gives that resource's user read and edit access to the project and all its tasks (sharing reason **Project Contributor**)
- **Klient Admin** users, who can view all Klient Projects, and users with the System Administrator profile
- users above the owner in a Salesforce role hierarchy, if your organization uses one (Klient does not set one up)

So you do not add people to a project to share it with them: staffing them on it is what gives them access. Records that belong to the project, such as project assignments, project billings and baselines, follow the project's access.

Record access and permissions work together. A user with access to a project can edit it only if their permission set group allows editing, and a Klient User No Currency user still sees no currency field on the projects they can open.

To check who has access, click **Sharing** on the project. Each assigned user should be listed. The reason Project Contributor shows only on the project's Sharing Detail page in Salesforce Classic. If one is missing, the project owner or an administrator can click **Recalculate Sharing** on the project, which rebuilds that access from every project assignment that has an active user. Klient ships that button but does not put it on the project page layout, so an administrator adds it to the layout first.

![Sharing Detail of a Klient Project listing each assigned user with Read/Write access and the reason Project Contributor, the project owner with Full Access and the reason Owner, and a site guest user shared by a guest sharing rule](https://klient.com/wp-content/uploads/2026/11/admin-foundations-elearning-s2-project-sharing-project-contributor.png)

💡 **Tip:** Closing a project assignment (Status = Closed) removes that user's contributor access to the project and its tasks. Moving it back to another status gives the access back.

📌 [Who can access a Klient Project and its related records?](https://krowsoftware.my.site.com/featurehub/article?urlName=Who-can-access-a-Klient-Project-and-its-related-records) also covers timesheets, expenses and time off.

*A real use case: a consultant joins a project halfway through. The project manager adds her to the project team, and she can open the project and its tasks right away. Nobody touches sharing settings.*

## Checking and Managing Klient Licenses

Once users have the correct access layers in place, the Salesforce System Administrator needs to actively manage license usage. This includes reviewing how many licenses are available, identifying who is assigned a license, and ensuring licenses are freed up when users leave. This is also where newly purchased licenses become available for assignment. *Click through each slide below to learn more.*

#### Review Klient license usage

In Salesforce Setup, navigate to **Installed Packages → Klient PSA → Manage Licenses** to view Klient license details, including the total number of licenses purchased, how many are used, how many are available, and which users are currently assigned licenses.

💡 **Tip:** Periodically reviewing license usage helps prevent last-minute access issues when onboarding new users.

![Manage Licenses page for the Klient PSA installed package](https://klient.com/wp-content/uploads/2026/07/manage-licenses-page.png)

#### Purchasing additional Klient licenses

Klient licenses are purchased through the Klient Feature Hub using a self-serve process. If your organization runs out of Klient licenses, an authorized contact from your organization must complete this step before additional licenses can be assigned in Salesforce. To purchase licenses, navigate to: **Klient Feature Hub → avatar menu → My Products → Add License**, then follow the prompts to complete the request.

Once licenses are added, they automatically appear (typically within 24 hours) on the Manage Licenses page of the Klient PSA installed package and can be assigned to users.

💡 **Tip:** Not everyone in an organization can add licenses. Only contacts marked **Can Add Licenses** on your account are able to complete a purchase — anyone can browse My Products, but checkout is reserved for an authorized buyer. If you don't see the Add License option, check with your company's Klient primary contact to confirm who should manage license purchases. If your organization requires a purchase order for invoicing, inform the Klient team as early as possible.

![The Your Klient Licenses section of the My Products page on the Klient Feature Hub, showing platform licenses by type in three cards — 13 Klient PSA, 1 Lightning Console and 30 Customer Community — with the Add License button at the top right used to request additional licenses.](https://klient.com/wp-content/uploads/2026/08/featurehub-my-products-add-license.png)

## Creating a User in Klient

With the access model and license management in mind, managing users is one of the most frequent responsibilities of a Klient administrator. User management in Klient goes beyond creating or deactivating Salesforce users — it includes assigning the correct licenses and permissions and ensuring each user is properly represented in Klient so they can participate in planning, time tracking, and reporting. The process below outlines the standard steps for creating a new Klient user and setting them up to work successfully in Klient.

💡 **Tip:** Some organizations use [Salesforce User Access Policies](https://help.salesforce.com/s/articleView?id=platform.perm_user_access_policies.htm&language=en_US&type=5) to automate parts of user provisioning, such as assigning licenses or permission sets when users are created or deactivated. These approaches can help standardize access but should be carefully tested and are outside the scope of this course. If your organization uses User Access Policies, make sure they align with the steps outlined below.

#### Step 1: Create the Salesforce user and set approval fields

Create the user and assign the appropriate Salesforce license and profile. On the same user record, populate the **Manager** and **Delegated Approver** fields, which control how timesheets, time off requests, and expenses route for approval in Klient.

*Salesforce Setup → Users → New*

![Create the Salesforce user — Setup, Users, New](https://klient.com/wp-content/uploads/2026/07/setup-users-new.png)

#### Step 2: Assign the Klient PSA license

After saving the user, assign a Klient PSA license so the user can access Klient objects.

*Users > Click on user name > Managed Packages > Assign Licenses*

#### Step 3: Assign Klient permission sets group

Assign the appropriate Klient permission set group, such as Klient User or Klient Admin, based on the user's role.

*Users > Click on user name > Permission Set Group Assignments > Edit Assignments*

#### Step 4: Assign Lightning Console access (Platform users only)

- Salesforce license users automatically have access to Console apps
- Assign a Lightning Console license (provided with Klient Platform licenses): *Users > Click on user name > Permission Set License Assignments > Edit Assignments > Check the Lightning Console box > Save*
- Create a permission set for the *Lightning Console User* system permission: *Users > Permission Sets > New > Name & save > System Permissions > Edit > Check the Enabled box for Lightning Console User > Save*
- Assign the newly created Lightning Console User permission set

#### Step 5: Create the Project Resource

Create a Project Resource record linked to the user. This step enables the user to be scheduled, log time, and be included in utilization and reporting.

*App Launcher > Project Resources > New*

💡 **Tip:** Completing these steps in order helps avoid partial access and hard-to-diagnose issues. One exception: during the initial Klient onboarding, Project Resources are often created first using the Klient Onboarding Wizard, while most Salesforce users are created and linked to Project Resources just in time for go-live.

![Create the Project Resource](https://klient.com/wp-content/uploads/2026/07/project-resources-new.png)

## Key Project Resource Fields to Review

When Project Resources are misconfigured, issues often appear in scheduling, time tracking, or utilization. Here are the key fields administrators should review and why they matter. *Click each numbered marker on the image to see what it controls.*

![Key Project Resource Fields to Review](https://klient.com/wp-content/uploads/2026/07/project-resource-fields-hotspots.png)

**User** — Links the Project Resource to the Salesforce user. If this link is missing or incorrect, the user may have access to Klient but will not appear correctly in planners, task assignments, or reporting.

**Organization** — Determines which work schedule is applied **at the time the Project Resource is created** and is also used for reporting and tracking. If this field is missing during creation, a work schedule will not be automatically generated, and adding the organization later will not retroactively create one. The Project Resource still saves without an Organization, so nothing on the form stops you from leaving it blank. Missing or incorrect values commonly result in availability and scheduling issues.

**Project Role** — Defines the **default role** used when assigning the resource to projects and tasks. While this default can be overridden on individual assignments, it must be set on the Project Resource and is used as the starting point for assignment behavior and rate logic.

**Active** — Controls whether the resource is considered active in Klient. If a Project Resource is inactive, it will **not appear in planners, search results, or assignment picklists**, even if the user has access and licenses. This is a common cause of "the user exists but can't be assigned" issues.

**Timesheet User** — Controls whether the resource is allowed to log time.

**Utilization Start / End Date** — Controls when the resource should be included in utilization calculations. These fields are especially important when a resource starts or leaves mid-period. Incorrect dates often result in misleading utilization metrics.

- **User** — Links the Project Resource to the Salesforce user. If this link is missing or incorrect, the user may have access to Klient but will not appear correctly in planners, task assignments, or reporting.
- **Organization** — Determines which work schedule is applied **at the time the Project Resource is created** and is also used for reporting and tracking. If this field is missing during creation, a work schedule will not be automatically generated, and adding the organization later will not retroactively create one. The Project Resource still saves without an Organization, so nothing on the form stops you from leaving it blank. Missing or incorrect values commonly result in availability and scheduling issues.
- **Project Role** — Defines the **default role** used when assigning the resource to projects and tasks. While this default can be overridden on individual assignments, it must be set on the Project Resource and is used as the starting point for assignment behavior and rate logic.
- **Active** — Controls whether the resource is considered active in Klient. If a Project Resource is inactive, it will **not appear in planners, search results, or assignment picklists**, even if the user has access and licenses. This is a common cause of "the user exists but can't be assigned" issues.
- **Timesheet User** — Controls whether the resource is allowed to log time.
- **Utilization Start / End Date** — Controls when the resource should be included in utilization calculations. These fields are especially important when a resource starts or leaves mid-period. Incorrect dates often result in misleading utilization metrics.

## Work Schedules, Holiday Schedules, and Time Off: How They Work Together

Availability, scheduling, and utilization in Klient rely on three closely related concepts: Work Schedules, Holiday Schedules, and Time Off. Each serves a distinct purpose, and all three influence planning and reporting in different ways. Because these elements are used in forward-looking calculations, gaps or misalignment can quickly result in inaccurate availability, over-allocations, or misleading utilization. *Click each section below to understand what each concept controls and what Klient administrators should watch for.*

#### Work Schedules

Work schedules define a resource's expected working hours and are a core input for planning and utilization calculations in Klient. Each Project Resource must have **one and only one** work schedule, which determines when that resource is considered available for work.

If a work schedule does not reflect a resource's actual working pattern, availability, scheduling, and utilization will be inaccurate across planners and timesheets.

#### Holiday Schedules

Holiday schedules define non-working days, such as public holidays, and are applied through work schedules. They prevent work from being scheduled on holidays and automatically generate holiday entries on timesheets.

Holiday schedules must be maintained **ahead of time** based on how far into the future your organization plans work. If projects are scheduled months in advance and holidays are added later, previously scheduled work may remain allocated on those dates, requiring manual correction. Keeping holiday schedules aligned with your planning horizon helps avoid over-allocations and downstream schedule cleanup.

#### Time Off

Time off represents planned absences such as vacation or sick leave and is recorded through **Time Off Requests**. Approved time off appears on timesheets and is factored into availability and utilization calculations.

Unlike work schedules and holiday schedules, time off is **user-specific** and not managed globally by administrators, but it still plays an important role in accurate planning and reporting.

💡 **Tip:** For detailed, user-focused guidance on logging time off, refer learners to the *Logging Your Time Off in Klient PSA* eLearning course.

## Resources Without a Salesforce User: Contractors, Vendors and Placeholders

So far every resource in this course had a Salesforce user. Many do not need one. A Salesforce user is only required for people who log in to Klient. Contractors, vendors' staff, customers you plan work for, and roles you have not staffed yet can all be Project Resources with the **User** field left blank. You can still plan them, schedule them, assign them to tasks and see them in the resource planner, without a licence.

### Set up a resource without a user

- Leave **User** blank.
- Give it a **Work Schedule**. A task assignment cannot be saved for a resource without one.
- Give it a default **Project Role**, or set the role on its project assignment. A task assignment needs a role.
- Untick **Timesheet User** if nobody will log time for it. It is then left out of missing-timesheet notifications and gets no holiday time.
- For a contractor from outside your company, tick **External Resource** and set **Vendor** to the company they work through. Their logged time then goes on that vendor's vendor invoices and vendor payments.

What a resource without a user cannot do: log their own time or see their own assignments. Someone on your team does that for them. If an external person must log in, for example to log their own time, they need a Salesforce user: a community user with the Klient_Customer permission set group.

### Placeholder resources

A placeholder stands in for a role you have not staffed yet, such as a Developer who is not anyone yet. Tick **Placeholder** on the resource. It is assigned and scheduled exactly like a real person, so the plan carries realistic hours before the staffing decision is made. Placeholders are listed separately in the resource lookup and the planners, their hours are not counted as available capacity, and no holiday time is created for them. Like anyone else, they need a work schedule.

Klient's own convention names them with a (P) prefix, such as (P) Developer. When the real person is known, you **swap** the placeholder for them, and the schedule and role move across intact. Placeholders work best inside project templates, swapped for named people once the project is created.

![Placeholder Project Resource (P) Developer with Project Role Developer, Placeholder ticked, Timesheet User unticked, the User field blank and one Work Schedule in its related lists](https://klient.com/wp-content/uploads/2026/11/admin-foundations-elearning-s3-placeholder-project-resource-scaled.png)

📌 [Can I assign tasks to a client who has no Salesforce license?](https://krowsoftware.my.site.com/featurehub/article?urlName=assign-tasks-resource-without-salesforce-license) and 📌 [Can I staff a role before I know who will fill it?](https://krowsoftware.my.site.com/featurehub/article?urlName=skill-assignment1-placeholder-resources)

*A real use case: a firm subcontracts its design work. The admin creates each designer as a Project Resource with no user, External Resource ticked and the design agency as Vendor. Project managers plan and assign them like staff, log their hours for them, and the agency's vendor invoice picks up the time.*

## Project Roles: What You Bill, Not Job Titles

Every Project Resource has a default **Project Role**, as you saw in the key fields. Now for what a role actually means.

A Project Role is **the role you bill the customer for**. It is not a job title and it is not a skill. The role decides the rate: a senior consultant can be billed as a Project Manager on one project and as a Consultant on another. Define your roles as the lines your customers see on a rate sheet, and keep job titles and skills elsewhere.

### Several roles on one project

A resource can hold each role once per project, through one project assignment per role. When the same person bills at two different rates on one project, give them two project assignments, one per role:

- When a resource with no project assignment is added to a task, Klient creates one with their default Project Role.
- For another role, add a second project assignment for that resource on the project with the other role.
- On each task, in the **Assigned Resources** list of the task's Schedule tab, click the resource's **Role** and pick the role. That list only offers the roles of the resource's project assignments on the project. The task assignment then uses that project assignment's rates.

![Schedule tab of the task Customer to Provide documentation with the role list open for Roxanne Green, offering only the roles of her project assignments on the project: Trainer, Engagement Lead (selected) and Project Manager](https://klient.com/wp-content/uploads/2026/11/admin-foundations-elearning-s4-task-schedule-select-role.png)

💡 **Tip:** When people hold several roles on the same task, turn on **Enable Multiple Project Roles** in the Klient Timesheet Configuration custom setting. A Project Role column then appears on My Timesheets, so each row says which role the hours were worked in.

📌 [Project Role](https://krowsoftware.my.site.com/featurehub/article?urlName=project-roles-object-reference) and 📌 [Why can't I pick a different role for a resource on a task's Schedule tab?](https://krowsoftware.my.site.com/featurehub/article?urlName=task-assignment-role-dropdown-limited)

*A real use case: Maya leads a project and also builds part of it. She has one project assignment as Project Manager and one as Developer. On the planning tasks she is the Project Manager, on the build tasks the Developer, and each hour she logs is billed at the right rate.*

## Default Bill and Cost Rates: Set Them Before the First Project

The role decides which rate applies. The rates themselves start on the Project Resource.

Each Project Resource has a **Bill Rate** and a **Cost Rate**. They are defaults: when a project assignment is created, it copies them. From then on, the **project assignment** is where the rates live. Its Bill Rate and Cost Rate govern the revenue and cost of every hour the resource logs on that project, and its Scheduled Revenue is Total Schedule Hours × Bill Rate.

Set the defaults **before** the first projects are created, because:

- the rates are **copied once**. Changing a resource's rates later does not update the project assignments it already has.
- assignments appear sooner than you think: the New Project page creates one for the project owner and one for each contributor you pick.
- an assignment with no bill rate has **no scheduled revenue**, so planned revenue is missing from the start.

Where the copied rates come from:

- **Bill Rate:** the resource's Bill Rate, replaced by the project's rate card rate for the role when there is one (next lesson).
- **Cost Rate:** the resource's rate for that role if one is set (a Resource Role Rate), otherwise the resource's Cost Rate.

Either rate can be changed on a project assignment when a contract needs it, without touching the defaults. Changing it re-rates the resource's time on that project that is not approved yet; approved time keeps its rate.

![Details of the Project Resource Jenny Red showing her default Cost Rate USD 120.00 and Bill Rate USD 175.00 next to her Project Role Business Analyst](https://klient.com/wp-content/uploads/2026/11/admin-foundations-elearning-s5-project-resource-bill-cost-rate.png)

💡 **Tip:** If finance has no final rates yet, give every resource one default bill rate and cost rate now and refine them later, rather than leaving them blank.

📌 [How are Bill Rates assigned for Timesheets and Invoices?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-are-Bill-Rates-assigned-for-Timesheets-and-Invoices) and 📌 [Project Assignment](https://krowsoftware.my.site.com/featurehub/article?urlName=project-assignment-object-reference)

*A real use case: before go-live, the admin imports every resource with a default bill and cost rate. The first projects are created with assignments that already carry rates, so scheduled revenue and cost are right from the first week.*

## Rate Cards: Optional, and Only for the Bill Rate

The previous lesson said a rate card can replace a resource's default bill rate. Here is when to use one.

A **Project Rate Card** is a reusable list of bill rates, one per Project Role. You put it in the **Rate Card** field of a Klient Project, and one rate card can serve many projects. When a project assignment is created, or its role changes, its Bill Rate is taken from the rate card line for that role. If no line matches, the resource's own Bill Rate is used.

- **Rate cards are optional.** You can create projects without one and set the bill rate on each project assignment. Use rate cards where your rates are standard; where rates depend on each contract, set them on the project assignments instead.
- **A rate card only sets the bill rate.** The cost rate always comes from the resource.
- **Tick Active.** A rate card created from its record page starts inactive, and an inactive rate card sets no bill rates. Rate cards created in the Onboarding Wizard are active already.
- **Changing the rate card on a project** recalculates the rates on that project's assignments and on its time that is not approved yet. Editing the rates **inside** a rate card does not update existing project assignments.

![Project Rate Card 2026 Standard Rate Card with Active ticked and its Project Rate Card Roles related list giving one bill rate per Project Role, such as Project Manager USD 200.00, Developer USD 175.00 and QA USD 125.00](https://klient.com/wp-content/uploads/2026/11/admin-foundations-elearning-s6-project-rate-card-roles-scaled.png)

📌 [Project Rate Card](https://krowsoftware.my.site.com/featurehub/article?urlName=project-rate-card-object-reference)

*A real use case: a firm sells most work at list rates and a few large accounts at negotiated rates. It keeps one standard rate card for every regular project, and for the negotiated contracts it leaves the rate card blank and enters the agreed bill rates on each project assignment.*

## Project Teams: Staff a Group in One Step

With roles and rates in place, the last set-up step speeds up staffing. When the same group of people works on many projects, group them in a **Team**.

A Team has a **Team Name**, an optional **Team Lead** and members. To create teams, open **Teams** from the App Launcher; you need the Klient Admin permission set group. A resource can belong to several teams and has one **Primary Team**, which you can set on the Project Resource.

Once a team exists:

- **On a new project**, select the team in the **Project Team** field of the New Project page. Klient creates a project assignment for every member.
- **On a task**, in the Schedule tab of the Task Side Panel, type the team name in Add Resource and select the result marked (Team). Klient creates a task assignment for each active member not already on the task, and a project assignment for anyone not yet on the project. If the task has no owner, the Team Lead becomes the task owner.
- **In the Resource Planner**, filter by team to see its members.

After that, each assignment is independent: changing or removing one member's assignment does not affect the rest of the team.

![New Project page with the team Project Managers (Team) selected in the Project Team field, below the Project Name and Project Owner fields](https://klient.com/wp-content/uploads/2026/11/admin-foundations-elearning-s7-new-project-team.png)

📌 [Create and Manage Teams](https://krowsoftware.my.site.com/featurehub/article?urlName=Create-and-Manage-Teams)

*A real use case: an implementation firm runs every onboarding project with the same four-person squad. The admin creates an Onboarding Team once, and each new onboarding project is staffed by picking that team on the New Project page.*

## Deactivating Users Safely

When users leave the organization or no longer need access, deactivating them correctly is just as important as creating them correctly. The steps below outline the safe, recommended order for deactivating users in Klient without losing data or blocking license reuse.

💡 **Tip:** Deactivating a Salesforce user without removing the Klient license is the most common cause of license shortages.

#### Step 1: Deactivate the Salesforce user

Disable the user in Salesforce to prevent login access and stop new activity.

*Setup > Users > Click on user name > Edit > Uncheck the 'Active' box > Save*

![Deactivate the Salesforce user](https://klient.com/wp-content/uploads/2026/07/deactivate-salesforce-user.png)

#### Step 2: Remove the Klient PSA license

Manually remove the Klient license so it can be reassigned to another user.

*Setup > Users > Click on user name > Managed Package > Click on 'Remove' next to Klient PSA.*

![Remove the Klient PSA license](https://klient.com/wp-content/uploads/2026/07/remove-klient-license.png)

#### Step 3: Update the Project Resource

Mark the Project Resource inactive and review or close any future assignments if needed.

*App Launcher > Project Resources > Click on resource name > Pencil icon > uncheck 'Active' box > Save*

![Update the Project Resource](https://klient.com/wp-content/uploads/2026/07/update-project-resource.png)

#### Step 4: Confirm Timesheets and Approvals

Ensure there are no pending timesheets, time off requests, or approval requests that require action.

## Common Admin Questions & How to Diagnose Them

Klient administrators are often asked to investigate when something doesn't work as expected. While the symptoms may look different, most issues follow a small number of familiar patterns. *Review each scenario, then reveal the most likely cause and what to check first as a Klient administrator.*

#### A user has access but doesn't appear in planners or task assignments.

This typically means the Project Resource is inactive, or missing a work schedule. Even with the correct licenses and permissions, users will not appear in planners without a properly configured Project Resource.

#### We're out of Klient licenses, but people have left the company.

This usually happens when Salesforce users were deactivated but their Klient licenses were not removed. Klient licenses must be manually removed before they can be reused, even if the Salesforce user is inactive.

#### Utilization looks incorrect or unexpectedly high/low.

Utilization issues are often caused by incorrect work schedules, missing holiday schedules, or incorrect utilization start or end dates on Project Resources. Review expected hours and confirm dates reflect when the resource actually started or stopped working.

#### A user can log time but can't submit or get approvals.

This is commonly related to missing or incorrect **Manager** or **Delegated Approver** fields on the Salesforce user. Approval behavior frequently depends on these fields being populated correctly.

#### Scheduling looks wrong around holidays.

This usually indicates that holiday schedules are missing, outdated, or not correctly linked through work schedules. Holiday schedules should be maintained ahead of time to ensure accurate availability and utilization. When a holiday is added after work has already been scheduled on that date, the existing assignments typically remain in place, causing the resource to appear overallocated and requiring manual schedule adjustments.

#### A user can see some projects but not the one they work on.

Project access comes from project assignments. Check that the user's resource has a project assignment on that project and that it is not Closed. On the project, click **Sharing**: the user should be listed (the reason Project Contributor shows on the Sharing Detail page in Salesforce Classic). If not, click **Recalculate Sharing** (an administrator first adds this button to the project page layout).

#### The bill rate on a project assignment is not the resource's default bill rate.

This is expected when the project has a rate card with a line for the assignment's role: the rate card sets the bill rate. The cost rate still comes from the resource. If this contract needs a different rate, edit it on the project assignment.

#### A project assignment shows no scheduled revenue.

The assignment has no bill rate: the resource had no default bill rate and the project has no rate card line for the role. Set the rate on the project assignment, and set default rates on the resource for its next assignments.

#### I can't pick a different role for a resource on a task.

The role list on a task's Schedule tab only offers the roles of that resource's project assignments on the project. Add a second project assignment for the resource with the other role, then pick it on the task.

## Getting Help & Working With Klient

Klient administrators have several channels for getting help and working with Klient. *Click each section below to understand when to use each one.*

#### Contact Klient Support

Use Klient Support when something isn't working as expected or requires investigation by the Klient team. Typical reasons to contact Support:

- Errors or unexpected behavior
- Access or license issues that don't match your configuration
- Questions that require confirmation or troubleshooting

**KLARA is your first line of support.** On the Feature Hub **Support** page, chat with KLARA and describe the issue — she answers instantly, or opens a support case for you with full context if she can't. Your team's cases are tracked on the same page under **Your cases**.

💡 **Tip:** KLARA cannot accept images yet, so attachments take two steps: chat with KLARA to open the case, then find it under **Your cases**, open it, and drop your screenshots or files into the **Attached files** section.

You can also email [support@klient.com](mailto:support@klient.com).

#### Use the Klient Feature Hub

The Klient Feature Hub is your central hub for self-service and ongoing administration. Use the Feature Hub to:

- Read release notes and understand what's changing
- Access documentation and best practices
- Track existing support cases
- Purchase additional Klient licenses from My Products (for authorized contacts)

Log in to the Feature Hub here: 👉 [https://krowsoftware.my.site.com/featurehub/](https://krowsoftware.my.site.com/featurehub/)

![The Support page on the Klient Feature Hub with the KLARA panel headed "KLARA is your first line of support" and a Chat with KLARA to open a new case button, above a note explaining the two-step flow for attachments: chat with KLARA to open the case, then find it under Your cases and drop files into the Attached files section.](https://klient.com/wp-content/uploads/2026/08/featurehub-support-klara-first-line.png)

#### Ask KLARA for quick admin guidance

KLARA is Klient's AI assistant, designed specifically to help administrators work faster and with more confidence. KLARA can help you:

- Answer "How do I…?" admin questions
- Understand how specific configuration options work
- Get quick explanations of concepts like Project Resources, utilization, or schedules
- Find the right documentation or next step without leaving your workflow

💡 **Tip:** KLARA is best for guidance and learning. If something needs investigation or action, use Klient Support instead.

![KLARA — Klient's AI assistant](https://klient.com/wp-content/uploads/2026/07/klara-assistant.png)

Why is documenting configuration and admin decisions considered a best practice for Klient administrators?

- To speed up the user creation process
- To support continuity, reduce risk, and maintain consistent governance
- To simplify license management and user access
- To automatically enforce configuration rules in Klient

Documenting configuration and admin decisions supports continuity, reduces operational risk, and maintains consistent governance. It helps future administrators understand why decisions were made and prevents conflicting or accidental changes over time.

Which of the following control how work is planned, tracked, or billed and are typically managed in Klient rather than Salesforce? Select ALL the correct answers.

- Users
- Permission Sets
- Projects
- Project Resources
- Timesheets
- Billing
- Sandboxes

Projects, Project Resources, Timesheets, and Billing are managed in Klient because they control how work is planned, tracked, utilized, and billed. Salesforce manages platform access and infrastructure such as users, licenses, and Setup configuration, while Klient owns PSA behavior.

A user with a Salesforce license and a Project Resource can work in Klient even if they do not have a Klient PSA license.

- True
- False

Access to Klient objects requires a Klient PSA license. A Salesforce license provides platform access, and a Project Resource enables participation in planning and time tracking, but without a Klient PSA license the user cannot access Klient functionality.

Which step is most commonly skipped when onboarding a new user, resulting in the user having access but being unable to fully participate in Klient?

- Assigning a Salesforce profile
- Assigning a Klient PSA license
- Creating the Project Resource
- Assigning permission sets

Licenses and permission sets grant access, but participation in scheduling, time tracking, and utilization depends on a correctly configured Project Resource.

Match each symptom to the access or configuration layer most likely responsible.

- A user can log in to Salesforce but cannot see Klient Projects tab or My Timesheets tabMissing Klient license or permission set
- A user has access but does not appear in planners or task assignmentsMissing or inactive Project Resource
- Utilization numbers look unexpectedly high or lowIncorrect work schedule or utilization dates

Most Klient issues are caused by missing configuration rather than system errors. Distinguishing access issues from configuration issues is a core admin skill.

Put the steps for safely deactivating a Klient user in the right order.

- Deactivate Salesforce user
- Remove Klient PSA license
- Update Project Resource
- Confirm timesheets and approvals

Deactivating the Salesforce user, removing the Klient license, updating the Project Resource, and confirming timesheets ensures access is removed, licenses are freed, and data remains intact.

Why should Klient administrators maintain holiday schedules ahead of time rather than updating them reactively?

- Because holiday schedules directly affect future availability, scheduling, and utilization
- Because holiday schedules are required for billing
- To prevent users from submitting timesheets
- To reduce the number of Project Resources

Holiday schedules are used in forward-looking calculations for availability, scheduling, and utilization. If they are not maintained ahead of time, planning and reporting will be inaccurate before the issue is noticed.

Match each persona to the standard Klient permission set group that fits it.

- The administrator who configures and maintains KlientKlient Admin
- A consultant who plans and logs time every dayKlient User
- A team member who must not see rates or marginsKlient User No Currency
- An executive who reads the data but never changes itKlient User Read Only
- A customer following their project in your communityKlient_Customer

Start from the personas in your organization and give each one of the five standard groups.

A new consultant with the Klient User group cannot open the project she was just told to work on. What should you check first?

- Give her the Klient Admin permission set group
- Whether her resource has an open project assignment on that project
- Whether the project has a rate card
- Whether her Project Resource has a Primary Team

With Klient Projects kept Private, being assigned to a project is what gives a user read and edit access to it and its tasks.

A subcontractor who never logs in to Klient must be planned and assigned to tasks. What do you set up?

- A Salesforce user with a Platform licence and the Klient User group
- A Project Resource with User left blank, a work schedule and a default Project Role
- Nothing: only people with a licence can be planned
- A placeholder resource that is never swapped

A Salesforce user is only needed by people who log in. A resource without a user can be planned and assigned; it needs a work schedule and a role, and someone on your team logs time for it.

A resource has a default Bill Rate of 120 and Cost Rate of 70, with no separate rate per role. The project's rate card has a Consultant line at 150. What does a new Consultant project assignment for this resource get?

- Bill Rate 150, Cost Rate 70
- Bill Rate 120, Cost Rate 70
- Bill Rate 150, Cost Rate 150
- No rates until someone enters them

The rate card sets the bill rate for the role. A rate card never sets the cost rate: that always comes from the resource.

Maya works on one project both as Project Manager and as Developer, at different rates. How do you set this up?

- Change her default Project Role each time she switches work
- Give her two project assignments on the project, one per role, and pick the role on each task
- Create a second Project Resource for her
- Put both rates in her job title

A resource can hold each role once per project, through one project assignment per role. The task's Schedule tab then lets you pick which role she plays on that task.

Which of these are good reasons to set default bill and cost rates on resources before creating the first projects? Select ALL the correct answers.

- New project assignments copy the rates once; later changes to the resource do not update them
- An assignment with no bill rate has no scheduled revenue
- The New Project page creates assignments for the owner and the contributors straight away
- A rate card cannot be used without them

Defaults are copied when an assignment is created, so set them before assignments exist. A rate card is optional and only replaces the bill rate.

## Congrats on Completing This Course!

You've completed **Klient PSA Admin Foundations**. You now understand the core concepts every Klient administrator needs, including how Klient works on Salesforce, how access and licensing are structured, and why Project Resources are central to planning, time tracking, and utilization.

This course gives you the mental model and baseline knowledge required to administer Klient safely and consistently. With this foundation in place, you're ready to move beyond understanding *how Klient works* and into shaping *how it works for your organization* over time. Next in the admin track:

- **Klient PSA Admin Configuration** focuses on how to configure core Klient objects, tailor Klient to your delivery and billing model, and understand the downstream impact of configuration choices.
- **Klient PSA Ongoing Admin & Upgrades** focuses on staying current with Klient, understanding releases, testing and adopting new functionality safely, and maintaining long-term system health and governance.

Together, these courses support confident, long-term ownership of Klient as your business evolves.

## Additional Resources

Every resource linked in the lessons, plus a few more. Have a question this course didn't answer? Ask your organization's Klient administrator, or chat with KLARA, the Klient assistant, on the [Feature Hub Support page](https://krowsoftware.my.site.com/featurehub/support).

📌 Knowledge article

- [Salesforce User Access Policies](https://help.salesforce.com/s/articleView?id=platform.perm_user_access_policies.htm&language=en_US&type=5) (Salesforce article)
- 📌 [Create a Klient User](https://krowsoftware.my.site.com/featurehub/article?urlName=How-to-Onboard-a-Klient-User)
- 📌 [Klient Permission Set Groups](https://krowsoftware.my.site.com/featurehub/article?urlName=Klient-Permission-Set-Groups)
- 📌 [Project Resource](https://krowsoftware.my.site.com/featurehub/article?urlName=project-resource-object-reference)
- 📌 [Work Schedule](https://krowsoftware.my.site.com/featurehub/article?urlName=work-schedule-object-reference)
- 📌 [Holiday Schedule](https://krowsoftware.my.site.com/featurehub/article?urlName=holiday-schedule-object-reference)
- 📌 [Time Off](https://krowsoftware.my.site.com/featurehub/article?urlName=time-off-object-reference)
- 📌 [Who can access a Klient Project and its related records?](https://krowsoftware.my.site.com/featurehub/article?urlName=Who-can-access-a-Klient-Project-and-its-related-records)
- 📌 [Can I assign tasks to a client who has no Salesforce license?](https://krowsoftware.my.site.com/featurehub/article?urlName=assign-tasks-resource-without-salesforce-license)
- 📌 [Can I staff a role before I know who will fill it?](https://krowsoftware.my.site.com/featurehub/article?urlName=skill-assignment1-placeholder-resources)
- 📌 [Project Role](https://krowsoftware.my.site.com/featurehub/article?urlName=project-roles-object-reference)
- 📌 [Why can't I pick a different role for a resource on a task's Schedule tab?](https://krowsoftware.my.site.com/featurehub/article?urlName=task-assignment-role-dropdown-limited)
- 📌 [How are Bill Rates assigned for Timesheets and Invoices?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-are-Bill-Rates-assigned-for-Timesheets-and-Invoices)
- 📌 [Project Assignment](https://krowsoftware.my.site.com/featurehub/article?urlName=project-assignment-object-reference)
- 📌 [Project Rate Card](https://krowsoftware.my.site.com/featurehub/article?urlName=project-rate-card-object-reference)
- 📌 [Create and Manage Teams](https://krowsoftware.my.site.com/featurehub/article?urlName=Create-and-Manage-Teams)
