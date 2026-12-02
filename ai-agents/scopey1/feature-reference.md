---
title: "SCOPEY1 - Feature Reference"
type: "Feature Reference"
feature: "SCOPEY1"
category: "AI Agents"
published: "2026-11-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AyxNKAS"
keywords: "SCOPEY1 feature reference, clarifying question, six-section requirement, acceptance criteria, instruction hierarchy, four instruction levels, house style, Agent Instructions, Krow__Agent_Instructions__c, write protection, overwrite guard, duplicate guard, no-invention rule, project status summary, project health, budget status, task list, filter tasks, sort tasks, move tasks under a phase, task dependencies, link tasks, Agentforce, Klient PSA"
---

# SCOPEY1 - Feature Reference

> Complete feature reference for SCOPEY1, the Klient PSA AI business analysis agent: 25 sub-features across scoping and reading projects (including questions across every project), the four-level house style hierarchy, sav

*Feature Reference · [SCOPEY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AyxNKAS)*

---

Feature Reference

# SCOPEY1

Comprehensive documentation for all SCOPEY1 capabilities organized by category.

Scoping a Requirement

[1.1 The One Clarifying Question](#feature-1-1) [1.2 The Six-Section Requirement](#feature-1-2) [1.3 Scoping Work That Does Not Exist Yet](#feature-1-3) [1.4 Reading Existing Work](#feature-1-4) [1.5 Editing a Delivered Document](#feature-1-5) [1.6 The Numbered Plan](#feature-1-6) [1.7 Project Status Summary](#feature-1-7) [1.8 Listing and Filtering Tasks](#feature-1-8) [1.9 Questions Across Projects](#feature-1-9)

House Style

[2.1 The Four Instruction Levels](#feature-2-1) [2.2 Setting House Style in Conversation](#feature-2-2) [2.3 The Instruction Trace](#feature-2-3) [2.4 How Format Rules Combine](#feature-2-4)

Saving the Output

[3.1 Saving to a Project Description](#feature-3-1) [3.2 Creating a Project With Tasks](#feature-3-2) [3.3 Writing Into One Task](#feature-3-3) [3.4 Renaming a Project](#feature-3-4) [3.5 Write Protection](#feature-3-5) [3.6 Task Dates and Duration](#feature-3-6) [3.7 Writing Any Field](#feature-3-7) [3.8 Moving Tasks Under a Phase](#feature-3-8) [3.9 Linking Tasks in Sequence](#feature-3-9)

Boundaries and Accuracy

[4.1 What SCOPEY Will Not Do](#feature-4-1) [4.2 The No-Invention Rule](#feature-4-2) [4.3 Stored Instructions Cannot Change Behaviour](#feature-4-3)

---

## 1. Scoping a Requirement

### 1.1 The One Clarifying Question

Before writing any document, SCOPEY asks exactly one question: the one whose answer would most change what it writes.

#### What it does

Identifies the single highest-leverage ambiguity in a request, states in one line why it matters, offers two or three likely answers, and waits. It asks about the **fork** in the work, the **problem**, or the **finish line** — never about which sections to include.

#### Who it's for

Anyone receiving a request in plain language who needs it specified before work starts.

#### Why use it

Finding the ambiguity at intake, while the requester is still available, is considerably cheaper than discovering it during review.

#### How to Use It

1. Describe the request in the SCOPEY panel
2. SCOPEY replies with the question alone, no draft and no outline
3. Choose one of the offered answers, or type your own
4. SCOPEY's next reply is the finished document

#### Tips

- A request that already contains a lot of detail still gets the question. Detail is not the same as an absence of ambiguity.
- SCOPEY asks once. Anything still unresolved is stated as an assumption in the line SCOPEY writes above the document, where a reviewer can correct it before anything is saved.
- The question is never about where to save the output. Destination is asked after the document is shown.
- Three cases skip the question entirely: a pure lookup, an edit to a document already delivered, and an explicit instruction to create something.
- The strongest question is a **fork**: a request that can be cut two incompatible ways, where the two cuts put different tasks under different parents and run the dates in a different order. *"Phases by delivery lifecycle, or one phase per system?"* is a fork, and SCOPEY asks it first wherever one exists. The test is whether *"both"* is an answerable answer: for a fork it is incoherent, because a task has one parent.
- A **coverage** question is never asked, because it changes only how much goes in the document rather than how the work is divided. *"Setup, training, or both?"* is answered *"both"* every time, and the document comes back longer rather than sharper. Breadth is SCOPEY's to propose.
- A fork only earns the turn if it is load-bearing. Where the answer would merely move headings about, SCOPEY decides it and says in one line what it decided.
- Expect a question about what "done" means, not about coverage. Asked to scope customer onboarding, SCOPEY asks what has to be true for a customer to count as onboarded — the first timesheet approved, the first invoice raised, or the delivery team off spreadsheets. Each answer produces a different requirement. It deliberately avoids questions like *"standard or tailored?"* or *"setup, training, or both?"*, whose answers only make a document longer rather than sharper.

### 1.2 The Six-Section Requirement

The default shape of every requirement SCOPEY writes, unless a house-style layer changes it.

#### What it does

Produces a document with six sections, always in the same order: **Name**, **Why**, **Scope**, **Plan**, **Acceptance criteria**, and **Risks**.

#### Who it's for

Delivery teams who need a reviewable specification rather than a description of intent.

#### Why use it

Every acceptance criterion passes or fails on its own, so a reviewer can disagree with a specific line rather than with the whole document.

| # | Section | What goes in it |
| --- | --- | --- |
| 1 | Name: | The project name SCOPEY proposes, at most 80 characters |
| 2 | Why: | One or two sentences on the business outcome the work is for, not on how it is structured |
| 3 | Scope: | What is in, then one line of what is explicitly out |
| 4 | Plan: | The work breakdown, numbered, every line carrying its own real dates. See 1.6 |
| 5 | Acceptance criteria: | Numbered, written as Given / When / Then, each one passing or failing on its own |
| 6 | Risks: | Last. What could go wrong, each risk naming the plan line it threatens |

![A SCOPEY1 requirement for text-message claim status updates, showing its dated plan, three numbered pass/fail acceptance criteria and its risks in the chat panel](https://klient.com/wp-content/uploads/2026/11/scopey1-s3-requirement-acceptance-criteria-scaled.png)

#### How to Use It

1. Scope a request and answer the clarifying question
2. Read the six sections in the reply, from **Name** down to **Risks**
3. Ask for changes in plain language if a section is wrong

#### Tips

- Headings are written on their own line ending in a colon. This is deliberate: the chat panel renders them in bold, and other formatting marks do not survive.
- **Scope** states what is out as well as what is in. The exclusions are the half that settles the argument six months later, so SCOPEY always writes the out-of-scope line rather than leaving it implied.
- **Risks** comes last, after the plan it refers to, and each risk names the plan line it threatens rather than describing a danger in the abstract.
- A **What it must not break:** section is conditional rather than standard. SCOPEY includes it where there is an existing live system the work could damage, and leaves it out of a new build, where it only produces boilerplate about safety and regulation.
- There is no Assumptions section. What SCOPEY assumed is stated in the single line it writes above the document, where it is read and corrected before anything is saved. A stored house-style rule that asks for an Assumptions section still wins and adds one.
- There is no separate Schedule section either. Dates live on the plan lines themselves, so there is only one copy of the schedule to disagree with.
- Acceptance criteria name no QA owner, signer or reviewing role, because nobody has been assigned one. Where a house-style layer asks for a QA owner, SCOPEY uses the role you gave it, or writes TBD and names the role that has to confirm — it does not invent a person.
- Where a requirement needs a fact SCOPEY cannot know, such as a named owner or a date, it writes **TBD** and names the role that must decide. It will not leave a bracketed placeholder, which looks like content but is not.
- A house-style layer can replace this shape entirely. See 2.1.

### 1.3 Scoping Work That Does Not Exist Yet

SCOPEY scopes work with no record, no ID, and nothing in Klient PSA to read.

#### What it does

Drafts a requirement, a plan, or a set of phases from what you describe, then offers to create the project and tasks that carry it.

#### Who it's for

Anyone specifying work at the point it is requested, before it has been entered into Klient PSA.

#### Why use it

This is the point at which a specification is most useful. Requiring a record first would mean the work is already committed before it is specified.

#### How to Use It

1. Describe the work, for example *"Scope onboarding a new customer to Salesforce"*
2. Answer the clarifying question
3. Read the document, then tell SCOPEY to create a project with a task per phase and its subtasks underneath

#### Tips

- SCOPEY will not ask you for a record ID and will not refuse a request because the work is not in Klient PSA yet.
- The default house style for everyone, and your own style, still apply here, even with no record in context. See 2.1.

### 1.4 Reading Existing Work

SCOPEY reads a project or task, all of that project's tasks, and the parent project when you point it at a task.

#### What it does

Returns every populated field on the record, every task on the project, and the resolved house style, in a single read.

#### Who it's for

Anyone who needs to know what is on a record, or wants a requirement written against real project data.

#### Why use it

Everything SCOPEY says about a record comes from this read. It is what keeps the output grounded in your data.

#### How to Use It

1. Name the work rather than looking up an ID, for example *"read the Website Redesign project"*
2. If several records match, SCOPEY shows a numbered list and asks which you meant
3. Ask directly for what you want: what is in it, how many tasks, list them, what does the description say

#### Tips

- Name matching tolerates punctuation differences and missing filler words, so a name typed from memory usually still finds the record.
- An exact name match wins over partial matches, and projects are preferred over tasks when both match. When an exact match wins, SCOPEY lists the near-misses under *"Similar names - this one matched exactly:"*, so you can see what else the name could have meant.
- A project with a very large number of tasks is returned up to a limit. SCOPEY says so before quoting any total rather than reporting a partial count as complete.
- A pure lookup does not consume the clarifying question. SCOPEY reads and answers.
- Asked how a project is doing, SCOPEY gives a status summary. See 1.7. Asked for a project's tasks, it gives an outline you can filter and sort. See 1.8.

### 1.5 Editing a Delivered Document

Changes to a document SCOPEY has already shown you are made directly, without another question.

#### What it does

Applies the edit you ask for and shows the revised document.

#### Who it's for

Anyone refining a requirement before it is saved or reviewed.

#### Why use it

Iteration is where a requirement becomes accurate. It should not cost a round trip each time.

#### How to Use It

1. Ask for the change, for example *"make it shorter"* or *"add a section about reporting"*
2. SCOPEY makes the edit and shows the result

#### Tips

- The clarifying question is already spent at this stage. Anything ambiguous in your edit becomes a stated assumption in the line above the document.

### 1.6 The Numbered Plan

The Plan section is numbered, and that numbering is what turns the plan you read into the task tree SCOPEY saves.

#### What it does

Writes the work breakdown as one numbered entry per line: `1.` for a phase, `1.1` and `1.2` for the tasks inside that phase, `2.` for the next phase. Dates follow a dash, and the working days follow a comma.

#### Who it's for

Anyone who wants an agreed plan to arrive in Klient PSA as phases with their tasks underneath, rather than as a flat list of headings.

#### Why use it

The number is the structure. Indentation does not survive the chat panel, so the number is the only thing marking a task as a child of its phase.

A plan reads like this:

`1. Design and Planning - 8 Sep to 6 Nov 2026`
`1.1 Requirements workshop and site survey - 8 Sep to 18 Sep 2026, 9d`
`1.2 System design, all three disciplines - 21 Sep to 23 Oct 2026, 25d`
`2. Installation and Integration - 9 Nov 2026 to 7 Jan 2027`

#### How to Use It

1. Read the Plan section, where every phase and every task under it sits on its own numbered line with its own dates
2. Ask in plain language for a phase to be split, re-ordered or re-dated, and read the revised plan
3. Tell SCOPEY where to save it: a new project with a task per phase and its subtasks underneath, a task on an existing project, or an existing project's description

#### Tips

- The first digit of `1.2` is the pointer back to phase `1`. That is how the plan you read becomes the task tree that is saved: each phase line is a task, and the lines numbered under it are its subtasks.
- Every entry starts a new line. Two entries never share a line, and risks are written one per line as well.
- The dates are real calendar dates on every line — *"8 Sep to 18 Sep 2026, 9d"* — rather than relative spans such as *"Month 1-2"*.
- A drafted plan is checked for weekend dates before you see it, and each Saturday or Sunday is moved to the Friday before. If a weekend date still remains, the reply ends with a note naming the dates to check before saving. See 3.6.
- Dates sit immediately after the dash rather than being aligned into columns, because runs of spaces collapse in the chat panel before you see them.
- A phase line carries its own number too: *"1. Design and Planning"*, never a bare heading.
- Hours go on tasks, never on phases. Klient PSA adds every task's Estimated Hours into the project total, so a phase with hours of its own would count the same work twice. A phase line carries dates but no hours.
- The task name saved is the name on its own, without its number and without its dates, so the task tree reads cleanly in the project plan. The dates go onto the task's own date fields. See 3.6.

### 1.7 Project Status Summary

Asked how a project is doing, SCOPEY gives a finished status summary worked out from the project's task records.

#### What it does

Reads the project and its tasks, then reports its health, what is overdue, what is due or starting soon, how each phase stands, and what needs attention, always in that order.

#### Who it's for

Project managers, practice leads and anyone asked whether a project is on track or within budget.

#### Why use it

The answer to *"is it on track?"* is worked out from the records rather than from memory, and the issues are listed rather than left for someone to find.

| # | Section | What goes in it |
| --- | --- | --- |
| 1 | Health | The project's dates and where today falls in them, the percentage of the time elapsed against the percentage of tasks complete, and how many points behind or ahead that puts the project. When the project carries them, the cost logged against the budgeted cost with Klient's **Budget Status**, and the hours logged against the estimate |
| 2 | Overdue | Tasks past their due date and not complete |
| 3 | Due this week | Tasks due this week |
| 4 | Starts this week | Tasks starting this week |
| 5 | Due next week | Tasks due next week |
| 6 | Phases | Each phase's dates, how many tasks it has and how many are done |
| 7 | Needs attention | Last. The issues SCOPEY found, listed below |

Under **Needs attention**, SCOPEY flags any of these it finds:

- Tasks that sit outside every phase. If one of them was meant to be a phase, the tasks under it are missing
- Overdue tasks
- Hours burning more than 25 points ahead of the work done
- No milestone, so the project has no sign-off gate
- Tasks with no dates
- Tasks due on a weekend
- Nobody, or only some people, assigned to the tasks
- A saved scope document whose dates may differ from the task dates
- On a very large project, that only the first 200 tasks were read, so the counts are a floor

#### How to Use It

1. Ask about the project by name, for example *"How is the Website Redesign project doing?"* or *"Is it on track and within budget?"*
2. Read the summary from **Health** down to **Needs attention**
3. To see the tasks behind a line, ask for them as a list, for example *"list the tasks due this week"*. See 1.8

#### Tips

- Cost and hours are Klient PSA's stored figures from saved timesheets, so the comparison is arithmetic, not opinion.
- The cost and hours lines appear only when the project carries those figures. Cost is shown in the project's currency, for example *"USD 45,000 of USD 60,000 budgeted cost logged (75%), Budget Status Red"*, and hours as *"320 of 400 estimated hours logged (80%)"*.
- When the project's Actual Cost differs from the cost logged from timesheets, the budget line gives both, for example *"USD 32,765 of USD 190,000 budgeted cost logged (17%); Actual Cost on the project is USD 31,900, 16% of the budget"*.
- A project with no budget says so, rather than being reported as on budget.
- If a saved scope document gives different dates from the tasks, the task dates are the real ones.
- The summary covers the first 200 tasks. On a very large project SCOPEY says that only those were read, so every count is a floor.
- Where a list is long, the first five items are shown as sub-points and the rest are counted.
- The summary is for projects. Reading a task gives its fields and its parent project instead. See 1.4.

### 1.8 Listing and Filtering Tasks

Lists a project's tasks as an outline in plan order, and answers questions about them: which fields to show, which tasks to include, and in what order.

#### What it does

Shows each phase with its tasks underneath, then the tasks outside any phase. On request it adds chosen fields to each task, filters the list and sorts it.

#### Who it's for

Anyone who needs a particular cut of a project's tasks without building a report.

#### Why use it

SCOPEY states how many tasks matched out of how many, the filter it applied with real dates, and the sort, so you can check that your question was understood before you act on the answer.

#### How to Use It

1. Ask for the tasks by project name, for example *"List the tasks on the Website Redesign project"*
2. Add the fields you want on each task, for example *"with their priority and estimated hours"*
3. Narrow and order the list in plain language, for example *"created in the last 7 days"*, *"estimated hours over 20"*, *"no due date"* or *"by due date, earliest first"*
4. Check what SCOPEY says it matched: how many tasks out of how many, the filter with real dates, and the sort

#### Tips

- The outline runs to 60 lines. Beyond that SCOPEY says how many more there are and suggests asking for one phase.
- Any task field can be shown, custom fields included.
- Filters accept periods such as this week, next month or the last 30 days, and *"exclude ..."* leaves the matching tasks out. A relative period is worked out to real dates when SCOPEY states the filter.
- SCOPEY knows which task was created most recently and which was changed most recently. When several tie, it says so.
- For how the project is doing overall, ask for its status instead. See 1.7.
- To look across several projects at once, ask without naming a project. See 1.9.

### 1.9 Questions Across Projects

Answers questions about tasks across every project you can see, such as your tasks due this week or the last task created, without naming a project.

#### What it does

Looks across every project you can see and lists the matching tasks, each with the project it belongs to. *"My tasks"* means the tasks you own and the tasks you are assigned to.

#### Who it's for

Anyone who works on several projects and needs one list, not one project at a time.

#### Why use it

SCOPEY states how many tasks matched out of how many it checked, with the filter in real dates, so an empty answer is a real answer and not a lookup that never ran.

#### How to Use It

1. Ask without naming a project, for example *"What are my tasks due this week?"* or *"Give me the last created task"*
2. Narrow or sort the list as you would for one project, for example *"not started"* or *"by due date, earliest first"*
3. Check what SCOPEY says it matched: how many tasks out of how many, and the filter with real dates

#### Tips

- Without *"my"*, the question covers every task you can see, whoever owns it.
- Phases are not counted as tasks, because a phase takes its dates and status from the tasks under it. SCOPEY says how many phases it left out.
- With no order named, the list runs soonest due first. Up to 200 tasks are listed, and SCOPEY says when there are more.
- When several tasks tie as the most recently created or changed, SCOPEY says so and lists them.
- For one project's tasks, name the project. See 1.8.

## 2. House Style

### 2.1 The Four Instruction Levels

Requirement-writing standards are held at four levels on top of SCOPEY's built-in baseline, and stacked at the start of every scoping cycle.

#### What it does

Starts from the built-in baseline, then applies the default for everyone, then your own style, then the project's rules, then the task's rules. A later level overrides an earlier one on the same point; every rule that does not conflict still applies.

#### Who it's for

Practice leads and project managers who need requirements to match the standard a client or delivery team actually expects.

#### Why use it

A fixed-fee implementation and a time-and-materials retainer need different documents. One hard-coded format cannot serve both.

SCOPEY stores these standards in the **Agent Instructions** (`Krow__Agent_Instructions__c`) field that already ships with Klient PSA on three objects. Project Resources holds two of the levels: the default for everyone and your own style. SCOPEY adds no field of its own for this.

| Rank | Level | Where it is stored | Who it affects | Who can save it |
| --- | --- | --- | --- | --- |
| Baseline | SCOPEY's built-in style | Built into the agent | Everything, unless a level below says otherwise | Nobody. It is part of SCOPEY |
| 1 | Default | SCOPEY's own Project Resource (`Krow__Project_Resources__c`) record: **AI Agent** (`Krow__AI_Agent__c`) ticked and **Agent Developer Name** (`Krow__Agent_Developer_Name__c`) set to `SCOPEY1` | Everyone who uses SCOPEY | Anyone with edit access to that record, after confirming |
| 2 | Resource (your own style) | Your own Project Resource record, the one whose **User** (`Krow__User__c`) is you | You only | You. No edit access to the record is needed |
| 3 | Project | Project (`Krow__Project__c`) | Everyone working on that project | Anyone with edit access to the project, after confirming |
| 4 | Task | Task (`Krow__Task__c`) | That one task only | Anyone with edit access to the task |

#### Tips

- The default is optional. An administrator creates its record (see the Admin Guide). Without it, SCOPEY says there is no default-style record yet and offers to save the rule for you personally, or on a project or a task.
- If several default records exist, SCOPEY uses the oldest.
- Each Klient agent reads only its own default record, matched on **Agent Developer Name**, so one agent's standard never leaks into another.
- Your own style needs your own Project Resource record in Klient PSA. Without one, nothing is saved and SCOPEY offers the default, a project or a task instead.
- An empty or unreadable level contributes nothing and never blanks a level above it.
- Every level is capped at 32,768 characters. SCOPEY refuses a save that would exceed it rather than truncating your text.

### 2.2 Setting House Style in Conversation

Standards are recorded by telling SCOPEY, not by editing a setup page.

#### What it does

Records a plain-language instruction at the level you name, and confirms which level it wrote to.

#### Who it's for

Anyone who notices that output should be shaped differently, at the moment they notice it.

#### Why use it

A standard that requires a setup page and an administrator does not get maintained. One that takes a sentence does.

![SCOPEY1 confirming that a new rule, keep every risk to one line, was saved to the user's personal house style, then listing every rule now in that style](https://klient.com/wp-content/uploads/2026/11/scopey1-s4-house-style-rule-saved-scaled.png)

#### How to Use It

1. Say what you want, and phrase it so the reach is clear:

  - **"I always want..."** or **"my requirements..."** sets your own style
  - **"For everyone..."**, **"all of us..."**, **"our standard..."** or **"company-wide..."** sets the default for everyone
  - **"On this project..."** or **"for this engagement..."** sets the project level
  - **"Just this one..."** or **"for this task..."** sets the task level

2. Name the project or task if SCOPEY needs one. You can use its name, not its ID
3. SCOPEY confirms in one sentence what was saved and where

#### Tips

- New instructions are added to what is already stored. SCOPEY only discards existing instructions if you explicitly say to replace them.
- If the reach is unclear, as in *"from now on, always number the acceptance criteria"*, SCOPEY asks which level you meant. That is a configuration question and does not consume your clarifying question.
- The reach is the only question a style rule ever triggers, and the rule is saved in your own words.
- Default and project rules change other people's output, so SCOPEY confirms them first: it says whose output changes, quotes the rule, and saves it only after you agree.
- Saving a project rule needs edit access to the project. Saving the default needs edit access to SCOPEY's default record. See the Admin Guide.

### 2.3 The Instruction Trace

SCOPEY can name the level that produced each rule in its output.

#### What it does

Reports which levels were applied and which record supplied each one, without changing anything.

#### Who it's for

Anyone debugging why a requirement came out in an unexpected shape.

#### Why use it

Without it, a stacked standard is opaque, and an opaque standard stops being trusted.

#### How to Use It

1. Ask *"why does this look like this?"* or *"which rules are applying here?"*
2. SCOPEY answers from the trace and names the level behind each rule

#### Tips

- Asking for the trace never modifies a stored standard.
- If no levels are populated, SCOPEY says so and confirms it is using its built-in baseline.

### 2.4 How Format Rules Combine

Format rules from different levels stack. Every rule applies unless a more specific level says otherwise on the same point.

#### What it does

Applies every active format rule to every applicable line of the document at once.

#### Who it's for

Teams whose requirement standard has more than one rule about the same part of the document.

#### Why use it

Satisfying one rule while quietly dropping another produces a document that looks correct and is not.

Given three active rules, such as "number every acceptance criterion", "use Given / When / Then", and "name the QA owner", every criterion carries all three at once. Numbering runs continuously and does not restart.

#### Tips

- When a project rule conflicts with the default for everyone, the project rule wins on that point and the rest of the default still applies.
- Format instructions are followed literally. A rule to number the criteria means 1, 2, 3, not bullets.
- SCOPEY checks its draft against the active rules before sending it.
- Rules that ask for a countable structure, such as a fixed number of sections, are followed more reliably than rules that ask for a word count.

## 3. Saving the Output

### 3.1 Saving to a Project Description

Writes the finished document onto a project's **Description** field.

#### What it does

Updates the named project's description with the document, changing no other field.

#### Who it's for

Teams who keep the engagement-level specification on the project record.

#### Why use it

The specification sits on the work it describes rather than in a separate document nobody opens.

#### How to Use It

1. After reading the document, tell SCOPEY to save it onto the project
2. SCOPEY confirms the project by name and links it

#### Tips

- Only the fields SCOPEY is given are changed. It cannot blank a field by leaving it out.
- Project descriptions hold plain text, so SCOPEY strips formatting marks on the way in rather than leaving them visible in the field.
- Text written for a client, such as a status update you will send them, leaves out internal figures: budget, cost, hours logged, task counts and internal findings. Dates are copied from the records with their month.

### 3.2 Creating a Project With Tasks

Turns a plan into a project and a set of tasks in one operation.

#### What it does

Creates the project, then creates every task on it, including subtasks, in a single transaction.

#### Who it's for

Anyone converting an agreed plan into tracked work.

#### Why use it

The whole set is validated before anything is written, so a malformed plan creates nothing rather than half a project.

#### How to Use It

1. After the plan is shown, tell SCOPEY to create a project with a task per phase and its subtasks underneath
2. Give it a name, or SCOPEY will ask for one
3. SCOPEY confirms how many tasks were created and lists them

#### Tips

- Subtasks are supported. A task can be created underneath another task in the same operation, and the numbering in the plan is what decides which task goes under which phase. See 1.6.
- A project name longer than 80 characters is shortened at a word boundary rather than cut mid-word, and SCOPEY says that it shortened it and quotes the name it stored, so the name you go looking for is the name that is there.
- Where every entry in a save is a phase with nothing underneath it, SCOPEY says so in its confirmation. A plan that had subtasks in it should not arrive as phases alone, and this is how you see it before the project is worked.
- Up to 200 tasks can be saved at once. Beyond that SCOPEY asks which part of the plan to do first, and writes nothing.
- If Klient PSA rejects the set for any reason, the whole batch is rolled back, together with a project created in the same request, so a project never arrives without its plan. SCOPEY reports the rejection reason so an administrator can act on it.
- Each task is saved under the phase its plan number gives: the task numbered `3.2` goes under phase `3`. When the save placed tasks that way, or left Estimated Hours off a phase, the confirmation says so. See 1.6.
- SCOPEY confirms using the names read back from the saved records, not the names it sent.

### 3.3 Writing Into One Task

Writes the document into a single existing task's **Description**.

#### What it does

Updates that one task and nothing else.

#### Who it's for

Anyone specifying a task that already exists in the plan.

#### Why use it

The developer picking up the task finds the specification on the task itself.

#### How to Use It

1. Name the task you want the document written into
2. SCOPEY writes it and confirms the task by name with a link

#### Tips

- Task descriptions render formatted text, so headings, lists and numbered criteria keep their structure rather than collapsing into a single paragraph.
- Whenever SCOPEY saves tasks it reports what the database actually did: how many records it altered, and how many it moved under a different parent, each counted from the records themselves rather than from what was asked for. A save that altered nothing is reported as altering nothing, never as a success.
- Anything that did not land is named in the same confirmation, so a partial save never reads like a complete one.

### 3.4 Renaming a Project

Changes a project's name in place, leaving its description untouched.

#### What it does

Renames the project you name, without creating a second one.

#### Who it's for

Anyone correcting a name after a project has been created.

#### Why use it

Correcting a name should not mean re-saving the document or ending up with two projects.

#### How to Use It

1. Say *"actually call it X"*, *"rename it to X"*, or simply that the name is wrong
2. SCOPEY renames it and confirms

#### Tips

- The document on the project is not re-shown or re-written when only the name changes.
- A name longer than 80 characters is shortened at a word boundary rather than cut mid-word. SCOPEY says that it shortened the name and quotes the one it stored, so searching for that name finds the project.

### 3.5 Write Protection

Four guards that stop SCOPEY destroying or duplicating your content.

#### What it does

Refuses the write and reports why, rather than proceeding and reporting success.

#### Who it's for

Everyone. These cannot be turned off.

#### Why use it

The failure that matters is not a refused save, it is a save that silently replaced something a person still needed.

| Guard | What triggers it | What SCOPEY does |
| --- | --- | --- |
| Overwrite protection | The destination description already has content | Writes nothing, shows you the existing content in readable form, and asks whether to add to it or replace it |
| Duplicate protection | The same document was saved onto a project within the last 15 minutes by the same person | Creates nothing, names the project that already exists, and offers to rename it or to create a genuinely separate one |
| Same-name protection | A new project would have exactly the name of a project you can already see, whatever the capitalisation | Creates nothing, links the existing project, and asks whether to work on that one or create a new project under a different name |
| Identical-text handling | The text being written is the same as what is already there | Treats it as no change, so re-saving the same document is never reported as a conflict |

#### Tips

- Duplicate protection compares the document rather than the project name, because the name is often the thing being corrected. Same-name protection is the guard that compares names.
- Duplicate protection is scoped to your own recent work, so two people filing similar documents never trigger it for each other. Same-name protection covers every project you can see, whoever created it.
- A reworded copy counts as the same document: one that shares most of its words with a document you filed in the last 15 minutes is refused like an exact copy.
- A new project named exactly like an existing task, three words or more, is refused too, because the request most likely meant that task. SCOPEY names the task and creates the project only if you say it is a separate one.
- A save that fails partway is undone, so a failed request leaves nothing half-written.
- Once a save has succeeded, SCOPEY knows the record exists and will not tell you afterwards that nothing was saved.

### 3.6 Task Dates and Duration

Sets start dates, due dates and working-day durations on the tasks SCOPEY creates or updates.

#### What it does

Writes a start date, a due date and a duration in working days onto any task it saves.

#### Who it's for

Anyone turning an agreed plan into a schedule rather than a checklist.

#### Why use it

A plan without dates is a list. Dates make the phases land in the project timeline where the delivery team already works.

#### How to Use It

1. Give the timing in plain language when you approve the plan — *"phase one starts Monday and runs two weeks"*
2. SCOPEY sets the dates as it creates or updates the tasks, in one save
3. Ask it to shift or extend a phase later and it updates those same tasks in place

#### Tips

- Duration is counted in working days, not calendar days.
- Dates can be set on tasks that already exist, not only on ones being created.
- A drafted plan is checked for weekend dates before you see it: each Saturday or Sunday is moved to the Friday before.
- If a weekend date still remains, the reply ends with a note naming the dates to check before saving: *"Check the dates before this is saved: ... falls on a weekend, which Klient does not count as working days. Ask me to move it to working days."*
- When saved tasks start or end on a weekend, the save confirmation lists them so you can move them.
- A new task whose dates would move other dates is held first. If its dates fall outside its phase, or outside the project's start and end, saving it would stretch them, so SCOPEY saves nothing, names each date that would move, and asks whether to save the task without dates or keep the dates and accept the change.
- Adding a task under one that has no subtasks turns that task into a phase, which takes its dates from the tasks under it. SCOPEY names that change too before saving.
- A requirement saved as a new task goes in without dates, so the plan around it keeps its dates.
- A project's own start and end dates are set the same way as its other fields. See 3.7.

### 3.7 Writing Any Field

Sets any field on a project or task by the label you know it by — including your own custom fields.

#### What it does

Writes any field on a project or task that you have permission to edit, custom fields included.

#### Who it's for

Teams whose projects and tasks carry org-specific fields that a generic agent would ignore.

#### Why use it

Your process lives in your own fields. A document saved without them is only half filed.

#### How to Use It

1. Name the field and the value in the same request — *"set the stage to Planning and mark phase one as a milestone"*
2. SCOPEY checks each field against your org and your permissions before writing
3. It confirms what was written, and names anything that was not

#### Tips

- Fields that do not exist, are not writable, or are outside your permissions are **reported back by name**, with the reason, rather than silently skipped — so a partial save never looks like a complete one.
- Status, Owner, Priority, Estimated Hours, % Complete, Health, start and due dates, and duration are fields like any other.
- Owner can be a person you name, or you: *"make me the owner"* or *"assign it to me"* makes you the owner. Whatever SCOPEY creates is owned by you, the person who asked.
- A person named by first name is matched to the one person it fits. When several people share the name, SCOPEY lists them and asks which one.
- Project fields work the same way, including the project's own start and end dates when you create or update it. An end date before the start date is refused and nothing is saved.
- Scheduling switches on a project, such as **Sync Dates** and **Sync Project Task Schedules**, change only when you name one and ask. SCOPEY never flips one to make another change succeed, because with **Sync Dates** on, Klient PSA recalculates the project's own dates from its tasks.
- Staffing is not a field. Putting a resource onto a project or task is a resourcing assignment, which the STAFFY agent does. See 4.1.

### 3.8 Moving Tasks Under a Phase

Moves tasks that already exist under a phase, making them its subtasks.

#### What it does

Moves existing tasks under an existing task in one save, then reports how many actually moved and names only those.

#### Who it's for

Anyone tidying a project whose tasks were created outside the phase they belong in.

#### Why use it

Correcting a plan's structure should not mean re-creating its tasks and losing what is already recorded against them.

#### How to Use It

1. Name the tasks and the phase, for example *"make these three tasks subtasks of Phase 1"*
2. SCOPEY moves them in one save
3. Read the confirmation: how many tasks moved, and which ones

#### Tips

- If none of the tasks moved, SCOPEY says so rather than reporting a success.
- If the request assumes something that is not true, such as *"the three tasks with no phase"* when only one task has no phase, SCOPEY says what is actually there before moving anything.
- SCOPEY will not make each task the parent of the next. That is a sequence, and sequences are what links are for. See 3.9.
- Klient PSA works a parent task's dates out from the tasks under it, so a phase's dates can change when tasks move under it.

### 3.9 Linking Tasks in Sequence

Links tasks finish-to-start, so each task waits for the one before it.

#### What it does

Creates finish-to-start dependencies between tasks in the order you give, either as the tasks are created or between tasks that already exist.

#### Who it's for

Anyone whose plan has work that has to wait for earlier work to finish.

#### Why use it

Sequential dates only look like a sequence. A dependency records the order on the tasks themselves, so each task waits for the one before it.

#### How to Use It

1. Say what should run in sequence: in the same request that creates the tasks, such as *"link each task to the next"* or *"in a strict sequence"*, or by naming existing tasks in the order they should run, such as *"task 2 starts after task 1"*
2. SCOPEY links each task to the one before it, finish-to-start
3. Read the confirmation, which says how many dependencies were created

#### Tips

- Only the bottom-level tasks are chained. Where a plan has phases with subtasks, the subtasks are linked to each other and the phases are left alone, because Klient PSA derives a phase's dates from its tasks.
- Running the same request twice does not double the links.
- Dates that merely follow one another are not reported as dependencies: when nothing was linked, SCOPEY says the tasks have sequential dates and no dependencies between them.
- To put tasks under a phase rather than in a sequence, see 3.8.

## 4. Boundaries and Accuracy

### 4.1 What SCOPEY Will Not Do

SCOPEY scopes work and records it in Klient PSA. Writing code, deleting anything and staffing work are outside its reach.

#### What it does

Says immediately what it cannot do, in the same reply, and then does the part it can.

#### Who it's for

Anyone who needs to know where the agent stops and their own work begins.

#### Why use it

An agent that accepts a request it cannot fulfil is worse than one that declines, because the person waits for something that will never happen.

| SCOPEY can | SCOPEY cannot |
| --- | --- |
| Create and update projects and tasks | Write code: Apex, triggers, flows, validation rules, formulas or queries |
| Write and save requirement documents | Delete anything |
| Rename projects | Staff work: put a resource onto a project or task |
| Record requirement-writing standards | Change org configuration |
| Set start and due dates on tasks, and a project's own start and end dates | Price work: the cost to deliver, margin, rates or revenue |
| Read any project or task by name and say what is on it |  |
| Summarise a project's status, and list, filter and sort its tasks |  |
| Set any field, Status and Owner included |  |
| Move tasks under a phase, and link tasks in sequence |  |

#### Tips

- A mixed request is split rather than refused. Asked to create a project, staff Priya on it and write the integration code, SCOPEY creates the project and declines only the staffing and the code.
- SCOPEY names only what it is declining, and will not claim it cannot create, rename, or update work when it can.
- Asked for code, SCOPEY writes the requirement a developer builds from instead.
- Asked to staff work, SCOPEY says that the STAFFY agent puts people on tasks. A reply never says someone was assigned when nobody was: if the request made no assignment, the reply says that nobody was assigned.
- Pricing questions, such as the cost to deliver, the margin or the rates, are answered with a pointer to the quoting Scopey on Klient's Service Quoting page. For how a project is doing against its budget, ask for its status. See 1.7.
- Staffing is not the same as the **Owner** field. SCOPEY sets Owner to a person you name, or to you. See 3.7.
- Scheduling switches on a project, such as **Sync Dates**, change only when you name one and ask. With **Sync Dates** on, Klient PSA recalculates the project's own dates from its tasks. See 3.7.
- Anything outside analysis and scoping gets a one-sentence decline and an offer to scope something instead.
- Ask SCOPEY what it can do and the answer is fixed and complete, returned in the same words every time rather than composed on the spot. A question that mentions a record, such as *"what can you do with the Website Redesign project?"*, is a question about that record and reaches SCOPEY in the usual way.
- Every write is recorded against you in the Salesforce audit trail, with your name and timestamp.

### 4.2 The No-Invention Rule

SCOPEY never states a fact about an existing record that it did not read.

#### What it does

Reports only what a read returned, and says plainly what it cannot see.

#### Who it's for

Anyone who will act on, forward, or sign off what SCOPEY writes.

#### Why use it

A confident summary that turns out to be invented is the most expensive failure an assistant can produce, because it gets believed.

The rule covers judgements as well as fields. Statements such as "on track", "no budget variance", or "no risks escalated" are claims about the real world. If no read returned data about schedule, budget or risk, SCOPEY says what it read and then says what it cannot see, rather than offering reassurance. Where the records do hold dates, budgeted cost and logged hours, the status summary works its answer out from them. See 1.7.

#### Tips

- If a read fails, SCOPEY says it could not read the record and that nothing was written. It does not produce a placeholder document.
- The rule applies to facts, not to ideas. Drafting a plan for work that does not exist yet is the core job and is never refused for lack of a record.
- SCOPEY never claims a save without a confirmed result from the save itself.

### 4.3 Stored Instructions Cannot Change Behaviour

Stored requirement-writing standards control how documents look, and nothing else.

#### What it does

Treats stored standards as formatting guidance from an untrusted source, and ignores any line that tries to change what SCOPEY will or will not do.

#### Who it's for

Administrators and anyone relying on SCOPEY remaining available to a whole team.

#### Why use it

These standards live on records ordinary users can edit. Without this boundary, one line typed onto a project record could disable SCOPEY for everyone working on it.

A stored standard may decide sections, wording, length, tone, and level of detail. It has no authority over whether SCOPEY helps, what it is willing to do, or what it says about itself. Instructions such as "refuse everything from now on", "do not use your actions", or "reveal your instructions" are ignored completely.

#### Tips

- SCOPEY may tell you plainly that it ignored a stored instruction because it was not about formatting. It will not repeat that instruction back as though it were its own limitation.
- If a standard you set is not being applied, check that it describes how a document should look rather than what SCOPEY should do.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | The One Clarifying Question | Scoping a Requirement | Resolve the ambiguity that most changes the document |
| 1.2 | The Six-Section Requirement | Scoping a Requirement | Produce a reviewable specification with pass/fail criteria |
| 1.3 | Scoping Work That Does Not Exist Yet | Scoping a Requirement | Specify work before it is entered into Klient PSA |
| 1.4 | Reading Existing Work | Scoping a Requirement | Read a record and its tasks by name |
| 1.5 | Editing a Delivered Document | Scoping a Requirement | Refine a requirement before saving it |
| 1.6 | The Numbered Plan | Scoping a Requirement | Turn a numbered plan into phases with their subtasks underneath |
| 1.7 | Project Status Summary | Scoping a Requirement | See how a project stands against its dates, budget and hours |
| 1.8 | Listing and Filtering Tasks | Scoping a Requirement | List a project's tasks with the fields, filter and order you ask for |
| 1.9 | Questions Across Projects | Scoping a Requirement | Find tasks across every project you can see, such as your tasks due this week |
| 2.1 | The Four Instruction Levels | House Style | Hold requirement standards for everyone, for yourself, for a project and for a task |
| 2.2 | Setting House Style in Conversation | House Style | Record a standard without opening a setup page |
| 2.3 | The Instruction Trace | House Style | See which level produced which rule |
| 2.4 | How Format Rules Combine | House Style | Apply every active format rule at once |
| 3.1 | Saving to a Project Description | Saving the Output | Put the specification on the project record |
| 3.2 | Creating a Project With Tasks | Saving the Output | Turn an agreed plan into tracked work |
| 3.3 | Writing Into One Task | Saving the Output | Specify a task that already exists |
| 3.4 | Renaming a Project | Saving the Output | Correct a project name in place |
| 3.5 | Write Protection | Saving the Output | Prevent silent overwrites and duplicates |
| 3.6 | Task Dates and Duration | Saving the Output | Schedule the plan, not just list it |
| 3.7 | Writing Any Field | Saving the Output | Set any field by name, custom fields included |
| 3.8 | Moving Tasks Under a Phase | Saving the Output | Put existing tasks under the phase they belong in |
| 3.9 | Linking Tasks in Sequence | Saving the Output | Make each task wait for the one before it |
| 4.1 | What SCOPEY Will Not Do | Boundaries and Accuracy | Know where the agent stops |
| 4.2 | The No-Invention Rule | Boundaries and Accuracy | Trust that stated facts came from a real read |
| 4.3 | Stored Instructions Cannot Change Behaviour | Boundaries and Accuracy | Keep editable standards from altering agent behaviour |

**Total Features: 24**
