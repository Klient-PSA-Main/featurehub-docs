---
title: "Outcome Review - Admin Guide"
type: "Admin Guide"
feature: "Outcome Review"
category: "Project Management"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjh0AA"
keywords: "Outcome Review,Outcome Review admin guide,Outcome Review setup,review queue,task approval workflow,approve and reject work,Salesforce approval queue,human-in-the-loop approval,Klient PSA approvals,permission set groups,record-triggered Flow,Focus Mode,Proposed Solution Snapshot,Review Status,Outcome Review troubleshooting,Execution Status,Approved - not fully executed,field history"
---

# Outcome Review - Admin Guide

> Set up Outcome Review in Klient PSA: give reviewers access, add the Review Queue tab, raise reviews and act on decisions with your own automation, record what was carried out, tune Focus Mode and Chatter, and fix common 

*Admin Guide · [Outcome Review](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjh0AA)*

---

Admin Guide

# Outcome Review

Set up Outcome Review, the human-in-the-loop approval step for task work in Klient PSA: give reviewers access, connect your Salesforce automation, and fix common setup issues.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Decision Fields on the Page Layout](#page-layout)
- [3. Troubleshooting](#troubleshooting)

---

**How Outcome Review fits into your org:** an Outcome Review (`Krow__Outcome_Review__c`) asks a person to approve or reject work proposed on a Klient Task. Reviewers decide in the **Review Queue** or in **Focus Mode** on the review record.

Klient PSA supplies the record, the Review Queue and Focus Mode. Your org's own automation raises the reviews and acts on the decisions: nothing in Klient PSA creates a review, and a decision only changes the review record.

## 1. Setup Steps

Steps 1 to 5 get reviewers working. Steps 6 to 8 are optional.

### Step 1: Give Reviewers Access

▼

**Why:** Reviewers need Outcome Review access to open the Review Queue, read reviews and record decisions.

The standard Klient permission set groups already include Outcome Review access. If your users have one of these groups, there is nothing to add.

| Permission set group | Outcome Review access | What the user can do |
| --- | --- | --- |
| **Klient Admin** (`Klient_Admin`) | Full access | Read, decide, comment on, reassign and edit reviews |
| **Klient User** (`Klient_User`) | Create, read, edit and delete | Read, decide, comment on, reassign and edit reviews on tasks they can edit |
| **Klient User No Currency** (`Klient_User_No_Currency`) | Create, read, edit and delete | Same as Klient User |
| **Klient User Read Only** (`Klient_User_Read_Only`) | Read only | Sees the Review Queue and reviews, with no action or **Edit** buttons |
| **Klient_Customer** (`Klient_Customer`) | None | No access to Outcome Reviews |

1. Go to **Setup → Permission Set Groups**.
2. Open the group that matches the user's role, for example **Klient User**.
3. Click **Manage Assignments** and add the reviewers.

If your org grants Klient PSA access through its own custom permission sets instead of these groups, add Outcome Review object, field and tab access, plus Apex class access for the Review Queue, to those permission sets. Include **Execution Status**, **Executed At** and **Execution Result**, editable for the user your automation runs as (Step 5). The **Klient All Apex Classes and VF pages** (Krow__Klient_All_Apex_Classes_and_VF_pages) permission set covers the class access.

A user with read-only access sees reviews but no **Approve**, **Reject**, **Comment**, **Reassign** or **Edit** buttons. The buttons are hidden rather than refused. Object access is only half of it: reviewers also need edit access to the task under review (Step 3).

![Review Queue for a user with read-only access showing review cards without Approve, Reject, Comment, Reassign or Edit buttons](https://klient.com/wp-content/uploads/2026/11/outcome-review-queue-read-only-user-scaled.png)

### Step 2: Add the Outcome Review Tab to Your Apps

▼

**Why:** Reviewers find the Review Queue in their app's navigation bar instead of searching the App Launcher each time.

Outcome Review comes with two tabs, and neither is in any app's navigation by default:

- **Outcome Review**: the Review Queue, where reviewers work. Add this one.
- **Outcome Reviews**: the standard object tab for Outcome Review records and their list views (see Step 7).

1. Go to **Setup → App Manager**.
2. Find the app your reviewers use and click **Edit** in its row menu.
3. Click **Navigation Items**.
4. Move **Outcome Review** to the selected items. Add **Outcome Reviews** too if you want it.
5. Click **Save**.

Repeat for each app your reviewers use. The Klient User and Klient User No Currency groups make the tab **Available** rather than **Visible**, so if it doesn't show in a user's navigation bar, they can add it themselves: click the pencil icon on the navigation bar, then **Add More Items**. Without the tab in an app, users can still open the Review Queue from the App Launcher by searching for **Outcome Review**.

You can also place the **Review Queue** component on a Home page or an App page in Lightning App Builder.

### Step 3: Make Sure Reviewers Can Edit the Tasks They Review

▼

**Why:** A review shares its task's access, so reviewers without edit access to the task can't decide it.

Outcome Reviews have no sharing of their own. Each review belongs to a Klient Task (`Krow__Task__c`), and who can see or decide the review comes from that task. Edit access on the task is needed to create, edit, decide or delete a review. Naming someone as the **Reviewer** gives them no access on its own.

1. Check that each reviewer has edit access to the tasks they will review.
2. If they don't, give them access the way your org normally does. Reviewers usually get it by being on the task's project.

Klient PSA checks this when a review is reassigned. If the new reviewer can't edit the task, the reassignment is refused with: "That person cannot edit this review's task, so they could not open or decide it. Give them access to the task first, for example by adding them to the project."

### Step 4: Raise Reviews with Automation

▼

**Why:** Nothing in Klient PSA creates reviews, so your automation decides when work needs a reviewer's sign-off.

Create an Outcome Review (`Krow__Outcome_Review__c`) record whenever work on a task needs a person's approval. The usual approach is a record-triggered Flow with a **Create Records** element. Apex, an integration or an agent can create reviews the same way, and users can create one with **New** on the **Outcome Reviews** tab. For Flow building, see Salesforce's Flow Builder documentation.

Set these fields when you create a review. Klient PSA doesn't fill them in for you.

| Field | Required? | What to put |
| --- | --- | --- |
| **Task** (`Krow__Task__c`) | Yes | The Klient Task whose work is being reviewed. A review can't be moved to another task later. |
| **Reviewer** (`Krow__Reviewer__c`) | Recommended | The user who approves or rejects. They get a Chatter @mention (Step 8) and must be able to edit the task (Step 3). The Review Queue opens on the reviews where the user is the Reviewer. |
| **Project** (`Krow__Project__c`) | Recommended | The task's project. The Review Queue's **Project** filter matches this field, so a review with a blank Project never appears when a project is selected. |
| **Priority** (`Krow__Priority__c`) | No (defaults to Normal) | High, Normal or Low. The Review Queue sorts by priority by default. |
| **Proposed Solution Snapshot** (`Krow__Proposed_Solution_Snapshot__c`) | Recommended | A copy of the task's **Proposed Solution** (`Krow__Proposed_Solution__c`) at the moment you raise the review. Without it, reviewers never see the warning that the proposed solution changed after the review was raised. |
| **Completion Action** (`Krow__Completion_Action__c`) | Recommended | Plain text telling the reviewer what approving will do, shown under "If you approve". Write each step on its own numbered line ("1.", "1-" or "1)") so the Review Queue shows the steps as rows, and name the channel, such as Email or LinkedIn DM, when a step sends text. Klient PSA doesn't carry it out; your automation does (Step 5). When it's blank, reviewers see "No completion action set - approving only changes the review status." |
| **Submitter** (`Krow__Submitter__c`) | No | The user who raised the review. Shown on the Review Queue card as "by" followed by their name. |
| **Submitter (Resource)** (`Krow__Submitter_Resource__c`) | No | The Project Resource that produced the work: an agent or a person. |
| **Reviewer (Resource)** (`Krow__Reviewer_Resource__c`) | No | The Project Resource assigned to review. Reassigning a review changes **Reviewer** only, not this field. |
| **Agent Session Id** (`Krow__Agent_Session_Id__c`) | No | Optional: set it when an agent raised the review. The AI agent session that produced the work, for example an Agentforce messaging session. A Flow can set it in the same **Create Records** element as Task, Project, Reviewer and Proposed Solution Snapshot. When it holds a Salesforce record ID (15 or 18 characters), reviewers get an **Open agent session** link in the Review Queue card's ⋯ menu and in Focus Mode that opens it in a new tab. Any other value, such as an external agent's session reference, is stored and shown on the record only. |
| **Review Status** (`Krow__Review_Status__c`) | Leave the default | Pending Review. A review with a blank Review Status never appears in the Review Queue and can't be decided. |

Leave **Reviewed By**, **Reviewed At** and **Human Review Notes** empty: Klient PSA fills them when a reviewer decides or comments. Leave **Execution Status**, **Executed At** and **Execution Result** empty until the decision is carried out (Step 5). Deleting a task also deletes its reviews.

To show a message the work will send as a bubble in the Review Queue, put it in the task's **Proposed Solution** between a line holding ▼▼▼ and a line holding ▲▲▲, under the numbered step that sends it. Put a message being answered between ◁◁◁ and ▷▷▷. The queue then shows the reviewer exactly what goes out, makes them open unread outgoing text before approving it, and turns **Approve** off when a step and its message name different channels.

### Step 5: Act on Decisions with Automation

▼

**Why:** A decision only updates the review, so your automation must carry out whatever approval or rejection means.

When a reviewer confirms a decision, Klient PSA sets three fields on the review and does nothing else:

- **Review Status** (`Krow__Review_Status__c`) changes from Pending Review to Approved or Rejected.
- **Reviewed By** (`Krow__Reviewed_By__c`) is set to the reviewer.
- **Reviewed At** (`Krow__Reviewed_At__c`) is set to the date and time of the decision.

Any note the reviewer adds goes into **Human Review Notes** (`Krow__Human_Review_Notes__c`) as a new entry with their name, the decision and the time, newest last.

The change of Review Status to Approved or Rejected is the trigger point for your follow-up, for example a record-triggered Flow on Outcome Review that updates the task or starts the next piece of work. The Flow can use the review's **Task**, **Completion Action** and **Human Review Notes**. For Flow building, see Salesforce's Flow Builder documentation.

- **Decisions are final.** The Review Queue and Focus Mode refuse a second decision on a decided review, so automation triggered by the status change runs once per decision.
- **Comments don't change the status.** A comment only adds to **Human Review Notes**, before or after the decision. It doesn't record the commenter as the reviewer and doesn't change **Reviewed By** or **Reviewed At**.
- **The submitter isn't told about the decision.** Klient PSA sends no decision notification, so include one in your automation if submitters need to know.
- **Dismiss is a rejection.** In the Review Queue, a pending review whose task is already closed offers **Dismiss**, which rejects it with the note "Dismissed: the task was already closed, so there was nothing to do here - done elsewhere." Your rejection automation runs for it too; check for that note if it should skip these.
- **Record the result.** When your automation has carried out a decision, have it set **Execution Status** (`Krow__Execution_Status__c`) to Done, Partly done, Failed or Nothing to do (or Not executed while it is still to do), **Executed At** (`Krow__Executed_At__c`), and **Execution Result** (`Krow__Execution_Result__c`), one line per step starting with the step's number. Reviewers then see "Result: Done" on the decided card, each step's result under **If you approve**, and a **Result** section in Focus Mode. **Execution Status** has no default: leave it blank if nothing in your org carries out decisions, and the queue shows no result.

### Step 6 (Optional): Choose Whether Focus Mode Opens on Its Own

▼

**Why:** Lets reviewers land on the record details first instead of the full-screen reading view, if your team prefers.

By default, Focus Mode opens as soon as an Outcome Review record page loads. You can make it open only when the reviewer clicks a button.

1. Go to **Setup → Lightning App Builder**.
2. Open **Outcome Review Record Page** for editing.
3. On the page, select the **Outcome Review Focus Mode** component.
4. In the component's properties, set **Require a click to enter focus mode**. Its description reads: "Off (default): focus mode opens with the record. On: the page shows a Focus mode button instead."
5. Save the page.

With the option on, the record page shows a **Focus mode** button with the hint "Read the proposed solution with nothing else on screen". Either way, reviewers can open Focus Mode from the ⋯ menu on an open Review Queue card.

If Lightning App Builder doesn't let you edit the page that comes with Klient PSA, clone it, change the setting on the copy and activate the copy for Outcome Reviews. The Outcome Review Record Page is set up for desktop; on a phone, the record opens on the standard record page.

![Lightning App Builder with the Outcome Review Focus Mode component selected and its click-to-open setting shown](https://klient.com/wp-content/uploads/2026/11/outcome-review-focus-mode-app-builder-setting-scaled.png)

### Step 7 (Optional): Show Reviews on Tasks and Projects

▼

**Why:** Lets project managers see a task's or project's reviews and their status without opening the Review Queue.

No **Outcome Reviews** related list is on the Klient PSA page layouts. The **Outcome Reviews** tab has one list view besides Recently Viewed: **Approved - not fully executed**, which lists approved reviews whose **Execution Status** is Not executed, Partly done or Failed.

1. Go to **Setup → Object Manager → Klient Task** (`Krow__Task__c`) **→ Page Layouts**, open the layout your users see, and add the **Outcome Reviews** related list.
2. Do the same on **Klient Project** (`Krow__Project__c`). The project's list shows the reviews whose **Project** field is set (Step 4).
3. Optionally, on **Project Resource** (`Krow__Project_Resources__c`), add **Outcome Reviews (Reviewer)** and **Outcome Reviews (Submitter)**. They list the reviews whose **Reviewer (Resource)** or **Submitter (Resource)** is that resource.
4. Open the **Outcome Reviews** tab and create the list views your team needs, for example pending reviews by reviewer or by priority.

### Step 8 (Optional): Keep Chatter On for Reviewer Notifications

▼

**Why:** Reviewers learn about assigned and reassigned reviews through a Chatter @mention on the review record.

Klient PSA posts on the review's Chatter feed, mentioning the reviewer, when a review is created with a **Reviewer** or when the Reviewer changes to a different person:

- "@*Reviewer* you have been assigned a new review. Priority: *Priority* — *Task Name*"
- "@*Reviewer* this review has been reassigned to you. Priority: *Priority* — *Task Name*"

The post is made as the user whose change triggered it. Status changes, comments and edits don't post.

Keep Chatter enabled in **Setup → Chatter Settings**. If Chatter is off, no post is made and the review still saves, so reviewers aren't told about their reviews.

## 2. Decision Fields on the Page Layout

The **Outcome Review Layout** groups the fields into the sections Review, People, If approved, Decision, Reviewer notes, Carried out, Result, Audit and Proposed solution at submission. **Review Status**, **Reviewed By** and **Reviewed At** are read-only, so decisions go through the Review Queue or Focus Mode, where a decided review stays final. **Execution Status**, **Executed At** and **Execution Result** are read-only because your automation writes them. **Name**, **Agent Session Id** and **Proposed Solution Snapshot** are read-only too, so the snapshot stays a record of what was submitted. Users with the **Edit Read Only Fields** permission can still edit these fields on the record.

Layout settings only affect the record page, so your automation can still set these fields. **Completion Action** and **Human Review Notes** stay editable on the layout: the Review Queue locks **Completion Action** once a review is decided, but the record's standard edit does not.

Field history is on for nine fields: **Review Status**, **Completion Action**, **Reviewer**, **Reviewed By**, **Reviewed At**, **Human Review Notes**, **Execution Status**, **Executed At** and **Execution Result**. The layout shows them in the **Outcome Review History** related list. That uses 9 of the 20 fields Salesforce can track on an object.

![Outcome Review record page Details tab showing Task, Priority, Reviewer, Review Status, Reviewed By, Reviewed At and the read-only Agent Session Id](https://klient.com/wp-content/uploads/2026/11/outcome-review-record-details-decision-fields-scaled.png)

## 3. Troubleshooting

### Common Issues

#### Issue: A reviewer can't open or decide a review

**Cause:** A review's access comes from its task. Without access to the task, the reviewer can't see the review; without edit access, they can't decide it. Saving shows "You don't have edit access to this review's task. Ask to be added to the project.", after "Failed to save:" or "Failed to save decision:".

**Solution:**

1. Give the reviewer edit access to the task, usually by adding them to the project (Step 3).
2. Ask them to click **↻ Refresh** in the Review Queue and try again.

#### Issue: Reassigning a review is refused

**Cause:** The person you picked can't edit the review's task. The message reads "That person cannot edit this review's task, so they could not open or decide it. Give them access to the task first, for example by adding them to the project."

**Solution:**

1. Give that person edit access to the task, for example by adding them to the project.
2. Reassign the review again.

#### Issue: A user sees reviews but no buttons

**Cause:** The user has read-only access, for example through **Klient User Read Only** (Klient_User_Read_Only), or their permissions don't allow editing the fields an action changes. Buttons the user can't use are hidden: Approve, Reject and Dismiss need edit access to **Review Status**, **Reviewed By** and **Reviewed At**; Comment needs **Human Review Notes**; Reassign needs **Reviewer**; each pencil (Edit) button needs the field it edits. Approve, Reject and Dismiss also show only on pending reviews. A change that gets through anyway is refused with "You can view this review but not change it. Ask your Salesforce admin for edit access to Outcome Reviews." or, for a task field, "You can view this task but not edit that field. Ask your Salesforce admin for edit access to it."

**Solution:**

1. Assign **Klient User** (`Klient_User`), **Klient User No Currency** (`Klient_User_No_Currency`) or **Klient Admin** (`Klient_Admin`) to users who decide reviews (Step 1).
2. If your org uses its own permission sets, give those users edit access to Outcome Reviews and to the fields above.

#### Issue: "This review was already approved by … Refresh to see the latest."

**Cause:** Someone else decided the review after it was loaded, before the queue's next refresh (it refreshes itself every minute). A decided review is final, so another decision or a change to **Completion Action** is refused with "This review was already approved by name. Refresh to see the latest." (or "already rejected"). Comments are still allowed.

**Solution:**

1. Click **↻ Refresh** to see the decision.
2. If the work needs another decision, raise a new review for the task.

#### Issue: A review is missing when you filter by project

**Cause:** The Review Queue's **Project** filter matches the review's own **Project** (`Krow__Project__c`) field, not the task's project. A review with a blank Project never appears under a project filter.

**Solution:**

1. Set **Project** on the review to the task's project.
2. Update your automation so it sets Project on every review it creates (Step 4).

#### Issue: A review never appears in the Review Queue

**Cause:** First check the **Reviewer** filter: it starts on **Me**, which shows only reviews where you are the Reviewer. Otherwise, the review's **Review Status** is blank. A review with a blank Review Status never appears in the queue and can't be decided. Also check the other filters: **Status** starts on Pending Review, and the queue loads the 200 newest matching reviews.

**Solution:**

1. In the Review Queue, choose **Anyone** from the reviewer button to see every review you have access to.
2. Set Review Status to Pending Review, for example as a user with the **Edit Read Only Fields** permission.
3. Make sure your automation leaves Review Status at its default when it creates reviews (Step 4).
4. In the Review Queue, choose **All** from the status button, or narrow the list with the project button, then click ↻.

#### Issue: No warning when the proposed solution changed

**Cause:** The warning "⚠ The proposed solution has changed since this review was raised. You are approving the current version, not the one originally submitted." appears only when the review's **Proposed Solution Snapshot** is set and differs from the task's current Proposed Solution. A review with a blank snapshot never shows it.

**Solution:**

1. Have your automation copy the task's **Proposed Solution** (`Krow__Proposed_Solution__c`) into **Proposed Solution Snapshot** (`Krow__Proposed_Solution_Snapshot__c`) when it creates each review (Step 4).

#### Issue: The reviewer wasn't notified

**Cause:** The review had no **Reviewer** when it was created, or Chatter is off. The @mention is posted only when a review is created with a Reviewer or when the Reviewer changes to a different person. If Chatter is off, the post is skipped and the save still succeeds.

**Solution:**

1. Set Reviewer when your automation creates a review (Step 4).
2. Keep Chatter enabled (Step 8).
3. For an existing review, set the Reviewer or reassign it to post the @mention.

#### Issue: "Error loading reviews" or "Failed to load reviews: …"

**Cause:** The Review Queue reads reviews and their tasks with the user's own permissions. If the user can't read Outcome Reviews or a field the queue shows, often because they get access through a custom or legacy permission set, loading fails. A toast "Error loading reviews" shows "Failed to load reviews:" followed by Salesforce's reason, and the queue shows "Error loading reviews. Please refresh."

**Solution:**

1. Assign one of the standard Klient permission set groups (Step 1).
2. If the user gets access from your own permission sets, give read access to the Outcome Review fields and to the Klient Task fields **Proposed Solution** (`Krow__Proposed_Solution__c`), **Next Step** (`Krow__Next_Step__c`), **Description** (`Krow__Description__c`), **Status** (`Krow__Status__c`), **Complete** (`Krow__Complete__c`) and **Due Date** (`Krow__Due_Date__c`).

#### Issue: Approved reviews show no result

**Cause:Execution Status** is blank, so nothing has recorded whether the decision was carried out. The field has no default.

**Solution:**

1. Have the automation that carries out decisions set **Execution Status**, **Executed At** and **Execution Result** (Step 5).
2. Make sure the user it runs as can edit those three fields (Step 1).

#### Issue: Approve is turned off on a review

**Cause:** A step under **If you approve** names one channel and the message under it in the proposed solution is addressed another way. The card says "Step n says channel, but the message under it is addressed as channel. One of the two is wrong."

**Solution:**

1. Correct the step in **Completion Action** or the message in the task's **Proposed Solution**, usually in the automation or agent that raises the review.
2. Or reject the review with a note.

### Next Steps

- Raise a test review, through your automation or with **New** on the **Outcome Reviews** tab, and check that the reviewer gets the Chatter @mention.
- As the reviewer, open **Outcome Review** from the App Launcher or your app's navigation bar and approve the review.
- Check that your decision automation ran once, that it recorded the result (Step 5), and that a read-only user sees the review without action buttons.
- Open the **Approved - not fully executed** list view on the **Outcome Reviews** tab to find approvals that were not fully carried out.
