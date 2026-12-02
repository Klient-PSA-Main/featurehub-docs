---
title: "Klient Insights - Admin Guide"
type: "Admin Guide"
feature: "Klient Insights"
category: "Reports & Analytics"
published: "2026-12-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caIb0AI"
keywords: "Salesforce dashboards, PSA dashboards, Klient PSA reporting, project portfolio dashboard, resource utilization dashboard, professional services analytics, Salesforce SOQL dashboard builder, Klient Insights error, IntersectionObserver is not a constructor, Error during LWC component connect phase, Component Error has occurred, Lightning Web Security, Lightning Locker"
---

# Klient Insights - Admin Guide

> Set up Klient Insights in Klient PSA: dashboard permission sets, the tab, dashboards on record pages in App Builder, week and fiscal settings, template data needs and troubleshooting.

*Admin Guide · [Klient Insights](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caIb0AI)*

---

Admin Guide

# Klient Insights

Set up Klient Insights dashboards in Klient PSA: who gets access, where the tab appears, how to put a dashboard on any Salesforce record page, and how to fix the messages users and admins may see.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Manage Dashboards Across the Org](#manage)
- [3. Data, Security and Limits](#data-security)
- [4. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

### Step 1: Give People the Right Access

â–¼

**Why:** Decides who can only read dashboards, who can build and share them, and who manages everyone's.

Klient Insights has three permission sets. The Klient permission set groups already include them, so users who hold a Klient group need nothing more.

| Permission set | Who it is for | Already in permission set group |
| --- | --- | --- |
| **Klient PSA - Dashboards Viewer** (`Krow__Klient_Dashboard_Viewer`) | People who only read. They open the Klient templates and the dashboards shared with them. They cannot create, save or share dashboards. | **Klient User Read Only** (`Klient_User_Read_Only`) |
| **Klient PSA - Dashboards Creator** (`Krow__Klient_Dashboard_Creator`) | Everything in Viewer, plus creating, editing, deleting and sharing their own dashboards, and changing dashboards shared with them as Editor. | **Klient User** (`Klient_User`) and **Klient User No Currency** (`Klient_User_No_Currency`) |
| **Klient PSA - Dashboards Admin** (`Krow__Klient_Dashboard_Admin`) | Everything in Creator, plus **View All** and **Modify All** on Klient Dashboards, to manage, share or clean up anyone's dashboards. | **Klient Admin** (`Klient_Admin`) |

**If your users hold a Klient permission set group:**

1. Navigate to **Setup â†’ Users â†’ Permission Set Groups**.
2. Open the Klient group that matches the person (for example **Klient User**), click **Manage Assignments**, then **Add Assignment**.
3. Select the users and click **Assign**.

**If your org assigns permission sets one by one:**

1. Navigate to **Setup â†’ Users â†’ Permission Sets**.
2. Open one of the three **Klient PSA - Dashboards** permission sets. A user needs only one of them.
3. Click **Manage Assignments**, then **Add Assignment**, select the users and click **Assign**.

Users also need a Klient PSA license: **Setup â†’ Installed Packages â†’ Klient PSA â†’ Manage Licenses â†’ Add Users**. You can add the Klient PSA - Dashboards permission sets to permission set groups of your own.

**Good to know:** sharing a dashboard with someone as **Editor** lets them save changes only if they also hold Creator or Admin. A person who holds only Viewer can open an Editor share but cannot save it.

![Setup Permission Sets list showing Klient PSA - Dashboards Viewer, Creator and Admin](https://klient.com/wp-content/uploads/2026/10/klient-insights-dashboards-permission-sets-scaled.png)

### Step 2: Add the Klient Insights Tab to Other Apps

â–¼

**Why:** Lets people open Klient Insights from the apps they already work in.

The **Klient Insights** tab (`Krow__Klient_Insights`) is already in the **Klient PSA** and **Klient Tab** apps. The three permission sets make the tab visible. Do this step only for another app.

1. Navigate to **Setup â†’ Apps â†’ App Manager**.
2. Find the app, click the row menu and choose **Edit**.
3. Open **Navigation Items**, move **Klient Insights** to **Selected Items**, and click **Save**.

Saved dashboards open on their own Klient Dashboard record page, in a subtab when the app uses console navigation. The Klient Dashboard object has no tab of its own: people reach dashboards through the Klient Insights tab or a copied link.

### Step 3: Put a Dashboard on a Record Page

â–¼

**Why:** Shows one dashboard right on a project, account or person, already filtered to that record.

1. Open a record of the object you want (for example a Project or a Project Resource), click the gear icon and choose **Edit Page**.
2. In the **Components** list, find **Klient Insights** and drag it onto the page.
3. Set the properties below. **Dashboard** is required.
4. Click **Save**. If the page is new, click **Activation** and assign it as the org default, or to the apps and profiles that should use it.

| Property | What to enter |
| --- | --- |
| **Dashboard** (required) | A Klient template key (for example `budget`) or a saved Klient Insights dashboard's Id. The Id is in the dashboard's address: `/lightning/r/Krow__Klient_Dashboard__c/<Id>/view`. |
| **Record filter** | The dashboard filter that takes this record's Id (for example `projectId`). Leave blank to use the dashboard's filter on this record's object. |
| **Height (px)** | Default 600. Any value from 320 to 2000. |
| **Show the toolbar (name, Refresh, Open in Klient Insights)** | On by default. Shows the dashboard name, **Refresh** and **Open in Klient Insights**, which opens the same dashboard, with the same filters, on the Klient Insights tab. |

**How it behaves on the page:**

- The dashboard is read-only on a record page. People can filter it and click into the records behind a chart, but not edit it.
- The filter that takes the record shows a lock and the note **Set by this record page**.
- The data loads when the component scrolls into view, and reloads when the page switches to another record.
- A **template** works for everyone who holds a Klient PSA - Dashboards permission set. A **saved dashboard** opens only for the people it is shared with, so share it first (for example with **Everyone** as **Viewer**).

#### Template keys

Enter the key exactly as shown: keys are case-sensitive. The last column lists the record pages each template fits, based on its filters.

| Key | Template | Fits record pages of |
| --- | --- | --- |
| `leadership` | Leadership Overview | Team |
| `capacity` | Capacity & Demand | Team |
| `profit` | Profitability | Practice |
| `onboarding` | Onboarding & Time to Value | Practice |
| `scorecard` | Account & Project Scorecard | Account, Practice |
| `feedback` | Customer Feedback | Project, Account, Klient Survey |
| `budget` | Project Budget & Burn | Project, Practice |
| `util` | Resource Utilization | Practice |
| `delivery` | Delivery & Attention | Project, Practice |
| `portfolio` | Portfolio Health | Practice |
| `timesheets` | Timesheet Compliance | Practice |
| `revenue` | Revenue & Billing | Practice |
| `revrecContract` | Contract Revenue | Service Contract |
| `myteam` | My Team | Team |
| `mywork` | My Work | None (it always shows the viewer's own work) |
| `health` | Data Health | Practice |
| `timeoff` | Vacation & Time Off | Practice, Team, Location |
| `people` | HR / People | Practice, Team, Location |
| `expenses` | Expenses | Practice |
| `employee` | Employee view | Project Resource |

**Example:** to give each person's record a one-page profile, open a Project Resource record, choose **Edit Page**, add **Klient Insights** and set **Dashboard** to `employee`. The Employee filter takes the record, so **Record filter** can stay blank. No Project Resource page ships with it, so you add it this way.

When a dashboard has more than one filter on the same object, or the filter you want is not the first one, set **Record filter** to its key, for example `projectId`, `accountId` or `resourceId`. If the key is wrong, the component lists the dashboard's filter keys.

![Lightning App Builder with the Klient Insights component selected and its Dashboard, Record filter, Height and Show the toolbar properties](https://klient.com/wp-content/uploads/2026/10/klient-insights-app-builder-properties-scaled.png) ![Project Budget & Burn shown on a Klient Project record page, with the Project filter locked to that project](https://klient.com/wp-content/uploads/2026/10/klient-insights-dashboard-on-project-record-page-scaled.png)

### Step 4: Check the Week Start Day and the Fiscal Year

â–¼

**Why:** Makes weekly and fiscal date ranges match the weeks and quarters your company reports on.

Klient Insights has no settings of its own. Its date ranges follow two org settings:

- **Week Start Day** (`Krow__Week_Start_Day__c`) in **Klient Configuration** (`Krow__Krow_Configuration__c`): ranges such as **This week** and **Last week** use Klient's week, even when a user's locale starts the week on another day. It takes Sunday or Monday; blank means Monday.
- **The org fiscal year**: **This fiscal quarter**, **Last fiscal quarter**, **This fiscal year** and **Last fiscal year** follow it. They are hidden when the fiscal year starts in January, because they would match the calendar ranges.

1. Navigate to **Setup â†’ Custom Code â†’ Custom Settings**, click **Manage** next to **Klient Configuration**, and check **Week Start Day** on the record.
2. Navigate to **Setup â†’ Company Settings â†’ Fiscal Year** and check the fiscal year start month.

### Step 5: Make Sure the Data the Templates Read Is There

â–¼

**Why:** A template shows empty components when the Klient PSA records it reads are missing.

Most templates read the project, task, time, assignment and invoice records Klient PSA already holds. A few need more:

| Template | Needs |
| --- | --- |
| My Work, My Team, Employee view | An active **Project Resource** (`Krow__Project_Resources__c`) whose **User** (`Krow__User__c`) field is the person. My Team also needs the person as **Team Lead** (`Krow__Team_Lead__c`) of a **Team** (`Krow__Team__c`): it shows only the teams they lead. |
| Customer Feedback | Klient Surveys (`Krow__Survey__c`) with responses, using NPS or CSAT questions. |
| Vacation & Time Off | Approved **Time Off** (`Krow__Time_Off__c`), **Holiday Dates** (`Krow__Holiday_Dates__c`) and **Locations** (`Krow__Location__c`). |
| HR / People | Project Resources with **Utilization Start Date** (`Krow__Start_Date__c`) and **Utilization End Date** (`Krow__End_Date__c`), Locations, and **Project Resource Skills** (`Krow__Project_Resource_Skill__c`). |
| Expenses | **Expense** reports (`Krow__Expense_Krow__c`) and **Expense Lines** (`Krow__Expense_Line__c`). |
| Resource Utilization, Employee view | **Resource Utilization** (`Krow__Resource_Utilization__c`) records for **Billable utilization by month**. |
| Capacity & Demand, Resource Utilization, My Team | A work schedule (standard week) on each Project Resource, and project assignment schedules for the bookings ahead. |
| Leadership Overview, Capacity & Demand | Projects in Pipeline status with an **Expected Revenue** (`Krow__Expected_Revenue__c`) for the pipeline figures. |
| Profitability | Expected Revenue on projects and invoice lines linked to time, for the realization and sold-versus-delivered tables. |

**Years of service and anniversaries:** Utilization Start Date and Utilization End Date are readable only through the permission sets in the **Klient Admin** (`Klient_Admin`) group. Everyone else sees **Hidden** on the HR / People and Employee view components that use them. To show them to an HR team outside Klient Admin, give that team read access to the two fields through a permission set in a permission set group you manage.

Open the **Data Health** template (key `health`) to find what makes the other dashboards wrong: live projects without a budget, plans gone stale, time not invoiced, hours at no rate, projects past their end date and people without a standard week.

## 2. Manage Dashboards Across the Org

### Where Dashboards Are Stored

Each saved dashboard is a **Klient Dashboard** (`Krow__Klient_Dashboard__c`) record. The Klient templates are part of the package and are never stored as records.

| Field | Holds |
| --- | --- |
| **Dashboard Name** (`Name`) | The name shown on its card. |
| **Description** (`Krow__Description__c`) | Shown on the dashboard's gallery card and in search. |
| **Definition** (`Krow__Definition__c`) | The layout, filters and queries. It never holds record data. |
| **Source Template** (`Krow__Source_Template__c`) | The key of the Klient template a dashboard was copied from. Klient Insights uses it to leave templates a person already has a copy of out of Recommended. |

Klient Dashboards are **Private**: only the owner sees a new dashboard. When an owner shares one from **Share â†’ Share with peopleâ€¦**, Klient Insights adds a share with the sharing reason **Dashboard Sharing**, as Viewer (read) or Editor (edit). Only the owner, or someone with Modify All, can share or delete a dashboard.

### Clean Up or Re-Share Anyone's Dashboards

**Why:** Lets an admin tidy the org's dashboards and fix access without asking each owner.

1. Give yourself **Klient PSA - Dashboards Admin**, directly or through the **Klient Admin** group.
2. Open the **Klient Insights** tab. With View All, the **My dashboards** tab lists every dashboard in the org. Search finds dashboards by name, description or owner's name.
3. To remove one, click **Delete** on its card, then **Click again to delete**.
4. To change who sees one, open it and use **Share â†’ Share with peopleâ€¦**.

## 3. Data, Security and Limits

### What Every Admin Should Know

- **Every dashboard runs as the person viewing it.** Their object permissions, field-level security and sharing apply to every number. Sharing a dashboard shares its layout and queries, never data.
- **Fields a person can't read** fail only the component that uses them, with **Hidden: you don't have access to** and the field labels.
- **Amounts** show in the viewer's currency in multi-currency orgs.
- **Lists** return up to 2,000 rows (200 when a list has long text fields). The records behind a chart point open in a pane that shows the first 200.
- **Large summaries:** a summary built in the visual builder that covers more rows than one read allows is read in parts and combined. A summary that would cover more than about 45,000 rows in one read does not run and asks for a filter instead.
- **Queries are read-only.** Only SELECT queries run, and they always run as the viewer.
- **Size:** a dashboard holds up to 128 KB of layout and queries. The edit toolbar shows how much is used.
- **Language:** Klient Insights screens are in English.

## 4. Troubleshooting

### Common Issues

#### Issue: "A Component Error has occurred!" with "IntersectionObserver is not a constructor" when opening Klient Insights

**Cause:** The org uses Lightning Locker (Lightning Web Security is turned off), and the Klient Insights tab does not load under Lightning Locker.

**Solution:**

1. Go to **Setup â†’ Session Settings**.
2. Under **Lightning Web Security**, tick **Use Lightning Web Security for Lightning web components and Aura components**.
3. Click **Save**, then refresh the page.

This setting applies to all Lightning components in the org. If you have custom components or other packages, test it in a sandbox first.

#### Issue: "No dashboard chosen" on a record page

**Cause:** The Klient Insights component has no **Dashboard** value.

**Solution:**

1. Open the record page, click the gear icon and choose **Edit Page**.
2. Select the Klient Insights component and set **Dashboard** to a template key (such as `budget`) or a saved dashboard's Id.
3. Click **Save**.

#### Issue: "This dashboard canâ€™t be found" / "Thereâ€™s no Klient template called â€¦"

**Cause:** The **Dashboard** value matches no template key and is not a saved dashboard's Id.

**Solution:**

1. Compare the value with the [template keys](#setup) in Step 3. Keys are lower case, for example `util`, not `Utilization`.
2. For a saved dashboard, copy the Id from its address (`/lightning/r/Krow__Klient_Dashboard__c/<Id>/view`).

#### Issue: "This dashboard has no filter for this record"

**Cause:** The dashboard has no filter on this record's object, or **Record filter** names a filter it doesn't have. The message lists the dashboard's filter keys.

**Solution:**

1. Set **Record filter** to one of the keys the message lists, or leave it blank when the dashboard has a filter on this record's object.
2. Or pick a template that fits this object (see the table in Step 3).

#### Issue: "You canâ€™t open Klient Insights dashboards" or "You don't have access to Klient Insights dashboards"

**Cause:** The user holds none of the Klient PSA - Dashboards permission sets.

**Solution:**

1. Assign the user a Klient permission set group that includes one (see Step 1), or assign **Klient PSA - Dashboards Viewer** (`Krow__Klient_Dashboard_Viewer`) directly.
2. Confirm the user has a Klient PSA license under **Setup â†’ Installed Packages â†’ Klient PSA â†’ Manage Licenses**.

#### Issue: "This dashboard canâ€™t be opened" or "This dashboard was deleted, or it is not shared with you."

**Cause:** The saved dashboard was deleted, or it isn't shared with this person. Klient Dashboards are private.

**Solution:**

1. Ask the owner (or an admin with Dashboards Admin) to open the dashboard and use **Share â†’ Share with peopleâ€¦** to add the person, a group, a role or **Everyone** as **Viewer**.
2. If it was deleted, set the record page's **Dashboard** to another dashboard or to a template key.

#### Issue: "Hidden: you don't have access to Utilization Start Date."

**Cause:** Utilization Start Date and Utilization End Date on Project Resource are readable only through the permission sets in the Klient Admin group. HR / People and Employee view use them for years of service and anniversaries.

**Solution:**

1. For Klient admins, assign the **Klient Admin** (`Klient_Admin`) permission set group.
2. For an HR team outside that group, give read access to **Utilization Start Date** (`Krow__Start_Date__c`) and **Utilization End Date** (`Krow__End_Date__c`) through a permission set in a permission set group you manage.

The same message with other field names means the viewer can't read those fields. Grant the access, or accept that this component stays hidden for them.

#### Issue: My Work or My Team shows nothing

**Cause:** My Work reads the active Project Resource linked to the viewer. My Team also needs the viewer to be the Team Lead of a team.

**Solution:**

1. Open the person's Project Resource record and check that it is **Active** and that **User** is set to their Salesforce user.
2. For My Team, set that Project Resource as **Team Lead** on the Team record.

#### Issue: Editors can't save a dashboard shared with them

**Cause:** The person holds only Klient PSA - Dashboards Viewer. An Editor share needs the Creator or Admin permission set as well.

**Solution:**

1. Assign **Klient PSA - Dashboards Creator**, or a Klient group that includes it (Klient User or Klient User No Currency).

#### Issue: "Only the owner of this dashboard can share or delete it."

**Cause:** Only the owner, or someone with Modify All on Klient Dashboards, can share or delete a dashboard. Editors can change it but not re-share it.

**Solution:**

1. Ask the owner to share or delete it, or do it yourself with **Klient PSA - Dashboards Admin**.

#### Issue: "This query would summarize about â€¦ rows. Salesforce stops at 50,000 â€¦"

**Cause:** A summary would read more than about 45,000 records at once, so it didn't run.

**Solution:**

1. Narrow the dashboard's filters, for example pick a Project, a Practice or a shorter Period.
2. If you own the dashboard, add a filter such as Project or Period to that component's query.

#### Issue: "The dashboard is larger than the 128 KB a dashboard can hold."

**Cause:** The dashboard's layout and queries passed the 128 KB a dashboard can hold, so the save was refused.

**Solution:**

1. Remove a few components, or split the dashboard into two dashboards.

#### Issue: "You don't have access to â€¦" when choosing an object

**Cause:** The builder lists only the objects the person can read. The message names an object they have no access to.

**Solution:**

1. Grant read access to that object through the person's Klient permission set group, or build the component on another object.

#### Issue: Weekly ranges start on the wrong day, or the fiscal ranges are missing

**Cause:** Week ranges follow **Week Start Day** in Klient Configuration. Fiscal ranges are hidden when the org fiscal year starts in January.

**Solution:**

1. Check **Week Start Day** and the fiscal year as described in Step 4.
