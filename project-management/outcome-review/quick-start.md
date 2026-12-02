---
title: "Outcome Review - Quick Start Guide"
type: "Quick Start Guide"
feature: "Outcome Review"
category: "Project Management"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfji0AA"
keywords: "outcome review, outcome review quick start, review queue, focus mode, approve task work, reject task work, approve and reject work, task approval workflow, reassign review, reviewer, proposed solution, salesforce approval queue, human-in-the-loop approval, klient psa approvals, search by OR number"
---

# Outcome Review - Quick Start Guide

> Open your Review Queue in Klient PSA, find and read pending reviews, use Focus Mode, approve, reject or comment, and reassign a review to someone else.

*Quick Start Guide · [Outcome Review](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfji0AA)*

---

Quick Start Guide

# Outcome Review

Outcome Review is the task approval workflow in Klient PSA. When work proposed on a task, by a person or an AI agent, needs your sign-off, you read it and approve or reject it from one review queue in Salesforce.

### In This Guide

- [1. Open your Review Queue](#open-queue)
- [2. Find the reviews waiting for you](#find-reviews)
- [3. Read the work](#read-work)
- [4. Approve, reject or comment](#decide)
- [5. Hand a review to someone else](#reassign)
- [6. Quick Reference](#quick-reference)
- [7. Troubleshooting](#troubleshooting)

---

## 1. Open your Review Queue

### Go to the Outcome Review tab

1. Click the **App Launcher** (grid icon).
2. Search for **Outcome Review** and click it.

If your admin added the tab to your app, you can also open **Outcome Review** from the app's navigation bar.

The number beside the **Review Queue** title shows how many reviews are listed. The queue refreshes itself every minute; click **↻** to load the latest reviews straight away. When a review is assigned to you, you are @mentioned in a Chatter post on that review.

![Klient PSA Review Queue opened on the reviewer's own reviews, with sort, status and Reviewer (Anyone / Me) filters and an expanded review card with Approve and Reject buttons](https://klient.com/wp-content/uploads/2026/11/klient-psa-outcome-review-queue-pending-review-expanded-1-scaled.png)

## 2. Find the reviews waiting for you

### Filter, sort and search the queue

The queue opens on your own reviews waiting for a decision, highest priority first. Each card shows how long the review has waited (red after a week), when its task is due, the reviewer's initials (hover to see the name), and a dot if you haven't opened it yet. Each filter is a button in the bar at the top that shows what it is set to; click it to change it.

- **Status** — **Pending Review** is the default. Choose **All**, **Approved** or **Rejected** to see other reviews.
- **Reviewer** — **Me** is the default and shows only reviews where you are the reviewer. Choose **Anyone** to see every review you have access to.
- **Sort** — choose **Priority**, **Date** or **Id**. Choose the same one again to flip the direction.
- **Project** and **Task** — find and pick a project to see only its reviews. A task list then appears in the same menu: optionally pick one of the project's tasks instead of **All Tasks**.
- Search box — type part of a task name, or a review number such as 332 for OR-00000332, in **Search task or OR number**.
- **?** — shows what the colours mean and the keyboard shortcuts: **J** and **K** move between cards, **Enter** opens one, **A** approves and **R** rejects.

## 3. Read the work

### Open a review card

Click a card's row to open it and read the following. Only one card is open at a time.

- **Proposed Solution** — the work being proposed, as it is on the task now.
- **Task** — the task's full name, linked to the task.
- **Description** — the task description.
- **If you approve** — the steps approving starts. A step that sends text shows where it goes, such as Email or LinkedIn DM, and whether it can be undone.
- Messages — when the work sends a message, it shows as a bubble, so you see exactly what goes out.
- **Next step** — the task's next step.
- **Open agent session** — in the card's ⋯ menu, when an AI agent did the work and the review is linked to the agent's session in Salesforce, such as an Agentforce messaging session. It opens the session in a new tab.

The **Proposed Solution** opens in full. A long **Description** opens shortened: click **Show all** to read it in full. If the work was edited after the review was raised, the card warns you: "The proposed solution has changed since this review was raised. You are approving the current version, not the one originally submitted." Click **See what changed** to see which lines changed.

### Read in Focus Mode

Focus Mode shows the proposed solution full screen. Open a card, click ⋯ and choose **Focus mode**, or open the review record, where Focus Mode opens on its own (if the record shows a **Focus mode** button instead, click it).

- Click **Description**, **Next step** or **If you approve** in the bottom bar to open that sheet.
- Click **Open agent session** in the bottom bar, when it is shown, to open the agent session behind the work in a new tab.
- If the work has changed, click **Show submitted version** to read the original, and **Show current version** to switch back.
- Click **Exit focus** or press Esc to leave. If you came from the queue, you return to it.

![Outcome Review Focus Mode with the proposed solution centred, sheet toggles bottom left and Approve bottom right](https://klient.com/wp-content/uploads/2026/11/outcome-review-focus-mode-pending-review-scaled.png)

## 4. Approve, reject or comment

### Make a decision

1. On a pending review, click the quick ✓ (Approve) or ✗ (Reject) on the card, or open the card and click **Approve**, **Reject** or **Comment**. Focus Mode has the same buttons in its bottom bar. If the review sends a message you haven't opened yet, ✓ opens it so you can read it first.
2. The dialog ("Approve this review?", "Reject this review?" or "Add a comment") shows the task, the project and, in the queue, previous comments.
3. Add a note if you want one. It is optional when you approve (**Comment (optional)**) or reject (**Reason for rejection (optional)**). A comment needs at least 10 characters.
4. Click **Confirm Approve**, **Confirm Reject** or **Save Comment**.

In Focus Mode the note fields read **Notes (optional)**, **Reason for rejection (optional)** and **Comment (required)**.

![Approve this review dialog showing the task, previous comments, a Comment (optional) box and the Confirm Approve button](https://klient.com/wp-content/uploads/2026/11/outcome-review-approve-dialog-with-note-scaled.png)

### What happens next

- **Approve or reject:** an "Approved" or "Rejected" message confirms it and you are recorded in **Reviewed By**. The card fades out of the queue; Focus Mode stays open and shows who decided and when.
- **Comment:** "Comment saved" appears and the review stays pending. A comment doesn't record you as the reviewer.
- **Decisions are final:** nobody can approve or reject a review again once it is decided. You can still add a comment.
- **Result:** once your organization's automation carries out the decision, the decided card can show the result, for example "Result: Done".
- **Follow-up:** a decision changes only the review. Your organization's own automation handles what happens next.

#### Don't see the buttons?

If a pending review has no **Approve**, **Reject** or **Comment** buttons, you have read-only access. Ask your Salesforce admin for edit access.

### Clear reviews of closed tasks

A pending review whose task is already closed shows as one line at the bottom of the queue, because approving it would do nothing. Click **Dismiss** to clear it: the review is rejected with a note that there was nothing to do.

## 5. Hand a review to someone else

### Reassign a review

1. In the Review Queue, open the card, click ⋯ and choose **Reassign**.
2. In **Search for a user**, type at least 2 characters of a name or email.
3. Select the person, then click **Reassign**. The new reviewer is @mentioned in Chatter.

The new reviewer must be able to edit the review's task. If they can't, you see: "That person cannot edit this review's task, so they could not open or decide it. Give them access to the task first, for example by adding them to the project."

Reassign is available only in the Review Queue, not in Focus Mode.

![Reassign Review dialog with a user search box, a search result and the Selected confirmation above the Reassign button](https://klient.com/wp-content/uploads/2026/11/outcome-review-reassign-review-dialog-scaled.png)

## 6. Quick Reference

| Action | How |
| --- | --- |
| Open the Review Queue | **App Launcher** → **Outcome Review** |
| Load the latest reviews | **↻** (the queue also refreshes itself every minute) |
| Read full screen | ⋯ → **Focus mode** on an open card, or open the review record |
| Approve or reject | ✓ / ✗ on the card, **Approve** / **Reject**, or the **A** / **R** keys |
| Find a review by number | Type its number in the search box |
| Clear a review of a closed task | **Dismiss** |
| Hand a review over | ⋯ → **Reassign** (Review Queue only) |
| Leave Focus Mode | **Exit focus** or Esc |

## 7. Troubleshooting

### Common Issues

#### Issue: "This review was already approved" (or rejected)

**Cause:** Someone else decided it after your list loaded, and decisions are final.

**Solution:**

1. Click **↻** to see the latest.

#### Issue: "You don't have edit access to this review's task"

**Cause:** You can see the review but can't edit its task.

**Solution:**

1. Ask to be added to the project.

#### Issue: Approve is greyed out

**Cause:** A step under **If you approve** and the message under it disagree about where the text goes, so approving either reading isn't safe. The warning above the steps says which one.

**Solution:**

1. Ask whoever raised the review to correct the step or the message, or reject it with a note.

#### Issue: "You are signed out"

**Cause:** Your Salesforce session ended while the queue was open.

**Solution:**

1. Click **Reload and sign in**. Anything you typed after the bar appeared was not saved.

### Next Steps

- See the Outcome Review Feature Reference for everything else a reviewer can do, such as editing the proposed solution or next step from a card.
