---
title: "SCOPEY1 - eLearning"
type: "eLearning"
feature: "SCOPEY1"
category: "AI Agents"
published: "2026-11-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Az0bKAC"
keywords: "SCOPEY1 training, eLearning, scope a request, one clarifying question, six sections, house style, no-invention rule, Klient PSA, Agentforce"
---

# SCOPEY1 - eLearning

> Interactive course on SCOPEY1: the one clarifying question and the six-section requirement, the four stacking house-style levels and the instruction trace, saving to projects and tasks, the three write guards that cannot

*eLearning · [SCOPEY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Az0bKAC)*

---

SCOPEY1 writes requirements. You describe what you want built — or point it at a project that already exists — and it produces a structured requirement document, then saves it where the work lives.

It is deliberately narrow: it does analysis and scoping, nothing else, and refuses to pretend otherwise. That narrowness, plus a hard no-invention rule, is what makes its output safe to forward to someone who will build from it.

## In this course you'll learn

- The six sections every document has, and how its plan is numbered
- Which single question it asks before writing, and why that one
- How house style is layered, and how to set it by talking
- Where a finished document can be saved
- The three write guards that cannot be switched off
- The accuracy rules, what it refuses, and what it cannot do at all

## How It Scopes

### Exactly one question

Before writing anything, SCOPEY asks **one** question. Not a questionnaire — requirements gathering that opens with fifteen questions gets abandoned, and one well-chosen question gets answered.

Which question qualifies is the part worth understanding. A **fork** earns the turn: it changes how the same work is *divided*, so the answer moves which task sits under which parent, or the order the dates run in. A **coverage** question does not earn it: it only changes how *much* goes in, and breadth is SCOPEY's to propose rather than yours to specify.

The test that separates the two: **is "both" an answerable answer?**

- **"Setup, training, or both?"** — "both" works fine, so this is coverage and it is never asked. The answer is always "both", and the document comes back longer and blander for it.
- **"Phases by delivery lifecycle, or one phase per system?"** — "both" is incoherent, because a task has one parent. That is a fork, and it is worth the turn.

A fork only earns the turn if it is load-bearing. If the answer would merely move headings about, SCOPEY decides it itself and tells you in one line what it decided. The other two questions that earn their place are the finish line — what has to be true for this to be done — and the problem: what is going wrong today that this fixes.

There is no clarifying question on a read. If nothing is being written, there is no fork to ask about. If several records match the name you gave, it may ask which one you meant, but that is a lookup, not a scoping question. And the question is never about which sections to include, nor about where to save the output — that comes after you have seen the document.

### The six-section document

The default shape of every document it writes has **six sections**, in this order:

- **Name** — the project name it proposes, 80 characters at most.
- **Why** — one or two sentences on the business outcome, not on the structure.
- **Scope** — what is in, then one line of what is explicitly out. The exclusions are the half that settles the argument six months later.
- **Plan** — the work breakdown, numbered, every line carrying its own real dates.
- **Acceptance criteria** — numbered, Given / When / Then, each one independently pass or fail.
- **Risks** — last, and each risk names the plan line it threatens.

Risks come last on purpose. A risk written before the plan exists is a worry; a risk written after it can point at the line it endangers, which is what makes it actionable. Acceptance criteria carry no QA owner, signer or reviewing role unless a house-style rule asks for one — and then it is a role you actually supplied, or a plain *TBD*. Nobody is invented into the document.

### What is in the shape, and what is not

- **What it must not break** is conditional rather than standard. It appears when there is an existing live system the work could damage, and stays out of a new build, where a section about protecting something that does not exist is pure boilerplate.
- There is **no Assumptions section**. What SCOPEY assumed goes in the one line it writes above the document, where you read it and correct it before anything is saved. A stored house-style rule asking for an Assumptions section still wins, and one appears — that is what the rule levels are for.
- There is **no separate Schedule section**. Dates live on the plan lines themselves, because a second copy of the schedule is a second thing to disagree with.

### The numbering is the structure

Indentation does not survive the journey onto the page, so the number is the only thing marking a task as a child of its phase. A whole number is a phase; a decimal is a task inside it.

- 1. Design and Planning - 8 Sep to 6 Nov 2026
- 1.1 Requirements workshop and site survey - 8 Sep to 18 Sep 2026, 9d
- 1.2 System design, all three disciplines - 21 Sep to 23 Oct 2026, 25d
- 2. Installation and Integration - 9 Nov 2026 to 7 Jan 2027

Every entry starts its own line, dates follow a dash and working days follow a comma, and the dates are real dates rather than "month 1-2". Risks are written one per line for the same reason.

That first digit is doing real work: in **1.2**, the **1** is the pointer to phase 1. It is how the plan you read on screen becomes the task tree that gets saved. When the tasks are created, the name stored is the name alone — without its number and without its dates, which belong in the date fields.

### It works with or without existing records

- **Nothing exists yet** — describe the work and it drafts a requirement, a plan or a set of phases, then offers to create the project.
- **Something exists** — point it at a project and it reads every populated field and every task; point it at a task and it also reads the parent project, so it has the context around the thing you asked about.

### Revisions do not restart the interview

Once it has shown you a document, asking for a change is applied **directly** — no second clarifying question. Iterating is cheap, which is the point.

## House Style — Four Levels That Stack

Requirement-writing standards are held at **four levels**, resolved and stacked at the start of every scoping cycle, least specific first: SCOPEY's default for everyone, then your own style, then the project, then the task. Beneath all four sits SCOPEY's built-in style, which applies wherever no level says otherwise.

#### You set standards by talking, not by configuring

Tell SCOPEY the rule in plain language. It records it in your own words and **confirms which level it wrote to** — so there is no ambiguity about whether you just changed one project or everyone's output. How you phrase the rule decides the level:

- **The default for everyone** — "for everyone", "all of us", "our standard", "company-wide".
- **Your own style** — "I always want…", "my requirements", or any rule about yourself. It changes only your output.
- **The project** — "on this project…", "for this engagement…".
- **The task** — "just this one…", "for this task…".

If the reach is unclear — "always number the acceptance criteria", with nothing about who it is for — SCOPEY asks which level you mean, and that question does not use up its one clarifying question. A rule for the default or for a project changes other people's output, so SCOPEY **confirms it first**: it says whose output will change, quotes the rule back, and saves it only once you agree.

There is no setup page to maintain, which means standards actually get recorded at the moment someone notices they are needed.

#### Format rules stack — the more specific level wins a conflict

This is the behaviour to internalise. A rule at one level does not cancel the less specific levels: **every rule that does not conflict still applies**. Only when two levels disagree on the same point does the **more specific level win**, and only on that point. A project rule that contradicts the default replaces it there, and the rest of the default still applies.

So a rule that conflicts with nothing adds a constraint rather than replacing one. If output looks over-constrained, the cause is usually accumulated rules from several levels, not one bad rule.

#### Ask it to show its working

Ask "Why does this look like this?" and the **instruction trace** names the level behind each active rule, changing nothing. With no level set, it says its built-in style applies.

That is your debugging tool. When a document comes out in an unexpected shape, the trace tells you exactly where the rule came from instead of leaving you guessing.

## Saving the Output

A document is only useful where the work is, and nothing is saved until you say where it goes. Once the document is on screen, SCOPEY offers three destinations:

- **A new project, with a task per phase and its subtasks underneath** — the numbered plan becomes the task tree, in a **single transaction**. Each 1.1 and 1.2 lands as a child of its phase.
- **A task on an existing project** — the document is written into that task's Description, and nothing else on the task is touched.
- **An existing project's Description** — writes the document onto the project, changing no other field.

It will also rename a project in place, leaving the description untouched and without creating a second project.

The single-transaction creation matters: you get the whole plan or you get none of it, rather than a half-built project to clean up. And what SCOPEY reports back is what the save actually changed — it names anything that did not land instead of describing a write that did not happen. If a save would create phases with nothing underneath them, it says so in the reply, so a missing level of the plan is loud rather than silent.

## Three Write Guards You Cannot Turn Off

SCOPEY has three protections against destroying or duplicating your content:

- **Populated content is never overwritten without your explicit confirmation.**
- **Existing content is shown to you first**, so you are confirming against what is really there rather than against a description of it.
- **A duplicate project is blocked** — saving the same document again within fifteen minutes does not create a second one, and neither does asking for a project with exactly the name of one you can already see, however it is capitalised. Either way, SCOPEY points you to the project that already exists and asks how you want to go on.

When one triggers, SCOPEY **refuses the write and reports why** — rather than proceeding and reporting success. That behaviour is the important part. A tool that silently half-succeeds is far more dangerous than one that stops and explains, because you only discover the damage later.

**These cannot be switched off.** They are not preferences or an "are you sure?" you can suppress — they are properties of the product. If a write is refused, the answer is to address the reason, not to look for an override.

## Accuracy, and What It Refuses

#### It tells you immediately what it cannot do

SCOPEY does analysis and scoping: it reads records, writes documents, and creates and updates projects and tasks. Ask for something outside that and it says so **in the same reply**, then does the part it can — rather than attempting the rest badly. Ask it outright what it can do and the same straight list comes back every time.

It cannot write code, delete anything, or staff people onto work. For code, it writes the requirement a developer builds from instead; staffing — putting a resource onto a project or task — is a resourcing assignment it has no action for. A mixed request is split, not refused: ask it to create a project, staff Priya on it and write the integration code, and it creates the project and declines only the staffing and the code. Three things you might expect it to refuse are well within its reach:

- **Any field on a project or task** — Status, Owner, Priority, % Complete, start and due dates, and custom fields, by the label you know them by. The owner can be someone you name, or "me" for yourself. It changes only what you could change by hand.
- **Task dependencies** — it links tasks finish-to-start, so each one waits for the one before it. Ask in the request that creates the tasks, or name existing tasks in the order they should run.
- **Project-level dates** — it sets a project's own start and end dates. A scheduling switch such as Sync Dates changes only when you name it and ask, because with Sync Dates on, Klient PSA recalculates the project's dates from its tasks.

#### The no-invention rule

It **never states a fact about an existing record that it did not read**. It reports what a read returned and says plainly what it cannot see.

This is what makes its output safe to forward. A requirement is a document other people act on, and a confidently-worded invented detail is worse than an acknowledged gap.

#### Stored instructions cannot change its behaviour

Stored requirement-writing standards control **how documents look, and nothing else**. They are treated as formatting guidance from an untrusted source, and any instruction embedded in them that tries to change what SCOPEY *does* is ignored.

That is a real security property. Standards live in records that many people can edit — without this rule, anyone able to write to one could redirect the agent's behaviour for everybody.

SCOPEY asks exactly one question before it writes. Which of these earns that turn?

- "Should this cover setup, training, or both?"
- "Phases by delivery lifecycle, or one phase per system?"
- "Which sections would you like the document to have?"
- "Where should I save this when it is finished?"

Apply the test: is "both" an answerable answer? For setup-or-training it is, which makes that a coverage question — it changes only how much goes in, and it is never asked. A task has one parent, so "both" is incoherent for the phasing question: that is a fork, it changes how the same work is divided, and it is worth the turn. Which sections to include is never up for discussion, and where to save is asked after you have seen the document.

You add a format rule on a project that conflicts with the default for everyone. What happens?

- The project rule overrides the default on that point
- Both apply — format rules stack rather than replacing one another
- The conflict is reported and neither is applied
- The default always wins

Rules from every level stack, but when two levels disagree on the same point, the more specific level wins — so the project rule replaces the default on that point, and every other rule in the default still applies. When a document comes out in a shape you did not expect, the instruction trace shows which level supplied each rule.

An administrator can disable SCOPEY's write guards for a bulk operation.

- True
- False

False. The three write protections — no overwrite of populated content without confirmation, existing content shown first, and a duplicate project blocked, whether it is the same document saved again within fifteen minutes or a project with exactly the name of one you can already see — cannot be turned off. They are properties of the product, not preferences. When a write is refused, SCOPEY reports why, and the answer is to address the reason rather than look for an override.

Which of these is a standard section of the document SCOPEY writes?

- Assumptions
- Schedule
- Risks
- What it must not break

The six standard sections, in order, are Name, Why, Scope, Plan, Acceptance criteria and Risks — with Risks last so that each one can name the plan line it threatens. What it must not break is conditional: it appears when there is an existing live system the work could damage. Assumptions go in the single line above the document, where you can correct them before anything is saved, and the schedule is not repeated as a section because the dates already sit on the plan lines.

Where can SCOPEY save a finished document? Select all that apply.

- As a new project with a task per phase and its subtasks underneath, in one transaction
- Into a task on an existing project, in its Description
- Onto an existing project's Description field
- As an attached PDF on the project record
- Directly into a Jira issue

Those are the three destinations it offers once the document is on screen, and nothing is saved until you pick one. Creating the project builds the whole task tree — phases and the subtasks under them — in a single transaction, so you get the entire plan or none of it. It can also rename a project in place without disturbing its description.
