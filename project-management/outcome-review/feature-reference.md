---
title: "Outcome Review - Feature Reference"
type: "Feature Reference"
feature: "Outcome Review"
category: "Project Management"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjk0AA"
keywords: "outcome review, outcome reviews, review queue, task approval workflow, approve and reject work, salesforce approval queue, human-in-the-loop approval, klient psa approvals, focus mode, approve review, reject review, review comments, reassign reviewer, proposed solution, proposed solution snapshot, completion action, review status, human review notes, proposed solution changed warning, chatter mention, reviewer notification, permission set groups, record-triggered flow, ai agent approval, task sign-off, feature reference, see what changed, execution status, dismiss review, keyboard shortcuts"
---

# Outcome Review - Feature Reference

> Complete reference for Outcome Review in Klient PSA: the Review Queue, approving, rejecting, commenting and reassigning, Focus Mode, record fields, Chatter notifications, access and automation hooks.

*Feature Reference · [Outcome Review](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjk0AA)*

---

Feature Reference

# Outcome Review

Comprehensive documentation for all Outcome Review capabilities organized by category: the Review Queue, deciding, Focus Mode, and the records, notifications and access behind them.

Outcome Review is the human-in-the-loop task approval workflow in Klient PSA. When a person or an AI agent proposes work on a Klient task, your organization raises an **Outcome Review** against that task. The reviewer reads the proposed solution in the **Review Queue** or in **Focus Mode**, then approves, rejects, comments on or reassigns it, all inside Salesforce. A decision only updates the review record. Your organization's own automation, such as a record-triggered Flow on **Review Status**, carries out any follow-up, and can record on the review how it went.

Review Queue

[1.1 Opening the Review Queue](#feature-1-1) [1.2 Sort and filter](#feature-1-2) [1.3 Review cards](#feature-1-3) [1.4 Reading a review](#feature-1-4) [1.5 The changed-since-raised warning](#feature-1-5) [1.6 Editing the task and the completion action inline](#feature-1-6)

Deciding

[2.1 Approve and reject](#feature-2-1) [2.2 Comments](#feature-2-2) [2.3 Decisions are final](#feature-2-3) [2.4 Reassigning a review](#feature-2-4) [2.5 Dismissing reviews of closed tasks](#feature-2-5)

Focus Mode

[3.1 Opening and leaving Focus Mode](#feature-3-1) [3.2 Reading and deciding in Focus Mode](#feature-3-2)

Records, notifications and access

[4.1 The Outcome Review record](#feature-4-1) [4.2 Reviewer notifications in Chatter](#feature-4-2) [4.3 Who can see and act on reviews](#feature-4-3) [4.4 Raising reviews and acting on decisions with your own automation](#feature-4-4) [4.5 Recording what happened after a decision](#feature-4-5)

---

## 1. Review Queue

### 1.1 Opening the Review Queue

The Review Queue is the Salesforce approval queue where reviewers see the Outcome Reviews they can access and act on them.

#### What it does

Lists Outcome Reviews as cards you can sort, filter, search, open and decide. It opens on your own reviews waiting for a decision, highest priority first, and keeps itself up to date while you work.

#### Who it's for

Reviewers who approve or reject task work, such as project managers, delivery leads and team leads, and anyone who needs to see what is waiting for sign-off.

#### Why use it

Approvals for proposed task work tend to scatter across email threads, chat messages and spreadsheets. The queue puts every pending review, its proposed solution and the decision buttons on one page in Klient PSA, inside Salesforce.

![Klient PSA Review Queue opened on the reviewer's own reviews, with sort, status and Reviewer (Anyone / Me) filters and an expanded review card with Approve and Reject buttons](https://klient.com/wp-content/uploads/2026/11/klient-psa-outcome-review-queue-pending-review-expanded-1-scaled.png)

#### How to Use It

1. Open the **App Launcher**, search for **Outcome Review**, and select **Outcome Review**. The page opens with the title **Review Queue**; the browser tab reads "Outcome Review".
2. Check the count beside the title. It is the number of cards currently shown (tooltip "Reviews matching the current filters").
3. Click a card to open it. Only one card is open at a time: opening another closes the one you were reading.
4. Click **↻** (tooltip "Refresh now (the queue also refreshes itself every minute)") to load the latest reviews straight away.
5. Click **?** to see what the colours mean and the keyboard shortcuts.

#### Keyboard shortcuts

| Key | What it does |
| --- | --- |
| **J** / **K** | Moves the highlight to the next or previous card. |
| **Enter** | Opens or closes the highlighted card. |
| **A** | Approves the highlighted review: opens the Approve dialog. See 2.1 for when it opens the review instead. |
| **R** | Rejects the highlighted review: opens the Reject dialog. |
| **Ctrl+Enter** (**⌘+Enter** on a Mac) | Confirms the Approve, Reject or Comment dialog. |

Shortcuts are ignored while you type in a box, edit a field or have a dialog open. **A** and **R** only work on pending reviews you are allowed to decide.

#### What the queue shows while loading

- **Loading:** a spinner labelled "Loading".
- **Nothing to show:** "No reviews match the current filters."
- **Load failure:** an "Error loading reviews" message with "Error loading reviews. Please refresh."
- **Signed out:** a bar reading "You are signed out. Nothing you change here can be saved." with a **Reload and sign in** button. Until you sign in again, decisions, comments and edits are refused with "You are signed out".

#### Tips

- The **Outcome Review** tab is not in any app's navigation by default. Ask your admin to add it to your app, or to place the **Review Queue** component on a Home page or App page in Lightning App Builder.
- **Outcome Review** (the queue) and **Outcome Reviews** (the standard list of review records) are different tabs. Decide in the queue; use the record list to open a record directly.
- The queue loads the 200 newest reviews that match the **Status**, **Reviewer**, **Project** and **Task** filters. When a load comes back full, a "newest 200" tag appears beside the count. Sorting and search work on those 200 only; to find an older review, filter by project or task.
- The queue refreshes itself every minute while its browser tab is visible. It waits while a dialog is open, a save is in progress or you are editing, so a refresh never throws away what you are typing.
- In a Salesforce console app, the console tab is also named "Outcome Review" and shows the Outcome Review icon.

### 1.2 Sort and filter

Sort, filter and search the queue from the bar at the top to bring the reviews you need to the top.

#### What it does

Sorts reviews by **Priority**, **Date** or **Id**, filters them by **Status**, **Reviewer**, **Project** and **Task**, and searches them by task name or review number. Each control is a menu button that shows what it is set to.

#### Who it's for

Reviewers handling many reviews across projects, and managers checking what has been approved or rejected.

#### Why use it

A busy queue mixes urgent and routine reviews from many projects. Instead of scanning cards one by one, you filter to one project or task and sort the most urgent work first.

#### Bar controls

| Control | Options | How it behaves |
| --- | --- | --- |
| **Sort** | **Priority** (default), **Date**, **Id** | The button shows the field and the direction, for example "↓ Priority". Choosing the field you are already on switches between ↓ (descending, the default) and ↑ (ascending), and the menu stays open so you can switch back. Choosing a different field starts it descending. Descending order is High → Normal → Low for Priority, newest first for Date, and highest review number first for Id. |
| **Status** | **All**, **Pending Review** (default), **Approved**, **Rejected** | Shows reviews with that **Review Status**. The button reads "All statuses" when **All** is chosen. |
| **Reviewer** | **Anyone**, **Me** (default) | **Me** shows only reviews where you are the **Reviewer**. **Anyone** shows every review you have access to. |
| **Project** | Project search ("Find a project"), then **Task** | The button reads "All projects", or the name of the chosen project. Pick a project to show reviews whose own **Project** field is that project. A task list then appears in the same menu: **All Tasks** (default), then all tasks of the project in alphabetical order (up to 200), not only tasks that have reviews. Click **Clear project** to remove both filters. |
| Search box | "Search task or OR number" | Matches the task name or the review number of the reviews already loaded: "332", "OR-332" and "OR-00000332" all find OR-00000332. Click ✕ to clear the search. |
| **↻** | — | Reloads the queue now. |
| **?** | — | Shows what the colours mean (High priority, Approved, Rejected, Not opened yet, Waiting over a week) and the keyboard shortcuts. |

One menu is open at a time. Click outside it to close it.

#### How to Use It

1. Click the sort button and choose **Priority**, **Date** or **Id**. Choose the same one again to switch between ↓ and ↑.
2. Click the status button and choose **All**, **Pending Review**, **Approved** or **Rejected**.
3. Click the reviewer button and keep **Me** to see your own reviews, or choose **Anyone** to see every review you have access to.
4. Click the project button, search for and select a project, then choose one of its tasks or keep **All Tasks**.
5. Type part of a task name, or a review number, in the search box to narrow the cards further.

#### Tips

- If a review you expect is missing, check **Reviewer** first: on **Me**, the queue hides reviews where you are not the reviewer. Choose **Anyone** to see them.
- The **Project** filter uses the review's own **Project** field, not the task's project. A review raised without a **Project** never appears while a project filter is set. If a review is missing under its project, check its **Project** field.
- The task list can include tasks that have no reviews. Choosing one of them shows "No reviews match the current filters."
- Search matches task names and review numbers only. It does not match project names, reviewers or proposed-solution text, and it only searches the reviews already loaded.
- To see recent activity of every status, choose **All** under status and **Date** under sort.

### 1.3 Review cards

Each review appears as a card: the top row says what is being decided and how urgent it is, and the strip under it says what approving does or how the review was decided.

#### What it does

Shows each review's priority, review number, how long it has waited, its task's due date, what is being decided, its project and task, submitter, reviewer and status on one row, with quick Approve and Reject buttons and a one-line strip under it.

#### Who it's for

Reviewers triaging the queue, and anyone checking who decided a review and when.

#### Why use it

You can tell what a review is about, how long it has waited and whether it still needs you without opening the task or the record.

#### What each card shows (left to right)

| Element | What it shows or does |
| --- | --- |
| Priority chip | High, Normal or Low. |
| Review number | For example OR-00000001. Select it to copy it (tooltip "Outcome Review number - select to copy"). |
| Waiting time | How long the review has been waiting: "waiting {n}h" on its first day, then "waiting {n}d". It turns red after a week. Hover over it to see the date and time the review was raised. |
| Due date | The task's **Due Date**: "due Oct 9", "due today", or "overdue {n}d" in red (tooltip "The task's due date"). Not shown when the task has no due date. |
| Title | What is being decided. When the task name has the form "{decision} · {label}", the title is the decision, with the label in grey beside it. Otherwise it is the first bold line of the task's **Proposed Solution**, or the task name when the solution has none. |
| Open Outcome Review icon | Opens the review record in another browser tab (tooltip "Open Outcome Review"). |
| Project link | Opens the project in another browser tab (tooltip "Open Project"). |
| Task link | The task's name. Opens the task in another browser tab (tooltip "Open the Klient task"). |
| by {Submitter} | Who raised the review. Shown only when **Submitter** is set. |
| Reviewer avatar | The reviewer's initials; hover to see the name. Shows "?" when no reviewer is set. |
| Unread dot | Shown on pending reviews you have not opened yet in this browser (tooltip "You have not opened this one yet"). |
| Closed-task chip | "⚠ task {Status}", for example "⚠ task Completed", when the review's task is already Completed or Canceled. Approving such a review usually does nothing (see 2.5). |
| Status badge | Pending Review, Approved or Rejected. Shown when the status filter is **All**. |
| ✓ and ✗ | Quick Approve and Reject. Shown only on pending reviews you are allowed to decide, and hidden while another card is open. See 2.1. |
| Chevron ▾ | Opens or closes the card (tooltip "Open this review"). Clicking anywhere on the row does the same. |

#### Colours

- A red left border marks a High priority review.
- A green tint marks an approved review, and a red tint a rejected one.
- A dark dot marks a review you have not opened yet.
- The waiting time turns red when a review has waited more than a week.

Click **?** in the bar to see this list on screen.

#### The strip under each card

| Review Status | Strip |
| --- | --- |
| Pending Review | **IF YOU APPROVE**, followed by the review's **Completion Action** on one line, with its lines separated by "·". A leading "If you approve, I will:" is left out. When **Completion Action** is blank, the strip shows the task's **Next Step** instead. The strip hides while the card is open, because the full **If you approve** section is shown below it. |
| Approved or Rejected | A banner with the decision on one line: "Approved by {Reviewed By} · {date and time}" (or "Rejected by …"), followed by "· Result: {Execution Status}" once your automation has recorded the result (see 4.5). |

#### How to Use It

1. Scan the priority chip, waiting time and due date to decide which review to open first.
2. Click the row or the chevron to open the card. Click again to close it.
3. Use the project or task link to check the work in context. It opens in another browser tab, so the queue stays where it is.
4. Read the strip under the card to see what approving does, or how a decided review went.

#### Tips

- Select the review number to copy it into a chat or email when you discuss a review.
- The unread dot is remembered in your browser only. In another browser, on another computer, or after clearing site data, pending reviews show as unread again.
- If the reviewer avatar shows "?", the review has no reviewer yet. Use **Reassign** to set one (see 2.4).
- Pending reviews whose task is already closed are shown as one line at the bottom of the list (see 2.5).

### 1.4 Reading a review

Open a card to read the proposed work, the task, what approving does and the task's next step.

#### What it does

Shows the task's current **Proposed Solution** on the left; the task, its **Description**, its **Next step** and the steps under **If you approve** on the right; and the reviewer and the action buttons below.

#### Who it's for

Reviewers deciding whether the proposed work is right.

#### Why use it

You judge the work from the card instead of opening the task, scrolling through its fields, or asking the submitter what approving will do.

#### What the open card shows

| Section | Content | When empty |
| --- | --- | --- |
| **Proposed Solution** (left) | The task's current **Proposed Solution**, with its formatting. Messages marked as described below show as message bubbles. | "No proposed solution yet." |
| **Task** (right) | The task's full name, linked to the task (tooltip "Open the Klient task"). | — |
| **Description** (right) | The task's **Description**. A bold paragraph that starts with "Also checked", and everything after it, folds into a collapsed section with that name. | "No description provided." |
| **Next step** | The task's **Next Step**. | "No next step set." |
| **If you approve** | The review's **Completion Action**. Numbered lines show as steps (see below); other text is shown as written. | "No completion action set - approving only changes the review status." |
| **Reviewer** | The reviewer's name, beside the action buttons. | — |
| ⋯ (More actions) | **⤢ Focus mode**, **↪ Reassign** and, when the review's **Agent Session Id** holds a Salesforce record ID, **Open agent session**, which opens the AI agent session that produced the work in a new tab (see 4.1). | — |
| Action buttons | **✗ Reject**, **💬 Comment** and **✓ Approve** on pending reviews you can decide. Decided reviews keep **Comment**. Pending reviews of closed tasks show **Dismiss — nothing to do** instead of Reject and Approve (see 2.5). | — |

Section labels on the card appear in capital letters on screen.

#### Steps under If you approve

When **Completion Action** is written as numbered lines, such as "1. Send the summary to the client" or "2- Set the task to Ready for QA", each line shows as a numbered step. Lines without a number are left out of the steps.

- **Where it goes.** When a step names a channel, the row shows a tag for it and whether it can be taken back. Email, LinkedIn DM, LinkedIn comment and LinkedIn post are marked "can't undo"; Gmail draft, Follow, Like and Reopen (reopening the task) are marked "can undo".
- **How it went.** After a decision, when your automation writes **Execution Result** lines that start with the same step number, each result shows on its step with ✓ (done, sent, posted and similar), ⏸ (held, skipped, not sent, partly done) or ✗ (failed, error). See 4.5.
- **Clash warning.** If a step says its text goes out one way, for example as a LinkedIn DM, but the message under it in the proposed solution is addressed another way, for example as an email, the warning "Step {n} says {channel}, but the message under it is addressed as {channel}. One of the two is wrong." appears and **Approve** is turned off until someone corrects one of them.

#### Messages in the proposed solution

When the work includes a message, the task's **Proposed Solution** can mark it so that the reviewer sees exactly what will be sent:

| Marked with | Shows as |
| --- | --- |
| A line holding ▼▼▼ before the message and a line holding ▲▲▲ after it | An outgoing message bubble on the right, labelled from the numbered step above it, for example "LinkedIn DM to Jordan Example". |
| A line holding ◁◁◁ before the message and a line holding ▷▷▷ after it | An incoming message bubble on the left, labelled "{name} wrote" (or "They wrote"), for a message being answered. |

Each marker sits on its own line, bold or not. If a review sends text that you have not opened yet, the quick ✓ and the **A** key open the review instead of approving it (see 2.1).

#### How to Use It

1. Open the card.
2. Read **Proposed Solution** on the left. It opens in full; a long **Description** opens shortened. Click **Show all** to read a shortened panel in full, and **Show less** to shorten it again. These appear only when the text is longer than the panel can show.
3. Read **If you approve** to see each step approving starts, and where any text goes.
4. Check **Next step**.
5. Choose **Reject**, **Comment** or **Approve**, or click ⋯ for Focus mode, Reassign or the agent session (see section 2).

#### Tips

- The card always shows the task's current **Proposed Solution**. If it changed after the review was raised, the card warns you and can show what changed (see 1.5).
- **If you approve** describes the outcome; Klient PSA does not carry it out. Your organization's automation does whatever follow-up it is set up to do when the review is approved (see 4.4).
- Reviewer notes are not shown on the card. You see them as "Previous comments" in the queue's Approve, Reject and Comment dialogs, and in **Human Review Notes** on the record's Details tab.

### 1.5 The changed-since-raised warning

A warning on the card tells you when the proposed solution was edited after the review was raised.

#### What it does

Compares the review's **Proposed Solution Snapshot**, the version that was submitted, with the task's current **Proposed Solution**, and warns you when they differ.

#### Who it's for

Reviewers approving work that a person or an agent may have edited since it was submitted.

#### Why use it

Without it, you could approve text you never read, or spend time comparing field history by hand. The warning makes clear that your approval applies to the current version.

![Expanded Outcome Review card with the warning that the proposed solution has changed since the review was raised](https://klient.com/wp-content/uploads/2026/11/outcome-review-proposed-solution-changed-warning-scaled.png)

#### The warning text

"The proposed solution has changed since this review was raised. You are approving the current version, not the one originally submitted." The message starts with a warning sign and appears in the open card, under the two columns, with a **See what changed** button.

#### How to Use It

1. Open the card. If the warning appears, the text under **Proposed Solution** is the current version on the task, not the submitted one.
2. To see the difference, click **See what changed**. Lines marked − ("as proposed") are from the submitted version and lines marked + ("now") are in the current one. Click **Hide changes** to close it.
3. To read the whole submitted version, click ⋯ and choose **Focus mode**, then click **Show submitted version**. The heading changes to "Proposed Solution — as submitted".
4. Click **Show current version** to go back.
5. Approve only if you agree with the current version. Otherwise reject it, or add a comment if the change needs discussion.

#### Tips

- The queue shows the changed lines; Focus Mode shows either whole version. **See what changed** is open on one card at a time, and a very long text shows "(too large to compare line by line)" instead.
- The warning needs a **Proposed Solution Snapshot**. A review raised without one never shows the warning, even when the task changes.
- Editing the task's **Proposed Solution**, including from the queue's **Edit** button, changes it for every review of that task and never changes the snapshot. Reviews of that task that have a snapshot then show the warning.

### 1.6 Editing the task and the completion action inline

Correct the proposed solution, description, next step or what approving does without leaving the review.

#### What it does

Pencil (Edit) buttons on the open card change the task's **Proposed Solution**, **Description** and **Next Step**, and the review's **Completion Action**, in place.

#### Who it's for

Reviewers who want to tighten the work before approving it, and team members updating a task in response to feedback.

#### Why use it

A small fix no longer means opening the task in another tab, editing it and coming back to the queue. You correct the text and decide in one place.

#### What each Edit button changes

| Section | Button tooltip | Saves to | Editor | Available |
| --- | --- | --- | --- | --- |
| **Proposed Solution** | "Edit the proposed solution" | The task | Rich text | Whenever you can edit the task field |
| **Description** | "Edit the description" | The task | Rich text | Whenever you can edit the task field |
| **If you approve** | "Edit what happens on approval" | The review (**Completion Action**) | Plain text | Pending reviews only |
| **Next step** | "Edit the next step" | The task | Single line, up to 255 characters | Whenever you can edit the task field |

#### How to Use It

1. Open the card and click the pencil beside the section you want to change. You can edit one section at a time.
2. Make your change.
3. Click **Save** (it shows "Saving…" while it works), or **Cancel** to discard the change.
4. Check the confirmation: "Saved to the task" for task fields, or "Saved to the review" for **If you approve**.

#### Messages you might see

- "Could not save. Please try again." The save failed without a more specific reason.
- "That is {n} characters; the field holds {max}." Your text is longer than the field allows.
- "You can view this task but not edit that field. Ask your Salesforce admin for edit access to it."
- "Failed to save: You don't have edit access to this review's task. Ask to be added to the project."

#### Tips

- **Proposed Solution**, **Description** and **Next Step** belong to the task. Saving changes the task itself, so the change shows on every review of that task.
- Task-field edits stay possible after a review is decided. **If you approve** can be edited from the queue only while the review is pending.
- Saving an empty editor clears the field.
- The same pencil buttons are available in Focus Mode (see 3.2).
- **Edit** buttons appear only for fields you are allowed to edit (see 4.3).

## 2. Deciding

### 2.1 Approve and reject

Approve or reject a pending review, with an optional note, from the open card, the quick buttons or the keyboard.

#### What it does

Records your decision: sets **Review Status** to Approved or Rejected, stamps **Reviewed By** and **Reviewed At**, and adds any note to the review's notes.

#### Who it's for

The reviewer, or anyone who can edit the review's task and its decision fields.

#### Why use it

Sign-off is captured on a Salesforce record, with who decided and when, instead of in an email or chat reply someone has to act on by hand. Your organization's automation can pick up the decision and start the follow-up work.

![Approve this review dialog showing the task, previous comments, a Comment (optional) box and the Confirm Approve button](https://klient.com/wp-content/uploads/2026/11/outcome-review-approve-dialog-with-note-scaled.png)

#### How to Use It

1. Click **✓ Approve** or **✗ Reject** in the open card's action bar, click the quick ✓ or ✗ on a collapsed card, or press **A** or **R** on the highlighted card.
2. In the dialog, "Approve this review?" or "Reject this review?", check the task and project, and read any "Previous comments".
3. Optionally add a note: **Comment (optional)** ("Add a comment...") when approving, or **Reason for rejection (optional)** ("Describe the reason for rejection...") when rejecting.
4. Click **Confirm Approve** or **Confirm Reject**, or press **Ctrl+Enter** (**⌘+Enter** on a Mac). To back out, click **Cancel**, the ✕, or anywhere outside the dialog.

#### What happens after you confirm

- A message confirms the decision: "Approved" (green) or "Rejected" (red).
- **Review Status** becomes Approved or Rejected, **Reviewed By** is set to you and **Reviewed At** to the current date and time.
- If you added a note, it is added to **Human Review Notes** as "{Name} · Approved · yyyy-MM-dd HH:mm" (or "Rejected") followed by your text.
- The card fades out of the list. Under the **All**, **Approved** or **Rejected** status filter it comes back at the next refresh, when you click ↻ or when the queue refreshes itself within a minute.
- It then shows the decided banner, for example "Approved by Jane Doe · Oct 9, 2026, 10:15 AM".
- Klient PSA makes no other change. Any follow-up comes from your organization's automation (see 4.4).

#### Tips

- The decision buttons appear only on pending reviews, and only when you can edit the review's decision fields (see 4.3).
- The quick ✓ and ✗ are hidden while another card is open, so a stray click can't decide a review you are not reading.
- Before approving, check for the change warning (1.5) and read **If you approve**.
- If the review sends text you have not opened yet (see 1.4), the quick ✓ opens the review in Focus Mode instead of approving it, and **A** opens the card, with the message "Read it first: This review sends text. Opening it so you can see exactly what goes out."
- If a step and its message disagree about where the text goes, **Approve** is turned off and **A** shows "Cannot approve this one" with the reason (see 1.4).
- The button always reads **Approve**, whatever the steps do. Read the steps under **If you approve** to see what it starts.
- If someone decided the review before you, you see "This review was already approved by {name}. Refresh to see the latest." (see 2.3).
- If you lack edit access to the task, the dialog shows "Failed to save decision: You don't have edit access to this review's task. Ask to be added to the project."

### 2.2 Comments

Add a note to a review without deciding it, before or after the decision.

#### What it does

Adds a dated note to the review's **Human Review Notes**. The review's status doesn't change, and you are not recorded as the reviewer.

#### Who it's for

Reviewers asking a question or recording feedback, and colleagues adding context before the reviewer decides.

#### Why use it

Questions about the work stay on the review, in order, where the next reader sees them, instead of in a chat thread nobody can find later.

#### How to Use It

1. Open a card and click **💬 Comment**. It is on pending, approved and rejected reviews.
2. In the "Add a comment" dialog, read any "Previous comments", then type your note in the **Comment** box ("Add a comment...").
3. Click **Save Comment**. A "Comment saved" message confirms it and the queue reloads.

#### Comment rules

- A comment needs at least 10 characters. Shorter text shows "Please provide at least 10 characters in your comment."
- An empty comment is refused with "A comment needs some text."
- Notes are added at the end and never overwritten, as "{Name} · Comment · yyyy-MM-dd HH:mm" followed by the text, newest last.
- **Human Review Notes** holds up to 32,768 characters in total. A note that would take it past that is refused.
- You can comment on pending, approved and rejected reviews.

#### Tips

- A comment changes only **Human Review Notes**. **Review Status**, **Reviewed By** and **Reviewed At** stay as they are, so a comment never counts as a decision.
- In Focus Mode, the box is labelled **Comment (required)** and the dialog has no "Previous comments" list.
- In the queue, notes are visible only as "Previous comments" in the Approve, Reject and Comment dialogs. The full notes are on the record's **Details** tab.

### 2.3 Decisions are final

Once a review is approved or rejected, the decision cannot be changed from the queue or Focus Mode. You can still comment on it.

#### What it does

Locks the decision. A decided review can't be approved or rejected again, and its **Completion Action** can't be edited from the queue or Focus Mode. Comments can still be added.

#### Who it's for

Reviewers working in a shared queue, and anyone who relies on **Reviewed By** to know who decided.

#### Why use it

When two reviewers open the same review, only the first decision counts. Follow-up automation isn't triggered by a second, conflicting decision, and **Reviewed By** always names the person who decided.

#### How to Use It

1. If you try to decide a review that someone has already decided, the dialog shows "This review was already approved by {name}. Refresh to see the latest." (or "rejected").
2. Click **Refresh** to see the review's current status.
3. If the work needs another look after a rejection, raise another review for the task in your organization's usual way.

#### What you can still do after a decision

- Add a comment (see 2.2).
- Reassign the review (see 2.4).
- Edit the task's **Proposed Solution**, **Description** and **Next Step** (see 1.6). These change the task, not the decision.

#### Tips

- On the record page, **Review Status**, **Reviewed By**, **Reviewed At**, **Execution Status**, **Executed At**, **Execution Result**, **Agent Session Id**, **Proposed Solution Snapshot** and the review number are read-only. Users with the Salesforce **Edit Read Only Fields** permission, usually admins, can still change them.
- **Human Review Notes** can be edited on the record page. Every change to it is kept in the review's field history (see 4.1).
- **Completion Action** can still be changed with the record's standard **Edit** button after a decision, even though the queue and Focus Mode no longer allow it.
- A review with a blank **Review Status** never appears in the queue and can't be decided.

### 2.4 Reassigning a review

Hand a review to another user from the Review Queue.

#### What it does

Changes the review's **Reviewer** to the person you pick and mentions them in Chatter on the review. It first checks that the person can edit the review's task.

#### Who it's for

Reviewers who are away or not the right person for the work, and leads balancing review work across a team.

#### Why use it

When a review lands with the wrong person, you hand it over from the queue instead of asking someone to edit the record and then chasing the person yourself.

![Reassign Review dialog with a user search box, a search result and the Selected confirmation above the Reassign button](https://klient.com/wp-content/uploads/2026/11/outcome-review-reassign-review-dialog-scaled.png)

#### How to Use It

1. Open the card, click ⋯ (tooltip "More actions") and choose **↪ Reassign**.
2. In the "Reassign Review" dialog, type at least 2 characters of a name in **Search for a user** ("Type a name...").
3. Select the person. Up to 10 active users matching by name or email appear. The dialog confirms "✓ Selected: {name}".
4. Click **Reassign**. A "Reassigned" message confirms the change.

#### Messages you might see

- "Please select a user first." You clicked **Reassign** before picking anyone.
- "That person cannot edit this review's task, so they could not open or decide it. Give them access to the task first, for example by adding them to the project."
- "Failed to reassign: You don't have edit access to this review's task. Ask to be added to the project."

#### Tips

- Reassign changes **Reviewer** only. **Reviewer (Resource)** keeps its value; update it on the record if your organization uses it.
- **Reassign** is also shown on decided reviews. It changes who is named as reviewer; it does not reopen the review or change the decision.
- The person you pick gets a Chatter mention saying the review "has been reassigned to you" (see 4.2).
- Focus Mode has no **Reassign**. Click **Exit focus** and reassign from the queue.
- **Reassign** appears in the ⋯ menu only when you can edit the review's **Reviewer** field.

### 2.5 Dismissing reviews of closed tasks

Clear a pending review whose task is already closed, in one click.

#### What it does

Shows a pending review whose task is already Completed or Canceled as one line at the bottom of the queue, with a **Dismiss** button that rejects it with a note saying why.

#### Who it's for

Reviewers clearing out reviews of work that was finished or dropped some other way.

#### Why use it

Approving a review of a closed task usually changes nothing, so it is not really waiting for a decision. Instead of reading and rejecting each one, you clear it in one click, and the note records why.

#### What the line shows

⚠ (tooltip "The task is already closed, so approving this would execute nothing"), the review number, what is being decided, the task link, "task {Status} — nothing to do", **Dismiss** and the chevron. These lines always sit below the other reviews, whatever the sort.

#### How to Use It

1. To check the review before clearing it, click the line to open it. The open card offers **Dismiss — nothing to do** instead of Reject and Approve.
2. Click **Dismiss**. The review is rejected straight away, with no dialog, and this note is added to **Human Review Notes**: "Dismissed: the task was already closed, so there was nothing to do here - done elsewhere."

#### Tips

- A review whose **Completion Action** starts by reopening the task (its first step begins with "Reopen") stays a normal review, because approving it does something.
- Dismiss is a rejection: **Review Status** becomes Rejected and **Reviewed By** and **Reviewed At** are set, so automation that watches **Review Status** runs as it does for any rejection.
- **Dismiss** appears only when you are allowed to decide the review (see 4.3).
- Other reviews of closed tasks, such as decided ones, keep their normal card with a "⚠ task {Status}" chip.

## 3. Focus Mode

### 3.1 Opening and leaving Focus Mode

Focus Mode shows one review full screen, with the proposed solution in the centre and nothing else competing for attention.

#### What it does

Opens a full-screen view of a review when you open its record or choose **Focus mode** from a queue card's ⋯ menu, and closes with **Exit focus** or **Esc**.

#### Who it's for

Reviewers reading long proposed solutions, and anyone who opens an Outcome Review record.

#### Why use it

A long proposal is hard to judge on a crowded record page. Focus Mode clears the screen so you read the work in full and decide on the same screen.

#### How to Use It

1. Open an Outcome Review record, from the queue's Open Outcome Review icon, global search, a Chatter mention or the **Outcome Reviews** tab. Focus Mode opens automatically. Or, in the Review Queue, open a card, click ⋯ (More actions) and choose **⤢ Focus mode**.
2. To leave, click **Exit focus** in the top bar (tooltip "Exit focus mode (Esc)") or press Esc. If you opened Focus Mode from the queue, you return to the queue.
3. To reopen it on the record page, click **Focus mode**, shown with the hint "Read the proposed solution with nothing else on screen".

#### Tips

- Esc backs out one layer at a time: an open dialog first, then an edit in progress, then Focus Mode itself.
- Your admin can set the Focus Mode component on the record page to wait for a click, using the Lightning App Builder option **Require a click to enter focus mode** (off by default). When it is on, the record page shows the **Focus mode** button instead of opening Focus Mode automatically.
- Focus Mode works on desktop only. On a phone, the review opens on the standard record page.

### 3.2 Reading and deciding in Focus Mode

Read every part of a review, compare versions, and approve, reject or comment without leaving Focus Mode.

#### What it does

Shows the proposed solution in the centre; the description, next step and completion action in sheets along the bottom; and the **Reject**, **Comment** and **Approve** buttons. Switches between the submitted and current versions when they differ, and shows the recorded result once a decision has been carried out.

#### Who it's for

Reviewers who want to read carefully, compare versions and decide in one place.

#### Why use it

Comparing what was submitted with what is on the task today usually means digging through field history. Focus Mode shows either version with one click, so you know exactly what you are approving.

![Outcome Review Focus Mode with the proposed solution centred, sheet toggles bottom left and Approve bottom right](https://klient.com/wp-content/uploads/2026/11/outcome-review-focus-mode-pending-review-scaled.png)

#### Focus Mode layout

| Area | What it contains |
| --- | --- |
| Top bar | **Exit focus**, the priority chip, task link, project link, age, reviewer initials, status badge and an "Esc" hint. |
| Centre | The change warning when it applies, with **Show submitted version** or **Show current version**; the heading "Proposed Solution" (or "Proposed Solution — as submitted"); the proposed solution, or "No proposed solution yet."; and, on a decided review, the line "{Status} by {Reviewed By} on {date}." |
| Bottom bar | Sheet toggles **Description**, **Next step** and **If you approve** (one sheet open at a time; the Description sheet is headed "Task description"), the decision buttons **Reject** and **Approve**, and **Comment**, which stays on decided reviews. When the review's **Agent Session Id** holds a Salesforce record ID, it also shows an **Open agent session** link that opens that session in a new tab. |
| **If you approve** sheet | The review's **Completion Action**, as written. On a decided review whose result has been recorded, a **Result** section follows: the status (Done, Partly done, Failed, Nothing to do, or Not carried out yet), "carried out {date and time}" when **Executed At** is set, and the **Execution Result** text with any web addresses as links, or "No result recorded." (see 4.5). |

#### How to Use It

1. Read the proposed solution in the centre. If the change warning appears, click **Show submitted version** to compare, then **Show current version** to return.
2. Click **Description**, **Next step** or **If you approve** in the bottom bar to open that sheet. Only one sheet is open at a time.
3. Click **Approve**, **Reject** or **Comment**.
4. In the dialog, add text if you want to: **Notes (optional)** ("Add notes...") when approving, **Reason for rejection (optional)** ("Describe the reason for rejection...") when rejecting, or **Comment (required)**, at least 10 characters, when commenting.
5. Click **Confirm Approve**, **Confirm Reject** or **Save Comment**. The same confirmation messages as in the queue appear.
6. After a decision, Focus Mode stays open, shows the decided line and hides **Reject** and **Approve**. **Comment** stays.

#### Tips

- Focus Mode dialogs don't show "Previous comments". Read earlier notes in the queue's dialogs or on the record's **Details** tab.
- Focus Mode has no **Reassign**. Use the Review Queue (see 2.4).
- The pencil (Edit) buttons described in 1.6 are also available in Focus Mode. The **Proposed Solution** pencil is hidden while you are viewing the submitted version.
- Focus Mode shows the proposed solution and the **If you approve** text as written, without the message bubbles and step rows of the queue (see 1.4).
- The decision buttons appear only on pending reviews you are allowed to decide. The same decision rules apply as in the queue (see 2.3).

## 4. Records, notifications and access

### 4.1 The Outcome Review record

Each review is an **Outcome Review** (`Krow__Outcome_Review__c`) record attached to one Klient task.

#### What it does

Stores the review: the task and project, priority, reviewer and submitter, the proposed solution as submitted, the AI agent session behind the work, what approving does, the reviewer notes, the decision, and what happened when the decision was carried out.

#### Who it's for

Salesforce admins building automation and reports, and reviewers who need the complete record.

#### Why use it

Every review and decision is a Salesforce record you can report on, trace and use in automation, instead of a message buried in someone's inbox.

An Outcome Review is a child of its Klient task: each review belongs to one task and can't be moved to another. Reviews are numbered automatically as OR-00000001, OR-00000002 and so on. Deleting a task deletes its reviews.

#### Record page

- The **Outcome Review Record Page** has the highlights panel at the top, the Focus Mode component, the **Related** and **Details** tabs (**Details** opens first), and **Activity** and Chatter in the sidebar.
- Focus Mode opens over the page when the record loads (see 3.1). Click **Exit focus** to see the tabs.
- Open a record from the queue's Open Outcome Review icon, global search, the reviewer's Chatter mention or the **Outcome Reviews** tab. Besides Recently Viewed, the tab has the list view **Approved - not fully executed** (see 4.5).
- No Outcome Reviews related list is on the Task, Project or Project Resource page layouts by default.

![Outcome Review record page Details tab showing Task, Priority, Reviewer, Review Status, Reviewed By, Reviewed At and the read-only Agent Session Id](https://klient.com/wp-content/uploads/2026/11/outcome-review-record-details-decision-fields-scaled.png)

#### Fields

The **Outcome Review Layout** groups these fields into the sections Review, People, If approved, Decision, Reviewer notes, Carried out, Result, Audit and Proposed solution at submission.

| Label (API name) | What it holds | Set by |
| --- | --- | --- |
| **Name** (`Name`) | The review number, for example OR-00000001. Read-only. | Salesforce, automatically |
| **Task** (`Krow__Task__c`) | The task this review is for. Required; links the review to one Klient task. | Whoever raises the review |
| **Project** (`Krow__Project__c`) | The project of the reviewed task. Used by the queue's **Project** filter. | Whoever raises the review, from the task. Not filled automatically. |
| **Review Status** (`Krow__Review_Status__c`) | Pending Review (default), Approved or Rejected. Read-only on the layout; history tracked. | The reviewer's decision in the queue or Focus Mode |
| **Priority** (`Krow__Priority__c`) | High, Normal (default) or Low. Raise or lower it to reorder the Review Queue. | Whoever raises the review; editable on the record |
| **Reviewer** (`Krow__Reviewer__c`) | The user responsible for approving or rejecting. Setting or changing it posts a Chatter mention (see 4.2). History tracked. | Whoever raises the review; **Reassign**; record edit |
| **Reviewer (Resource)** (`Krow__Reviewer_Resource__c`) | The Project Resource assigned to review this. | Whoever raises the review; record edit. Not changed by **Reassign**. |
| **Submitter** (`Krow__Submitter__c`) | The user who raised this review. Shown on the card as "by {Submitter}". | Whoever raises the review. Not filled automatically. |
| **Submitter (Resource)** (`Krow__Submitter_Resource__c`) | The resource that produced the work: an agent or a person. | Whoever raises the review |
| **Reviewed By** (`Krow__Reviewed_By__c`) | The user who made the decision. Read-only on the layout; history tracked. | The decision, automatically |
| **Reviewed At** (`Krow__Reviewed_At__c`) | The date and time of the decision. Read-only on the layout; history tracked. | The decision, automatically |
| **Completion Action** (`Krow__Completion_Action__c`) | Plain text (up to 32,768 characters) describing what happens if you approve. Shown under **If you approve**. History tracked. Klient PSA does not carry it out. | Whoever raises the review; the reviewer's inline edit while pending |
| **Human Review Notes** (`Krow__Human_Review_Notes__c`) | Notes from reviewers, newest last (rich text, up to 32,768 characters). Editable on the layout; history tracked. | Approve, reject and comment notes, appended automatically |
| **Proposed Solution Snapshot** (`Krow__Proposed_Solution_Snapshot__c`) | The Proposed Solution as submitted (rich text, up to 32,768 characters). Drives the change warning (see 1.5). Read-only on the layout. | Whoever raises the review, as a copy of the task's **Proposed Solution**. Not filled automatically. |
| **Agent Session Id** (`Krow__Agent_Session_Id__c`) | The AI agent session that produced the work under review, for example an Agentforce messaging session (text, up to 255 characters). When it holds a Salesforce record ID (15 or 18 characters), the queue card's ⋯ menu and Focus Mode show an **Open agent session** link that opens that record in a new tab. Any other value, such as an external agent's session reference, is shown on the record only. Read-only on the layout. | The agent or Flow that raises the review |
| **Execution Status** (Krow__Execution_Status__c) | Whether the decision was carried out: Not executed, Done, Partly done, Failed or Nothing to do. No default: blank means nothing records execution for this review. Shown on the decided card as "Result: {value}" ("Not carried out yet" for Not executed). Read-only on the layout; history tracked. | Your automation or agent, after the decision (see 4.5) |
| **Executed At** (Krow__Executed_At__c) | When the decision was carried out. Read-only on the layout; history tracked. | Your automation or agent |
| **Execution Result** (Krow__Execution_Result__c) | What was done, item by item, with links (plain text, up to 32,768 characters). Lines that start with a step number show on that step under **If you approve**. Read-only on the layout; history tracked. | Your automation or agent |

#### Task fields shown on the review

These fields belong to the Klient task, not the review. The queue and Focus Mode show their current values and let permitted users edit them (see 1.6).

- **Proposed Solution** (`Krow__Proposed_Solution__c`), rich text
- **Description** (`Krow__Description__c`), rich text
- **Next Step** (`Krow__Next_Step__c`), text up to 255 characters

#### Tips

- The decision fields are read-only on the page layout so that decisions are made in the queue or Focus Mode. Users with the Salesforce **Edit Read Only Fields** permission can still edit them.
- Nine fields are tracked in field history: **Review Status**, **Completion Action**, **Reviewer**, **Reviewed By**, **Reviewed At**, **Human Review Notes**, **Execution Status**, **Executed At** and **Execution Result**. See the changes in the **Outcome Review History** related list on the Related tab. For the long text fields (**Completion Action**, **Human Review Notes**, **Execution Result**), the history records only that the field changed, not the old and new text.
- To show reviews on tasks or projects, or to add more list views to the **Outcome Reviews** tab, ask your admin.

### 4.2 Reviewer notifications in Chatter

Klient PSA tells the reviewer about a review with an @mention on the review's Chatter feed.

#### What it does

Posts on the review's Chatter feed, mentioning the reviewer, when a review is created with a **Reviewer** or its **Reviewer** changes to a different person.

#### Who it's for

Reviewers, who learn that a review is waiting for them, and anyone following the review.

#### Why use it

Reviewers hear about waiting work through the Salesforce notifications they already get, so nobody has to message them to say a review is ready.

![Outcome Review Chatter feed with a post that mentions the reviewer and says they have been assigned a new review](https://klient.com/wp-content/uploads/2026/11/outcome-review-chatter-reviewer-mention.png)

#### Posts

| When | Post text |
| --- | --- |
| A review is created with a **Reviewer** | "@{Reviewer} you have been assigned a new review. Priority: {Priority} — {Task Name}" |
| **Reviewer** changes to a different person, by **Reassign** or a record edit | "@{Reviewer} this review has been reassigned to you. Priority: {Priority} — {Task Name}" |

#### How to Use It

1. When you are mentioned, open the review from the mention.
2. Focus Mode opens with the record. Read the work and decide (see 3.2).

#### Tips

- The post is made on the review's own Chatter feed, as the user who made the change.
- Nothing is posted for status changes, comments or edits, or when **Reviewer** is saved with the same person.
- If Chatter is turned off in your org, no post is made and the review still saves.
- The submitter is not notified of decisions. If submitters need to know, your organization's automation can tell them when **Review Status** changes (see 4.4).

### 4.3 Who can see and act on reviews

Access to a review follows its task, and each action appears only for users allowed to take it.

#### What it does

Decides who can see, decide, comment on, reassign and edit reviews, based on the Klient permission set groups and on access to the review's task.

#### Who it's for

Salesforce admins setting up reviewers, and reviewers wondering why a button is missing.

#### Why use it

Reviews inherit the task's security, so admins don't maintain separate sharing for reviews. People who can work on the task can review it; others can't.

#### Access comes from the task

- Reviews have no owner. If you can see a task, you can see its reviews.
- To create, edit, decide or delete a review, you need edit access to its task, for example by being added to the project.
- Deleting a task deletes its reviews.
- Customer community users have no access to Outcome Reviews.

#### Permission set groups

| Permission set group | Access to Outcome Reviews |
| --- | --- |
| Klient Admin (Klient_Admin) | Full access |
| Klient User (Klient_User) | Create, read, edit and delete |
| Klient User No Currency (Klient_User_No_Currency) | Create, read, edit and delete |
| Klient User Read Only (Klient_User_Read_Only) | Read only. The queue shows reviews with no action buttons and no **Edit** buttons. |
| Klient_Customer (Klient_Customer) | None |

In **Klient User**, **Klient User No Currency** and **Klient Admin**, **Execution Status**, **Executed At** and **Execution Result** can be edited, so the user your automation or agent runs as can record results; **Klient User Read Only** can read them. If your org assigns its own permission sets instead of these groups, your admin must add Outcome Review access to them, including these three fields.

#### Why a button is missing

Buttons you can't use are hidden rather than shown and then refused.

| Button | Shown when |
| --- | --- |
| Approve, Reject, ✓ and ✗ | The review is pending and you can edit **Review Status**, **Reviewed By** and **Reviewed At**. ✓ and ✗ are also hidden while another card is open and on reviews of closed tasks. |
| Comment | You can edit **Human Review Notes**. Shown on pending and decided reviews. |
| Dismiss | The review is pending, its task is closed, and you can edit **Review Status**, **Reviewed By** and **Reviewed At**. |
| Reassign | You can edit **Reviewer**. It is in the card's ⋯ menu. |
| **Edit** on **If you approve** | The review is pending and you can edit **Completion Action**. |
| **Edit** on **Proposed Solution**, **Description** or **Next step** | You can edit that field on the task. |

#### Access messages

- "You can view this review but not change it. Ask your Salesforce admin for edit access to Outcome Reviews."
- "You don't have edit access to this review's task. Ask to be added to the project."
- "You can view this task but not edit that field. Ask your Salesforce admin for edit access to it."
- "Review not found." The review no longer exists or you can't see it.

#### How to Use It

1. If the decision buttons are missing, check that the review is still **Pending Review**.
2. If it is pending, ask to be added to the review's project so you can edit its task.
3. If you still can't act, ask your admin to assign Klient User (Klient_User), Klient User No Currency (Klient_User_No_Currency) or Klient Admin (Klient_Admin).

### 4.4 Raising reviews and acting on decisions with your own automation

Your organization decides when reviews are raised and what happens after a decision; Klient PSA provides the record, the queue and Focus Mode in between.

#### What it does

Lets your own Flows, Apex, integrations or AI agents raise reviews on tasks, and gives them a single trigger point, the **Review Status** change, to act on the decision.

#### Who it's for

Salesforce admins and developers connecting Outcome Review to their processes.

#### Why use it

Each team has its own sign-off points. You add a human approval step wherever your process needs one in Salesforce, and start the follow-up work automatically once someone decides, with no one copying decisions from email into records.

#### Raising reviews

Klient PSA never creates reviews on its own. Reviews are raised by your organization's Flow, Apex, integration, AI agent or data load, or created by hand from the **Outcome Reviews** tab. The user or process creating a review needs edit access to its task. Nothing fills **Project**, **Proposed Solution Snapshot** or **Submitter** for you, so set them when you create the review.

| Field | What to set | Why it matters |
| --- | --- | --- |
| **Task** (`Krow__Task__c`) | The task whose work is being reviewed. Required. | Links the review to the task; access to the review follows the task. |
| **Reviewer** (`Krow__Reviewer__c`) | The user who should decide. They need edit access to the task to open and decide the review. | Receives the Chatter mention and appears on the card. |
| **Project** (`Krow__Project__c`) | The task's project. | Without it, the review never appears under the queue's **Project** filter. |
| **Priority** (`Krow__Priority__c`) | High, Normal or Low. Defaults to Normal. | Orders the queue. |
| **Proposed Solution Snapshot** (`Krow__Proposed_Solution_Snapshot__c`) | A copy of the task's **Proposed Solution** at the moment the review is raised. | Turns on the change warning and the submitted version in Focus Mode. |
| **Completion Action** (Krow__Completion_Action__c) | Plain text describing what approving will do. Write each step on its own numbered line ("1.", "1-" or "1)") to show the steps as rows, and name the channel, such as Email or LinkedIn DM, when a step sends text. | Shown to the reviewer under **If you approve**, step by step. |
| **Submitter** (`Krow__Submitter__c`) | The user raising the review. | Shown on the card as "by {Submitter}". |
| **Agent Session Id** (`Krow__Agent_Session_Id__c`) | Optional. When an agent raised the review, the session that produced the work, for example an Agentforce messaging session. A Flow can set it in the same **Create Records** element as the other fields. | When it holds a Salesforce record ID, reviewers get an **Open agent session** link in the queue card's ⋯ menu and in Focus Mode. |

You can also set **Submitter (Resource)** and **Reviewer (Resource)** to the project resources involved, an agent or a person. Leave **Review Status** at its default, Pending Review: a review with a blank status never appears in the queue.

#### Acting on decisions

- A decision only changes the review: **Review Status** becomes Approved or Rejected, **Reviewed By** and **Reviewed At** are set, and any note is added to **Human Review Notes**. Klient PSA does nothing else, and it does not carry out the **Completion Action** text.
- **Review Status** changing to Approved or Rejected is the trigger point for follow-up automation, for example a record-triggered Flow on the Outcome Review that runs when **Review Status** changes. Your automation can update the task, notify the submitter or start the next piece of work.
- A comment does not change **Review Status**, so automation that watches **Review Status** doesn't run on a comment.
- When your automation carries out an approved review, have it set **Execution Status**, **Executed At** and **Execution Result** so that reviewers see the result (see 4.5).
- For building Flows, see Salesforce's Flow Builder documentation.

#### Tips

- Write **Completion Action** in plain words that match what your automation actually does on approval, so the reviewer knows what they are agreeing to.
- Copy **Project** from the task when you create the review, so project filters work.
- To show a message the work will send as a bubble, put it in the task's **Proposed Solution** between a line holding ▼▼▼ and a line holding ▲▲▲, under the numbered step that sends it. Put a message being answered between ◁◁◁ and ▷▷▷ (see 1.4).
- Changing **Reviewer** from automation also posts the reassignment mention (see 4.2).

### 4.5 Recording what happened after a decision

Your automation records on the review whether the decision was carried out, so reviewers and admins see the result without asking.

#### What it does

Three fields, **Execution Status**, **Executed At** and **Execution Result**, hold what your automation or agent did with the decision. The queue and Focus Mode show them on decided reviews, and a list view finds approvals that were not fully carried out.

#### Who it's for

Salesforce admins and developers whose automation carries out approved reviews, and reviewers checking that what they approved actually happened.

#### Why use it

Once a review is approved, the next question is whether the follow-up happened. Instead of checking the task, the inbox or the agent's logs, you read the result on the review, and stuck approvals show up in one list.

#### Execution Status values

| Value | Meaning |
| --- | --- |
| (blank) | Nothing records execution for this review. The queue and Focus Mode show no result. Every review starts blank. |
| Not executed | Your automation has the decision but has not carried it out yet. Shown as "Not carried out yet". |
| Done | Everything in the **Completion Action** was carried out. |
| Partly done | Some steps were carried out and others were not. |
| Failed | Your automation tried and failed. |
| Nothing to do | There was nothing to carry out, for example after a rejection, or an approval that changes nothing. |

#### Where the result shows

- **Queue card:** the decided banner ends with "· Result: {status}", for example "Approved by Jane Doe · Oct 9, 2026, 10:15 AM · Result: Done". While **Execution Status** is blank, the banner leaves the result out.
- **Open card:Execution Result** lines that start with a step number show on that step under **If you approve**, with ✓, ⏸ or ✗ (see 1.4).
- **Focus Mode:** the **If you approve** sheet ends with a **Result** section (see 3.2).
- **Record page:** the Carried out and Result sections, and the **Outcome Review History** related list.
- **Outcome Reviews tab:** the list view **Approved - not fully executed** lists approved reviews whose **Execution Status** is Not executed, Partly done or Failed, with Task, Project, Review Status, Reviewed At, Execution Status and Executed At.

#### How to Use It

1. In the Flow, Apex or agent that carries out approved reviews, set **Execution Status** to Not executed when it picks up a decision it will not act on straight away.
2. When it finishes, set **Execution Status** to Done, Partly done, Failed or Nothing to do, and **Executed At** to the current date and time.
3. Write **Execution Result** as one line per step, starting with the step's number from the **Completion Action**, for example "1. Done: task set to Ready for QA" and "2. Failed: the email bounced". Include links to anything it created.
4. Check the **Approved - not fully executed** list view for approvals that need attention.

#### Tips

- The three fields are read-only on the page layout because automation writes them. The user it runs as needs edit access to them (see 4.3).
- If nothing in your org carries out decisions, leave **Execution Status** blank. The queue then shows no result, rather than "Not carried out yet" on every review.
- Write each result in plain words: "failed" or "error" shows ✗; "skipped", "held", "not sent" or "nothing to do" shows ⏸; "done", "sent", "posted" or "updated" shows ✓.
- A result shows only on decided reviews.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Opening the Review Queue | Review Queue | Open the queue of reviews waiting for a decision from the App Launcher, and move through it with the keyboard. |
| 1.2 | Sort and filter | Review Queue | Sort by priority, date or number; filter by status, reviewer, project and task; search by task name or review number. |
| 1.3 | Review cards | Review Queue | Read each review's summary row, how long it has waited and when its task is due, and the strip that says what approving does or how it was decided. |
| 1.4 | Reading a review | Review Queue | Open a card to read the proposed solution, the task, each step approving starts and the next step. |
| 1.5 | The changed-since-raised warning | Review Queue | See when the proposed solution was edited after the review was raised, and which lines changed. |
| 1.6 | Editing the task and the completion action inline | Review Queue | Correct task text or what approving does without leaving the review. |
| 2.1 | Approve and reject | Deciding | Record a decision, with an optional note. |
| 2.2 | Comments | Deciding | Add a dated note, before or after the decision, without deciding. |
| 2.3 | Decisions are final | Deciding | Understand why a decided review can't be decided again and what you can still change. |
| 2.4 | Reassigning a review | Deciding | Hand a review to another user who can edit the task. |
| 2.5 | Dismissing reviews of closed tasks | Deciding | Clear a pending review whose task is already closed in one click. |
| 3.1 | Opening and leaving Focus Mode | Focus Mode | Open a review full screen and exit back to the record or queue. |
| 3.2 | Reading and deciding in Focus Mode | Focus Mode | Compare submitted and current versions and approve, reject or comment. |
| 4.1 | The Outcome Review record | Records, notifications and access | Know what each review field holds and who sets it. |
| 4.2 | Reviewer notifications in Chatter | Records, notifications and access | Let reviewers know a review is assigned or reassigned to them. |
| 4.3 | Who can see and act on reviews | Records, notifications and access | Understand access through the task and the permission set groups. |
| 4.4 | Raising reviews and acting on decisions with your own automation | Records, notifications and access | Set the right fields when raising reviews and trigger follow-up work on the decision. |
| 4.5 | Recording what happened after a decision | Records, notifications and access | Record whether an approved review was carried out, show the result to reviewers, and find the ones that were not. |

**Total Features: 18**
