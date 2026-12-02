---
title: "Outcome Review - eLearning"
type: "eLearning"
feature: "Outcome Review"
category: "Project Management"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjs0AA"
keywords: "Outcome Review, task approval workflow, review queue, approve and reject work, Salesforce approval queue, human-in-the-loop approval, Klient PSA approvals, Focus Mode, reassign review, reviewer training, eLearning course"
---

# Outcome Review - eLearning

> Self-paced course for reviewers: find reviews in the Review Queue, read the proposed work and spot changes, approve, reject or comment, use Focus Mode, and reassign. Eight lessons and a seven-question knowledge check.

*eLearning · [Outcome Review](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjs0AA)*

---

Outcome Review is the human-in-the-loop approval step for task work in Klient PSA. A named reviewer approves or rejects work that a colleague or an AI agent proposes on a task, inside Salesforce. This course is for reviewers and anyone who asks for reviews.

## In this course you'll learn

- What an Outcome Review is and what follows a decision
- Finding, sorting and filtering reviews in the Review Queue
- Reading the work and spotting changes made after submission
- Approving, rejecting and commenting, and why decisions are final
- Reading and deciding in Focus Mode
- Reassigning a review, and who is notified

## What an Outcome Review is

An **Outcome Review** asks one person to sign off work proposed on a Klient PSA task. Each review, numbered like **OR-00000001**, belongs to one task, and you need edit access to that task to decide it.

Step through the three cards.

#### Where reviews come from

Your org's own automation raises them (a Flow, Apex, an integration or an AI agent), or someone clicks **New** on the **Outcome Reviews** tab. Klient PSA never creates reviews by itself.

#### What you decide

Approve or reject, with an optional note, or comment without deciding. A decision records your name and the time on the review, and it is final.

#### What happens next

A decision changes only the review. Your org's automation, for example a Flow that runs when **Review Status** changes, acts on it. Ask your admin what approval leads to.

The lessons follow a reviewer's routine: find, read, decide, focus, then hand a review on.

*A real use case: a delivery lead wants every AI-drafted solution signed off by a person, so her admin's Flow raises a review for each draft.*

## Finding your reviews in the Review Queue

Open the **App Launcher**, search for **Outcome Review** and select the **Outcome Review** tab. It isn't in any app's navigation until your admin adds it.

The **Review Queue** opens on your own reviews (**Me**) in **Pending Review**, sorted by **Priority**, with the 200 newest matching reviews. Every control sits in one bar at the top, and each button shows what it is set to. Eight pins mark the main controls; click each one. Click any image in this course to enlarge it.

![Klient PSA Review Queue with the title, count, search box and the sort, status, reviewer and project menus in one bar, and review cards below](https://klient.com/wp-content/uploads/2026/11/klient-psa-outcome-review-queue-pending-review-expanded-1-scaled.png)

**Search** — finds a review by task name or review number (332 finds OR-00000332), among the loaded reviews.

**↻ and ?** — ↻ reloads now (the queue also refreshes itself every minute); ? shows what the colours mean and the keyboard shortcuts.

**Sort** — Priority (High first), Date or Id. Choose the same one again to flip it.

**Status** — All, Pending Review, Approved or Rejected.

**Reviewer** — Me (the default) shows only your reviews; Anyone shows every review you have access to.

**Project** — find a project, then optionally pick one of its tasks in the same menu.

**Review card** — priority, number, how long it has waited (red after a week), when its task is due, what is being decided, project, task, submitter and reviewer, and a dot if you haven't opened it. The strip under it says what approving does, or who decided it and the result.

**✓ and ✗** — approve or reject from the row. They hide while another card is open.

- **Search** — finds a review by task name or review number (332 finds OR-00000332), among the loaded reviews.
- **↻ and ?** — ↻ reloads now (the queue also refreshes itself every minute); ? shows what the colours mean and the keyboard shortcuts.
- **Sort** — Priority (High first), Date or Id. Choose the same one again to flip it.
- **Status** — All, Pending Review, Approved or Rejected.
- **Reviewer** — Me (the default) shows only your reviews; Anyone shows every review you have access to.
- **Project** — find a project, then optionally pick one of its tasks in the same menu.
- **Review card** — priority, number, how long it has waited (red after a week), when its task is due, what is being decided, project, task, submitter and reviewer, and a dot if you haven't opened it. The strip under it says what approving does, or who decided it and the result.
- **✓ and ✗** — approve or reject from the row. They hide while another card is open.

*A real use case: on Monday a project manager filters to her largest project and clears the High-priority reviews first.*

## Reading the work and spotting changes

Click a card's row to open it. Only one card is open at a time. Read it in this order:

- **Proposed Solution**: the proposed work, live from the task, shown in full.
- **Task**: the task's full name, linked to the task.
- **Description**: the task's description. If it's long, it opens shortened and **Show all** expands it.
- **If you approve**: the steps approving starts, each with where its text goes, such as Email or LinkedIn DM, and whether it can be undone. If empty, it reads "No completion action set - approving only changes the review status."
- **Messages**: text the work will send shows as a bubble, so you read exactly what goes out. A review that sends text opens for you to read before it can be approved.
- **Next step**: the task's next step.

If an AI agent did the work and the review is linked to the agent's session in Salesforce, such as an Agentforce messaging session, **Open agent session** in the card's ⋯ menu opens it in a new tab. Focus Mode has the same link in its bottom bar.

### When the work changed after submission

A review can keep a copy of the solution as submitted. If the task's **Proposed Solution** is edited later, the card warns: "⚠ The proposed solution has changed since this review was raised. You are approving the current version, not the one originally submitted."

![Expanded Outcome Review card with the warning that the proposed solution has changed since the review was raised](https://klient.com/wp-content/uploads/2026/11/outcome-review-proposed-solution-changed-warning-scaled.png)

Click **See what changed** to see the changed lines, or compare whole versions in Focus Mode with **Show submitted version**. Reviews raised without a copy never warn.

### Decide it: what would you do?

#### The warning shows, and only a typo was fixed.

Approve. The current version is the one you want to sign off.

#### The warning shows, and the approach has changed.

Click **See what changed**, or compare both versions in Focus Mode. Approve only if you'd sign off the current one; otherwise reject it and say why.

### Editing before you decide

Panels you may change have a pencil (**Edit**) button. **Proposed Solution**, **Description** and **Next step** save to the task, changing every review of it. **If you approve** saves to the review, only while pending.

*A real use case: a consultant improves an AI-drafted solution after submission. The reviewer sees the warning, compares versions and approves knowingly.*

## Deciding: approve, reject or comment

Use the open card's **✗ Reject**, **💬 Comment** or **✓ Approve**, the quick ✓ and ✗ on its row, or the **A** and **R** keys on the highlighted card. Each opens a dialog with the task, its project and any **Previous comments**.

![Approve this review dialog showing the task, previous comments, a Comment (optional) box and the Confirm Approve button](https://klient.com/wp-content/uploads/2026/11/outcome-review-approve-dialog-with-note-scaled.png)

Previous comments lists the review's notes, oldest first.

Step through the three choices.

#### ✓ Approve

- Dialog: **Approve this review?**
- Note: **Comment (optional)**
- Confirm: **Confirm Approve**
- Result: **Review Status** becomes Approved, with you in **Reviewed By** and the time in **Reviewed At**.

#### ✗ Reject

- Dialog: **Reject this review?**
- Note: **Reason for rejection (optional)**
- Confirm: **Confirm Reject**
- Result: **Review Status** becomes Rejected, and the card's banner says who rejected it and when.

#### 💬 Comment

- Dialog: **Add a comment**
- Note: **Comment**, at least 10 characters
- Confirm: **Save Comment**
- Result: your note is added, the review's status doesn't change, and you aren't recorded as the reviewer. You can comment on decided reviews too.

### A decision is final

After you approve or reject, the card fades out; under **All**, **Approved** or **Rejected** it comes back at the next refresh, within a minute. A decided review can't be decided again, and **If you approve** can't be changed from the queue, but you can still comment. Trying again shows, for example, "This review was already approved by Jane Doe. Refresh to see the latest." It can still be reassigned.

Once your org's automation carries out the decision, the banner adds the result, for example "Approved by Jane Doe · Oct 9, 2026, 10:15 AM · Result: Done". A pending review whose task is already closed sits at the bottom as one line: **Dismiss** rejects it with a note that there was nothing to do.

Notes are kept with their author, action and time in **Previous comments** and in **Human Review Notes** on the record's **Details** tab.

*A real use case: a reviewer unsure about a data fix records her question as a comment, asks the consultant directly and approves once answered.*

## Focus Mode

**Focus Mode** shows one review full screen, with nothing around the proposed solution.

- **To open it**, choose **Focus mode** from an open queue card's ⋯ menu, or open the review record, where it starts by itself unless your admin set it to wait for a click on **Focus mode**.
- **To leave**, click **◂ Exit focus** or press **Esc**, which backs out one layer at a time: a dialog, then an edit, then Focus Mode.

Four pins mark the layout; click each one.

![Outcome Review Focus Mode with the proposed solution centred, sheet toggles bottom left and Approve bottom right](https://klient.com/wp-content/uploads/2026/11/outcome-review-focus-mode-pending-review-scaled.png)

**◂ Exit focus** — the top bar also shows priority, task and project links, age, reviewer and status.

**Proposed Solution** — centred. If it changed, Show submitted version and Show current version switch between the two.

**Description ▾, Next step ▾, If you approve ▾** — sheets, one open at a time. After a decision, If you approve also shows the result your automation recorded.

**✗ Reject, 💬 Comment, ✓ Approve** — decide without leaving. Comment stays after a decision.

- **◂ Exit focus** — the top bar also shows priority, task and project links, age, reviewer and status.
- **Proposed Solution** — centred. If it changed, Show submitted version and Show current version switch between the two.
- **Description ▾, Next step ▾, If you approve ▾** — sheets, one open at a time. After a decision, If you approve also shows the result your automation recorded.
- **✗ Reject, 💬 Comment, ✓ Approve** — decide without leaving. Comment stays after a decision.

Dialogs here read **Notes (optional)**, **Reason for rejection (optional)** and **Comment (required)**, without previous comments. After you decide, Focus Mode stays open and shows who decided and when.

💡 Focus Mode has no Reassign button; use the queue to hand a review on.

*A real use case: a solution architect reads a long AI-drafted migration plan full screen and checks If you approve before deciding.*

## Reassigning and notifications

### Handing a review on

Open the card, click ⋯, choose **↪ Reassign**, type at least two characters of a name or email, pick the person (**✓ Selected:** confirms it), then click **Reassign**.

![Reassign Review dialog with a user search box, a search result and the Selected confirmation above the Reassign button](https://klient.com/wp-content/uploads/2026/11/outcome-review-reassign-review-dialog-scaled.png)

Klient PSA first checks that the new reviewer can edit the review's task.

If they can't, you'll see "That person cannot edit this review's task, so they could not open or decide it. Give them access to the task first, for example by adding them to the project." Reassigning a decided review changes the reviewer, not the decision.

### Who gets notified

The reviewer is @mentioned in Chatter on the review when it's raised with a reviewer and whenever the reviewer changes, for example "@Jane Doe you have been assigned a new review. Priority: High — Update the billing rates".

![Outcome Review Chatter feed with a post that mentions the reviewer and says they have been assigned a new review](https://klient.com/wp-content/uploads/2026/11/outcome-review-chatter-reviewer-mention.png)

The mention is posted as whoever assigned or reassigned the review.

Decisions, comments and edits notify no one, so tell the submitter about your decision yourself unless your org's automation does. With Chatter off, no mention is posted, but the change still saves.

*A real use case: before going on leave, a reviewer reassigns her pending reviews to a colleague on the project, who gets a mention for each.*

## Best practices

#### Use the keyboard for a long queue

J and K move between cards, Enter opens one, A approves and R rejects.

#### Read the change warning before you approve

Approve signs off the current version; See what changed shows the difference.

#### Check If you approve while the review is pending

If you want a different outcome, edit it before you decide.

#### Give a reason when you reject

Rejected cards point people to the notes.

#### Comment to ask, decide when you're sure

Comments don't change the decision and notify no one.

#### Check access before you reassign

Add your stand-in to the project first.

## FAQ

#### I approved a review and it vanished, even with All selected. Where did it go?

It's still there. Decided cards fade out, then come back under **Approved** and **All** at the next refresh, within a minute, or straight away when you click **↻**.

#### I approved the wrong review. How do I undo it?

You can't: a decided review is final. If the work needs another look, ask whoever raises reviews in your org for a new one on the task.

#### I can see reviews, but there are no Approve or Reject buttons.

They're hidden on decided reviews and when you don't have edit access. If you should be deciding, ask your Salesforce admin for edit access to Outcome Reviews.

#### A review I'm expecting doesn't show when I filter by project.

The filter uses the review's own **Project** field, so a review raised without one never appears. Clear the project and search by task name or review number, with **Anyone** selected if you aren't its reviewer.

#### The person who submitted the work says they never heard back.

Klient PSA doesn't notify submitters about decisions. Tell them yourself, or ask your admin whether your org's automation does.

Where do Outcome Reviews come from?

- Klient PSA raises one whenever a task is completed
- Your org's own automation, or a person who creates one
- The Review Queue generates them every night

Klient PSA never creates reviews by itself. Your org's automation or a person raises them.

You click ✓ Approve and confirm. What happens? Select all that apply.

- Review Status changes to Approved
- You're recorded as Reviewed By, with the time
- Klient PSA starts the follow-up work itself
- The decision is final

A decision changes only the review, and it is final. Follow-up work comes from your org's automation.

Adding a comment records you as the review's reviewer.

- True
- False

A comment only adds a note. The review's status doesn't change.

A card warns that the proposed solution changed after the review was raised. What does Approve sign off?

- The version originally submitted
- The current version on the task
- Nothing until the submitter confirms

The current version. To compare, open Focus Mode and click Show submitted version.

Match each place to what you do there.

- Review QueueFind, sort and filter your reviews
- Focus ModeRead one proposed solution full screen and decide
- Reassign ReviewHand a review to someone who can edit its task
- The review's Chatter feedWhere the reviewer is @mentioned

Triage in the queue, read in Focus Mode, hand on with Reassign.

What happens when you reassign a review? Select all that apply.

- Klient PSA checks the new reviewer can edit the task
- The new reviewer is @mentioned in Chatter
- An approved review goes back to Pending Review
- You can do it from Focus Mode

Reassign checks access, changes only the reviewer and mentions them in Chatter. It's in the queue, not Focus Mode.

When you approve or reject a review, Klient PSA notifies the person who submitted it.

- True
- False

Only reviewers are notified. Tell the submitter yourself unless your org's automation does.
