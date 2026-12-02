---
title: "STAFFY1: AI Resource Management Assistant for Salesforce"
type: "Feature Spotlight"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2WLKA0"
keywords: "STAFFY1, AI resource management, Salesforce resource management, Agentforce resource planning, PSA capacity planning, resource utilization Salesforce, staffing gaps, resource matching, Klient PSA agent, conversational AI PSA"
---

# STAFFY1: AI Resource Management Assistant for Salesforce

> Meet STAFFY1, the Agentforce resource-management agent for Klient PSA that scans capacity, finds staffing gaps, proposes best-fit resources with reasoning, and writes assignments only after you approve them.

*Feature Spotlight · [STAFFY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2WLKA0)*

---

Klient Feature Spotlight

# STAFFY1: Ask Who Is Free. Get an Answer, Not a Report.

Resource managers already have the data. What they lack is a fast way to ask it a question. STAFFY1 reads your live Klient PSA schedules, tells you who is available, where the gaps are and who should fill them, then books the work once you approve it. Powered by Agentforce.

Published on August 2026

Imagine opening Klient PSA on Monday morning and simply asking, in plain English, who has room this week. No report to build, no filter set to maintain, no cross-checking the planner against a spreadsheet. You get a ranked table of every active resource, their utilization, their free hours, and a colour-coded status. Then you ask which tasks are under-staffed, and who is the best fit for each one, and the answers keep coming from the same conversation. That is STAFFY1, the Klient PSA resource-management agent. It reads your real schedule data, explains its reasoning, and never changes a record until you say so.

## Why It Matters

Resource management rarely fails for lack of data. It fails because the data lives in a grid that has to be read, filtered and reconciled by hand, every single week, while the answers go stale underneath you. STAFFY1 collapses that work into a question. Here is what it operates on:

| 14 Conversational topics Capacity, forecasting, gaps, matching, risk, scheduling, assignments and governance. | 30 Actions available Fourteen are read-only. The other sixteen write only behind an explicit approval. | 12 wks Forecast horizon See the week a person frees up, and the week they tip into overload. | 0 Writes without your approval Every change previews first. Nothing is saved until you confirm that preview. |
| --- | --- | --- | --- |

STAFFY1 lives in a chat panel your administrator places wherever your team works, on a Home page, an app page, a record page or its own tab. It uses the same availability math as the Klient PSA Resource Planner, so its numbers reconcile with the tool your managers already trust: scheduled task hours, plus approved time off, plus holidays, divided by each resource's work-schedule capacity.

One scoping rule is worth knowing up front. STAFFY1 counts hours on **active** projects, meaning a status of In Progress or At Risk. Work sitting on Pipeline, On Hold, Complete or Canceled projects is left out. The planner grid applies no status filter at all, so STAFFY1 reads lower for anyone still holding hours on a finished or paused project, and identical everywhere else. At-risk work deliberately counts, because troubled delivery consumes real capacity.

## Fourteen Topics. Thirty Actions. One Approval Gate.

The capabilities group into four jobs a resource manager actually does each week.

| Read the team Capacity scan for a single week, or any window up to thirteen — ranked on what each person can sustain every week, not on a total one idle week can flatter. Utilization heatmap across up to twelve weeks. Plan against actual logged hours for a completed week. Detail cards for one named resource, project or task. | Find and fill the gaps Flagged tasks classified as at risk, under-staffed or over-staffed by exact hour comparison. Best-fit resource proposals with reasoning. The full resource-request workflow, from raising a role to booking it. |
| --- | --- |
| Protect the plan A combined sweep of over-allocations, deadline risks and cascading gaps. What-if checks before you commit. A guided flow for moving work off someone who is over-loaded. | Write it back Book, edit, move or clear scheduled hours. Add, remove or swap who is on a project. Raise and book resource requests. Create tasks and projects. All behind a preview and a confirmation. |

## What Each Action Looks Like

A capacity scan returns every active resource with utilization, planned hours, free hours and a status: Available below 90 percent, At capacity between 90 and 100 percent, Over-allocated above 100 percent. You narrow it the way you would actually ask, for example "which Consultants have at least 30 hours free next week", and the filters combine into a single request.

A match proposal names one resource per open task and shows its reasoning in plain language, scored on free hours, role, skills and prior history on that project. It will never propose anyone already at or above 100 percent utilization, so a suggestion cannot create a new over-allocation. Do not like it? Ask for someone else and STAFFY1 returns the next-best candidate, excluding whoever it already suggested.

Booking hours reads naturally too, and the wording matters. "20h/week for July" books a weekly rate; "4 hours every day" books a daily rate; a bare "8 hours" is a total spread across the period. Whichever you use, STAFFY1 shows a week-by-week preview of exactly where the hours land before anything is written.

## The Monday Staffing Call, Before and After

| Before 1. Open the Resource Planner and read utilization week by week. 2. Run a task report to find work that is behind or unstaffed. 3. Check individual resources for skills and current commitments. 4. Cross-check approved time off and holidays. 5. Note candidates in a spreadsheet, then key them in by hand. The information exists. Reassembling it every week is the tax. | After 1. Ask for a full staffing review and get capacity, gaps, matches and conflicts in one pass. 2. Adjust or reject individual proposals in the conversation. 3. Approve, read the preview, confirm. The review becomes a conversation with a decision at the end. |
| --- | --- |

## Is STAFFY1 Safe to Run in My Salesforce Org?

- **It cannot write without your explicit approval.** Every write action previews the change first and applies only after you confirm that specific preview. Agreeing to something earlier in the conversation never carries forward.
- **The bulk write is gated on the server, not just in the chat.** An approval is accepted only when the same proposal set was previewed first and carries the confirmation value issued with that preview. STAFFY1 cannot write a set you never saw.
- **Destructive changes show their blast radius.** Removing someone from a project also removes their task assignments, requests and scheduled hours, and the preview lists every one before you confirm.
- **It runs as you.** Sharing rules, profile restrictions and field-level security all apply, and every write is stamped in the Salesforce audit trail with the name of the user who triggered it, not the agent.
- **Administrators can fence it in.** Standing instructions can exclude specific projects, tasks, resources or timesheet rows from every answer, enforced inside the actions so no rephrasing gets around them.

## The STAFFY1 Spec Sheet

Data access, output, and requirements. Click any section to expand.

📖What STAFFY1 ReadsClick to toggle

- Klient PSA projects and tasks, with status, dates, estimated hours and ownership
- Weekly schedules on project assignments and task assignments
- Resource records, roles, work schedules and target utilization
- Skills and certifications, used to score match proposals
- Approved time off and holiday schedules, which reduce available capacity
- Logged timesheet hours, read only by the plan-against-actual variance report
- Resource requests, applications and placeholder assignments

Capacity figures count active projects only, meaning In Progress or At Risk. Archived projects and projects excluded from the planner are always ignored.

✅What STAFFY1 Can ChangeClick to toggle

- Create task assignments from approved match proposals
- Book, edit, move or delete scheduled hours, on a project or a single task
- Add, remove or swap a resource on a project, including all dependent records
- Set a task owner or contributor, put an assignment on hold, release it, or reassign it
- Raise a resource request, propose a resource against it, and book it
- Create tasks and projects, and update task, project and booking-status fields

Every one of these previews first and applies only on your explicit confirmation. Fourteen of the thirty actions cannot write at all.

⚙What You Need to Run ItClick to toggle

- Klient PSA installed, with your resources and schedules already maintained in it
- Salesforce Agentforce enabled in the org
- The STAFFY1 package installed and the agent activated
- The **STAFFY1 Agent Access** permission set assigned to each user. It is the only permission set STAFFY1 ships
- A Klient PSA license per user. STAFFY1 needs no separate license of its own
- The STAFFY chat component added to a page in Lightning App Builder, since it is not placed automatically

## Your staffing reviews run themselves now.

The data was always there. What changes is the distance between a staffing question and a defensible answer, and then between that answer and the record that reflects it. Start read-only if you like, running capacity scans and conflict checks while every change still happens in the planner. The write actions are waiting when your team is ready, and they stay behind an approval gate either way.

### Screenshots

![STAFFY1 resource management agent for Klient PSA with the tagline Assigning the right person to each task, noting that STAFFY1 reads your Klient PSA projects and tasks to surface who has capacity, which tasks need resourcing and what is at risk, and proposes the right resource for every staffing gap. Powered by Agentforce.](https://klient.com/wp-content/uploads/2026/08/S4.jpg)

### Pricing

$1,000 USD

One-time add-on

Plus ~20 Salesforce Flex Credits per execution, purchased from Salesforce.

### At a Glance

**Built on** Agentforce Employee Agent
**Lives on** any Lightning page, Home page recommended
**Audience** Resource managers, delivery leaders and project managers
**Language** English
**Reads** Klient PSA schedules, work schedules, time off, holidays and, for variance, logged timesheets
**Writes** Assignments, schedules, resource requests, projects and tasks, only after you approve the preview
**Requires** Klient PSA 51.11 or later and Agentforce enabled

## Common Questions About STAFFY1

Click any question to expand.

Q.Can STAFFY1 change my data without my approval?+

No. Every write action previews the change first and applies only after you explicitly confirm that specific preview. Agreement to an earlier, unrelated question never carries forward, which is why STAFFY1 sometimes asks again. The bulk assignment write is gated on the server as well: an approval is accepted only when the same proposal set was previewed first. Fourteen of the thirty actions are read-only and cannot write at all.

Q.Why does STAFFY1 show a lower utilization than the Resource Planner?+

Because STAFFY1 counts active projects only, meaning In Progress or At Risk, and the planner grid has no project-status filter at all. Hours booked on Pipeline, On Hold, Complete or Canceled projects raise the grid's number but not STAFFY1's. The underlying math is identical. Ask what the person is working on and STAFFY1 lists the projects behind the figure, which usually reveals a project status that needs updating.

Q.Are the capacity numbers planned hours or actual logged hours?+

Planned. Every capacity figure comes from schedules and looks forward, and STAFFY1 will never present planned numbers as actuals. The one exception is the variance report: ask "did last week go to plan" and it reads the hours people actually logged on timesheets for a completed week.

Q.How does STAFFY1 decide who to propose for an open task?+

It scores candidates on four inputs: free hours in the target window, their project role against the role the task calls for, their skills and certifications against the skills the task requires, and whether they have worked on that project before. One hard rule sits above the scoring, which is that anyone already at or above 100 percent utilization is excluded, so a match can never create a new over-allocation. Each proposal shows its reasoning so you can judge it.

Q.Can administrators stop STAFFY1 from surfacing certain projects or people?+

Yes. Standing instructions can exclude specific projects, tasks, resources, or timesheet rows from every answer, organisation-wide, and can be scoped to a single project. Enforcement happens inside the actions rather than in the conversation, so a user cannot rephrase a question to work around it. Nothing is excluded until an administrator configures it, and Salesforce sharing still applies underneath.

Q.Why did STAFFY1 book a total instead of hours per day?+

Because an hours phrase with no qualifier is read as a total spread across the whole period. "Book Sam 8 hours for July" books 8 hours in total, not 8 a day. Keep the qualifier and it behaves as expected: "8 hours every day" is a daily rate, "20h/week" is a weekly rate, and "Mon 4, Tue 6" is a weekday split. The week-by-week preview shows exactly where the hours land before anything is saved.

Q.How is STAFFY1 different from the Resource Planner?+

The planner is a grid you read; STAFFY1 is a question you ask. Both use the same availability math, so the numbers reconcile. The planner is better for seeing and manipulating the whole schedule visually. STAFFY1 is better when you have a specific question and do not want to build a view to answer it, and it does things the grid does not: classifying tasks as at risk, under-staffed or over-staffed, proposing a best-fit resource with reasoning, and sweeping for cascading risk. Most teams use both.

STAFFY1 Feature Spotlight, Klient PSA
