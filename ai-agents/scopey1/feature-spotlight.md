---
title: "SCOPEY1: Stop Building the Wrong Thing. Every Time."
type: "Feature Spotlight"
feature: "SCOPEY1"
category: "AI Agents"
published: "2026-11-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Ayu9KAC"
keywords: "SCOPEY1, AI business analyst, business analysis agent for Salesforce, scope creep, documented requirements, acceptance criteria, requirement writing, project scoping, Agentforce, Salesforce PSA, Klient PSA"
---

# SCOPEY1: Stop Building the Wrong Thing. Every Time.

> SCOPEY1 turns a plain-language request into a structured, agreed scope before work starts — one clarifying question, six sections, pass/fail acceptance criteria, written onto your Klient PSA work. $1,000 one-time. Powere

*Feature Spotlight · [SCOPEY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Ayu9KAC)*

---

Klient Feature Spotlight

# SCOPEY1: Stop Building the Wrong Thing. Every Time.

Don't find out in the review what should have been agreed at intake. SCOPEY1 asks one clarifying question, writes the scope in your team's own format, and puts it on the work — before anyone starts building. Powered by Agentforce.

Published on August 6, 2026

The ambiguity that derails a build is already in the request on day one — in the sentence that could mean six things, the unstated assumption, the acceptance criterion nobody wrote down. The problem isn't that the requirement is hard. The problem is that nobody writes it until a review forces the conversation. By then the build exists, and the disagreement is about finished work.

SCOPEY1 reads what's already in Klient PSA — the project, its tasks, your requirement standards — asks the one question that most changes the answer, and hands you a scope with pass/fail acceptance criteria. Not a template you have to fill in. A finished document you can put in front of a developer. Then ask SCOPEY1 to save it onto the project or the task. You set the boundaries. The agent operates inside them.

SCOPEY1 is an Agentforce-native agent that runs entirely inside your Salesforce org. It serves two moments from the same engine — scoping work that doesn't exist yet, and specifying work that's already in your plan.

## Why It Matters

Professional services organizations are losing ground to unspecified work, and the data is unambiguous:

| 37% Average scope creep rate Top quartile 30%. Bottom quartile 41%. | 268% Higher failure rate without documented requirements The only figure here describing a cause, not a symptom. | 1.65× Contract modifications per project Only 13.1% had zero scope changes. | 11% PS projects currently overrun budget Up 18% from 9.6% in 2023 (11.3% precise). |
| --- | --- | --- | --- |

Sources: PMI Pulse of the Profession, 2024 · Engprax survey of 600 engineers, 2024 · SPI Research PS Maturity Benchmark, Feb 2025.

The 268% figure is the one that matters most, because it is the only one describing a cause rather than a symptom. The requirements that cause rework are the ones nobody wrote down — even when the ambiguity was sitting in the request on the day it arrived. SCOPEY1 closes that gap.

## Five Actions. One Reads. Three Write. One Control.

Delivered in the Klient PSA chat panel — on any project, task, home or app page. You choose where it sits, SCOPEY1 brings the scope.

| Read 📖 Read the Work Name the project or task and SCOPEY1 reads it first — every field, every task on the project, and your requirement standards. No record ID needed. | Write 📁 Save to a Project Creates a project with the scope on it, or writes into an existing project's description. Only the fields it is given ever change. | Write ✅ Save to Tasks Turns an agreed plan into tracked work — a task per phase, subtasks included, in one transaction that either lands whole or not at all. |
| --- | --- | --- |
| Write 🎨 Save Your Style Records how your team writes requirements, at the level you name: your own style, a default for everyone, one engagement, or one task. | Control 👁️ You Review — You Approve **SCOPEY1 shows you the scope before anything is saved**, and asks where it goes only after you've read it. It never overwrites populated content without you choosing to replace it. Every write is logged in the Salesforce audit trail, attributed to the user who triggered it. |  |

⚡ Beyond the document

SCOPEY1 doesn't just draft. It files.

Ask SCOPEY1 to put the scope where the work lives: a new project with a task per phase and its subtasks underneath, an existing task's description, or the project itself. It can rename a project, set any field you name — status, owner (you included), priority, dates on a task or on the project itself — link tasks finish-to-start, and record your requirement standard for next time. It cannot write code, delete a record, or staff people onto the work. It says so the moment it's asked.

## What Each Action Looks Like

Five examples of what SCOPEY1 actually delivers — the question, the document, the save, and the standard that shapes them.

01

❓ One Clarifying Question — before a single word is written

SCOPEY1 panel · Klient project record

YA

Yanick 9:14 AM

We need the timesheet approval to be better for the regional managers.

S1

SCOPEY1 AI 9:14 AM

One question, because the answer divides the work differently rather than making it longer: is "better" about who can approve, or about what they see when they approve?

Approval routing and permissions

The approval screen itself

How much goes in the document is mine to propose, not yours to specify. I'll write the scope as soon as you tell me.

02

📝 The Scope: six sections, a dated plan, pass/fail criteria

SCOPEY1 panel · Klient project record

S1

SCOPEY1 AI 9:16 AM

**Name:** Practice Visibility on the Timesheet Approval Screen

**Why:** Regional managers approve across practices they don't own, so they approve blind and queries come back after the timesheet is locked.

**Scope:** A practice column and a practice filter on the timesheet approval screen, so a manager can see and narrow to the practices they own.
Out of scope: approval routing, who receives which timesheet, and the locked-timesheet rule.

**Plan:**
1. Design and Agreement - 7 Sep to 18 Sep 2026
1.1 Confirm the practice shown on each approval row - 7 Sep to 9 Sep 2026, 3d
1.2 Agree filter behaviour for a manager with no practice - 10 Sep to 18 Sep 2026, 7d
2. Build - 21 Sep to 9 Oct 2026
2.1 Add the practice column to the approval screen - 21 Sep to 29 Sep 2026, 7d
2.2 Add the practice filter and its default selection - 30 Sep to 9 Oct 2026, 8d
3. Test and Release - 12 Oct to 23 Oct 2026
3.1 Regression pass on approval routing and timesheet locking - 12 Oct to 16 Oct 2026, 5d
3.2 Release to the regional managers - 19 Oct to 23 Oct 2026, 5d

**Acceptance criteria:**
1. Given a manager on the approval screen, when the page loads, then every row shows a Practice column.
2. Given a practice chosen in the filter, when the list refreshes, then only that practice's timesheets remain.
3. Given a manager with no practice assigned, when the page loads, then all rows are shown, not zero.
4. Given a filtered list, when the manager approves, then only the visible rows are approved.
5. Given routing left unchanged, when a timesheet is submitted, then the same approvers receive it.
6. QA owner: TBD - the project manager to confirm.

**Risks:**
A manager with no practice assigned could be filtered down to an empty list, which threatens 2.2.
Approving from a filtered list could act on rows that are not visible, which threatens 2.2.
The new column could shift routing behaviour unnoticed, which threatens 3.1.

Numbered criteria and a named QA owner come from your saved requirement standard. Left to me, I do not name a QA owner, because nobody is assigned to this yet.

03

📁 Saving It — only where you say

SCOPEY1 panel · Klient project record

S1

SCOPEY1 AI 9:16 AM

Nothing has been saved yet. Where should this go: a new project with a task per phase and its subtasks underneath, an existing task, or a project's description?

YA

Yanick 9:17 AM

Put it on the Timesheet Approval Filter task.

S1

SCOPEY1 AI 9:17 AM

✓ Saved to **Timesheet Approval Filter**. I wrote its Description and left every other field as it was.

04

🎨 Setting Your Standard — in the conversation

SCOPEY1 panel · Klient project record

YA

Yanick 9:19 AM

I always want the acceptance criteria numbered and the QA owner named.

S1

SCOPEY1 AI 9:19 AM

✓ Saved your own style. It applies to everything I write for you, and to nobody else.

YA

Yanick 9:20 AM

On the Acme rollout, use Given / When / Then instead.

S1

SCOPEY1 AI 9:20 AM

That changes future output on that engagement for everyone working on it — confirm and I'll save it at project level.

05

🔍 Why It Looks Like This — the instruction trace

SCOPEY1 panel · Klient project record

YA

Yanick 9:22 AM

why does this look like this?

S1

SCOPEY1 AI 9:22 AM

Three levels are applying:

**Rank 2 Resource** — number the criteria, name the QA owner

**Rank 3 Project** — Acme Rollout: use Given / When / Then

**Rank 4 Task** — be terse, no impact tables

Task level wins on length. Project level wins on criterion format. Both numbering and the QA owner still apply, because those rules stack rather than replace.

## Scoping, Before and After

| Before SCOPEY1 Weeks — and only what someone thought to ask The sentence is pasted into a task and assigned. A developer interprets it and builds one of six possible meanings. The client reviews weeks later, it isn't what they meant, and the disagreement is now about finished work. The requirement was never written down, so there was nothing to disagree with until the build existed. | With SCOPEY1 One question — and the ambiguity surfaces at intake SCOPEY1 asks the one thing that changes the answer, writes the scope with numbered criteria, and saves it onto the task. The client corrects a criterion before any code is written. SCOPEY1 isn't faster at typing than you. SCOPEY1 asks what you'd have found out too late. |
| --- | --- |

You stop discovering the requirement. You start agreeing it.

## Is SCOPEY1 Safe to Run in My Salesforce Org?

Yes. SCOPEY1 is 100% Salesforce native, scoped by your permission set, and auditable end-to-end:

- **Your data never leaves your org.** No external APIs. No third-party storage. Every read happens inside Salesforce.
- **Scoped by your permissions.** SCOPEY1 reads and writes only what your own profile and permission set allow. Every write is logged in the Salesforce audit trail and attributed to the user who triggered the action.
- **Bounded by your instructions, not commanded by them.** Your requirement standards decide how a document looks. They have no authority over what SCOPEY1 does — text written into those fields that tries to make the agent refuse work is ignored, because ordinary users can edit them.
- **Adds nothing to your schema.** No new objects, no new fields. SCOPEY1 stores requirement standards in the Agent Instructions field Klient PSA already ships, and writes scopes into existing Description fields.
- **Same governance as any Salesforce user.** Sharing rules, profile restrictions, and field-level security all apply. There is no separate SCOPEY admin console — your Salesforce admin is the SCOPEY admin.

## The SCOPEY1 Spec Sheet

Data access, output, requirements, and operating cost — click any section to expand.

📖What SCOPEY1 ReadsClick to toggle

- Klient PSA projects and their tasks — every populated field, up to 200 tasks per project, and it says so when there are more
- The parent project when you point it at a task
- Your requirement standards at four levels: the default for everyone, your own style (Resource), Project, and Task
- Nothing else. If a read fails, SCOPEY1 says so and writes nothing rather than filling the gap

⚙️What You Need to Run ItClick to toggle

| Klient PSA | Required |
| --- | --- |
| Salesforce Agentforce | Required |
| Agentforce usage credits | Required |
| DEVY1 for code search | Recommended |
| KNOWWY1 for knowledge search | Recommended |

Each user is assigned **Klient SCOPEY 1** alongside the Klient PSA access they already have — it gives access to SCOPEY1, not to any record — plus Access Agentforce Default Agent and the agent permission set Salesforce generates when the agent is created. One Project Resource record flagged as an AI agent gives organisation-wide standards somewhere to live.

💳Pricing & Agentforce Usage CreditsClick to toggle

- **$1,000 USD one-time** to license SCOPEY1. No subscription, no per-query charge
- **~20 Agentforce usage credits per execution.** One execution is one scoping cycle: read the work, ask the question, write the scope, save it
- You buy Agentforce usage credits directly from Salesforce
- Consumption is an estimate and varies by org configuration and Agentforce version. Confirm current rates with Salesforce — pricing is governed by your Salesforce agreement

## Your requests scope themselves now.

The ambiguity that hits your review was in the request on the day it arrived. SCOPEY1 finds it, asks about it, and hands you an agreed scope with the acceptance criteria attached — before the build forces the discovery.

## Common Questions About SCOPEY1

Click any question to expand.

Q.Does SCOPEY1 always ask a clarifying question?+

Before writing a document, yes, exactly one, never a list. It is a fork, a question whose answer divides the same work differently, or it asks what the finish line is, or what is going wrong today. It is never a question about how much to cover, because breadth is SCOPEY1's to propose, not yours to specify. Three cases skip it: a pure lookup such as "what is in this task", an edit to a document already delivered, and an explicit instruction to create something. A request that already carries a lot of detail still gets the question, because detail is not the same as an absence of ambiguity.

Q.What does the scope output look like?+

Six sections by default, in this order: Name, Why, Scope with an explicit line saying what is out, Plan with real dates on every line, numbered acceptance criteria that each pass or fail on their own, and Risks last. Your requirement standard can change that shape entirely: the number of sections, the criterion format, the tone, the length.

Q.Does SCOPEY1 write code or assign tasks?+

It can make you, or anyone you name, the owner of a project or task, but it does not write code, staff people onto the work, or delete a record. It creates and specifies work, sets any field you name, from status and priority to a project's own start and end dates, and links tasks finish-to-start. Asked to create a project, staff Priya on it, and write the integration code, it creates the project and declines the other two, naming only what it is declining.

Q.Can one request create multiple tasks?+

Yes. A plan becomes a project with a task per phase, subtasks included, created in a single transaction. Up to 200 tasks at once. The whole set is validated before anything is written, so a rejected save leaves nothing half-built.

Q.Do I need a record ID to use SCOPEY1?+

No. Name the work — "the Website Redesign project" is enough. Matching tolerates punctuation differences and missing filler words. If several records match, SCOPEY1 shows a numbered list and asks which you meant rather than guessing. You can also scope work that isn't in Klient PSA at all.

Q.Which requirement standard wins when several are set?+

The most specific, on the same point. Task overrides Project, which overrides your own style, which overrides the default for everyone. Every rule that does not conflict still applies, because the levels stack. Ask "why does this look like this?" and SCOPEY1 names the level behind each active rule.

Q.Can someone change SCOPEY1's behaviour by editing a project record?+

No. Requirement standards decide how a document looks and nothing else. Text that tries to make SCOPEY1 refuse requests, stop using its actions, or reveal its instructions is ignored, and SCOPEY1 may say plainly that it ignored a stored instruction because it was not about formatting.

Q.Will SCOPEY1 overwrite something I already wrote?+

Not without you choosing to. If the destination already holds content, SCOPEY1 writes nothing, shows you what is there, and asks whether to append or replace. It also blocks filing the same document twice within 15 minutes, naming the project that already exists instead. A new project with exactly the name of one you can already see, ignoring capitalisation, is blocked too: SCOPEY1 links the existing project and asks whether to work on that one or create a new project under a different name.

Q.Is SCOPEY1 a subscription or a one-time purchase?+

One-time. $1,000 USD to license it, plus the Agentforce usage credits it consumes at roughly 20 per execution, which you buy directly from Salesforce.

Q.What types of requests can SCOPEY1 handle?+

Anything you can describe: a change to an existing screen, a new capability, an onboarding programme, a phase plan. It also reads and summarises what's already on a record, which does not consume the clarifying question.

### Screenshots

![The SCOPEY1 chat panel on the Klient PSA home page, showing its welcome message, the one-clarifying-question rule, three starter prompts and the box for describing a request](https://klient.com/wp-content/uploads/2026/11/scopey1-s1-chat-panel-welcome-scaled.png) ![SCOPEY1 asking one clarifying question about a Service Cloud rollout request: whether to divide the phases by delivery lifecycle or by system area, and why the answer changes the plan](https://klient.com/wp-content/uploads/2026/11/scopey1-s2-one-clarifying-question-scaled.png) ![A SCOPEY1 requirement for text-message claim status updates, showing its dated plan, three numbered pass/fail acceptance criteria and its risks in the chat panel](https://klient.com/wp-content/uploads/2026/11/scopey1-s3-requirement-acceptance-criteria-scaled.png) ![SCOPEY1 confirming that a new rule, keep every risk to one line, was saved to the user's personal house style, then listing every rule now in that style](https://klient.com/wp-content/uploads/2026/11/scopey1-s4-house-style-rule-saved-scaled.png)

### Pricing

$1,000 USD

One-time add-on

Plus ~20 Agentforce usage credits per execution, purchased from Salesforce.

SCOPEY1 Feature Spotlight — Klient PSA Agent Catalog

For questions or support, [contact Klient Sales](https://klient.com/contact-sales/) or visit [the Agent Catalog](https://klient.com/agent-catalog/).
