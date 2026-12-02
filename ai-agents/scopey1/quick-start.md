---
title: "SCOPEY1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "SCOPEY1"
category: "AI Agents"
published: "2026-11-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AyvlKAC"
keywords: "SCOPEY1 quick start, scope a request, clarifying question, save requirement, house style, requirement standards, project status, task list, set status, set owner, link tasks, task dependencies, Klient PSA, Agentforce"
---

# SCOPEY1 - Quick Start Guide

> SCOPEY1 is your AI-powered business analyst built on Salesforce Agentforce. Scope a request, save the document onto your work, and set your team's requirement style — directly inside Klient PSA.

*Quick Start Guide · [SCOPEY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AyvlKAC)*

---

Quick Start Guide

# SCOPEY1

SCOPEY1 is your AI-powered business analyst built on Salesforce Agentforce. It turns a plain-language request into a structured scope with pass/fail acceptance criteria, written in your team's own format and saved onto your work, directly inside Klient PSA.

### In This Guide

- [1. Access SCOPEY1](#access)
- [2. Scope Your First Request](#scope)
- [3. Save the Scope onto Your Work](#save)
- [4. Set Your Team's Requirement Style](#style)
- [5. Read What's Already on a Record](#read)
- [6. Quick Reference](#quick-reference)
- [7. Troubleshooting](#troubleshooting)

---

## 1. Access SCOPEY1

### Open the SCOPEY1 Chat Interface

1. Open the App page, Home page, or record page (a project or task, for example) where your admin has placed the **SCOPEY 1 — Business Analyst** component.
2. The welcome message invites you to point SCOPEY1 at a project or task, or simply describe what you need scoped.
3. Type your request in the message box to begin your first conversation.

![The SCOPEY1 chat panel on the Klient PSA home page, showing its welcome message, the one-clarifying-question rule, three starter prompts and the box for describing a request](https://klient.com/wp-content/uploads/2026/11/scopey1-s1-chat-panel-welcome-scaled.png)

## 2. Scope Your First Request

### Turn a Plain-Language Request into a Structured Scope

1. Describe what you need in your own words, for example: **Scope adding a Practice filter to the invoice screen**
2. SCOPEY1 asks **exactly one** clarifying question, states in a line why it is asking, and offers likely answers. Pick one or type your own. Expect a question about the **problem**, about what **"done"** looks like, or about **which way the work should be divided** — never about which sections to include, because that is SCOPEY1's job to decide.
3. SCOPEY1 writes the full scope and shows it in the conversation in six parts: the **Name** it proposes for the work, **Why** the work matters, the **Scope** — what is in, plus a line saying what is explicitly out — the **Plan**, numbered **acceptance criteria**, and the **Risks** last.
4. Read the plan by its numbers: **1.** is a phase and **1.1**, **1.2** are the pieces of work inside that phase. Every line carries its own start and finish dates, so the schedule sits on the plan itself.
5. Ask for changes in plain language if anything is wrong, such as **make it shorter** or **add a section about reporting**. SCOPEY1 edits and shows the result without asking another question.

You do not need a record ID, and the work does not need to exist in Klient PSA yet. Nothing is saved at this stage.

![SCOPEY1 asking one clarifying question about a Service Cloud rollout request: whether to divide the phases by delivery lifecycle or by system area, and why the answer changes the plan](https://klient.com/wp-content/uploads/2026/11/scopey1-s2-one-clarifying-question-scaled.png)

## 3. Save the Scope onto Your Work

### Put the Document Where the Work Lives

1. Once you have read the scope, SCOPEY1 asks where it should go. Reply with the destination:

  - **A new project** — SCOPEY1 creates the project with a task for each phase of the plan and that phase's subtasks underneath it
  - **An existing task** — the document is written into that task's **Description**
  - **A project description** — the document is written onto the project itself

2. SCOPEY1 saves it and confirms what was written, naming each record it created or updated and anything that did not land.
3. If the destination already has content, SCOPEY1 writes nothing, shows you what is there, and asks whether to **append** or **replace**.

When you save, you can also ask SCOPEY1 to set any field you can edit, such as **Status**, **Owner** (including **make me the owner**), **Priority** or the dates, and to link the tasks in sequence so each one waits for the one before it. SCOPEY1 cannot staff people onto the work, so do that in Klient PSA yourself.

## 4. Set Your Team's Requirement Style

### Tell SCOPEY1 How Your Team Writes Requirements

1. Say it in the conversation, for example: **From now on, always number the acceptance criteria**
2. Phrase it so the reach is clear (if it is not, SCOPEY1 asks which level you mean), and SCOPEY1 confirms which level it recorded:

  - **"For everyone..."** — becomes SCOPEY1's default for everyone who uses it (SCOPEY1 confirms with you first, and only people your admin lets edit the default can change it)
  - **"I always want..."** — applies to your own documents only
  - **"On this project..."** — applies to everyone working on that project (SCOPEY1 confirms with you first)
  - **"Just this one..."** — applies to that task only

3. Ask **Why does this look like this?** at any time and SCOPEY1 names the level that set each rule.

Rules stack, and each level in the list is more specific than the one above it. When two levels disagree on the same point, the more specific one wins, and every other rule still applies. Default and project styles change output for other people, so SCOPEY1 first says whose output changes, quotes the rule, and saves it only after you agree.

## 5. Read What's Already on a Record

### Ask What's on a Project or Task

1. Name the work rather than looking up an ID, for example: **Read the Website Redesign project**
2. Ask directly for what you want: what is in it, how many tasks, what does the description say.
3. Ask how a project is doing, for example: **How is the Website Redesign project doing?** SCOPEY1 answers with a status summary: its health, cost against budget and hours against the estimate when the project has them, what is overdue or due this week or next, and what needs attention.
4. Ask for the tasks, for example: **List the tasks on the Website Redesign project**. SCOPEY1 lists them in plan order, each phase with its tasks underneath. Add the fields you want to see, a filter or a sort, such as **with their priority and estimated hours**, **created in the last 7 days** or **by due date, earliest first**.
5. Ask across all your projects without naming one, for example: **What are my tasks due this week?** SCOPEY1 lists the matching tasks from every project you can see, each with the project it belongs to. **My tasks** means the tasks you own and the tasks you are assigned to.
6. If several records match the name, SCOPEY1 shows a numbered list and asks which one you meant.

A straight lookup does not use up your clarifying question. SCOPEY1 reads the record and answers.

## 6. Quick Reference

#### One Question Only

SCOPEY1 asks the single question whose answer most changes the scope, then writes. Never a list of questions.

#### Context-Aware

Open SCOPEY1 on a Project or Task record page and it reads that record before saying anything about it.

#### Layered Requirement Style

Keep your own style, set a default for everyone, or set a style per project or task, and ask which level produced which rule.

#### Nothing Saved Without You

The scope is shown first, the destination is asked second, and existing content is never replaced without your say-so.

| Action | How |
| --- | --- |
| Scope something new | Describe it in plain language — no record needed |
| Scope existing work | Type **Scope the [project or task name]** |
| Read a record | Type **What is in this task?** |
| Check how a project is doing | Type **How is the [project name] project doing?** |
| List a project's tasks | Type **List the tasks on the [project name] project**, adding any fields, filter or sort you want |
| Check what SCOPEY1 can and cannot do | Type **What can you do?** |
| Change the requirement format | Type **From now on, always [rule]** |
| See which rules applied | Type **Why does this look like this?** |
| Rename a project SCOPEY1 created | Type **Actually call it [new name]** |
| Set a field on a project or task | Type **Set the status to In Progress** or **Make me the owner** |
| Link tasks in sequence | Type **Link each task to the next** |
| Edit a scope already shown | Type **Make it shorter** or **Add a section on [topic]** |

## 7. Troubleshooting

### Common Issues

#### Issue: SCOPEY1 says you do not have access to SCOPEY yet

**Cause:** You do not have the Klient SCOPEY 1 permission set, which everyone who uses SCOPEY1 needs.

**Solution:**

1. Ask your Salesforce admin to assign you the **Klient SCOPEY 1** permission set.
2. If the message names **Access Agentforce Default Agent**, ask your admin to assign you that permission set as well.

#### Issue: SCOPEY1 says it could not read the record

**Cause:** The record does not exist, or you do not have access to it. SCOPEY1 reads with your own permissions, so it sees only what you can see.

**Solution:**

1. Check the name you used and try again.
2. Open the record yourself to confirm you have access, and contact your admin if you cannot.

#### Issue: Several records matched the name I gave

**Cause:** More than one project or task has a similar name.

**Solution:**

1. Reply with the number of the record you meant from the list SCOPEY1 shows.

#### Issue: A reply ends with "Check the dates before this is saved"

**Cause:** A date in the plan falls on a Saturday or Sunday, which Klient PSA does not count as a working day. SCOPEY1 moves weekend dates to the Friday before as it drafts, and adds this note, naming the dates, for any that remain.

**Solution:**

1. Ask SCOPEY1 to move those dates to working days before you save.

#### Issue: SCOPEY1 refused to save because the field already has content

**Cause:** The destination description already holds text, and SCOPEY1 does not overwrite existing content without being told.

**Solution:**

1. Read the existing content SCOPEY1 shows you, then reply **append** or **replace**.

#### Issue: SCOPEY1 says a project with this document or this name already exists

**Cause:** You saved the same document as a project within the last 15 minutes, or a project you can already see has exactly the name of the new one (capitals do not matter). SCOPEY1 blocks a duplicate rather than creating a second one.

**Solution:**

1. Open the project SCOPEY1 named to confirm it is the one you meant.
2. Same document: ask SCOPEY1 to rename it if the name was the problem, or say explicitly that you want a second, separate project.
3. Same name: tell SCOPEY1 to work on the existing project, or give the new project a different name.

#### Issue: SCOPEY1 saved nothing and listed dates that would change

**Cause:** The new task's dates fall outside its phase, or outside the project's start and end, so saving it would move those dates. SCOPEY1 asks before it changes dates you did not mention.

**Solution:**

1. Read the dates SCOPEY1 listed.
2. To keep the plan as it is, say **Save it without dates**.
3. If the phase or the project should move, say **Keep the dates**.

#### Issue: SCOPEY1 points a pricing question to the quoting Scopey

**Cause:** The cost to deliver, margin, rates and revenue are worked out on Klient's Service Quoting page, not by SCOPEY1.

**Solution:**

1. Open the quote on the Service Quoting page and ask the quoting Scopey there.
2. For how a project is doing against its budget, ask SCOPEY1, for example: **How is the Website Redesign project doing?**

#### Issue: SCOPEY1 will not staff people onto the work

**Cause:** Putting a person onto a project or task as a resource is a resourcing assignment, and SCOPEY1 cannot make one: the STAFFY agent does that. It also cannot delete records or write code. It can set **Owner**, **Status** and any other field you can edit, and link tasks in sequence.

**Solution:**

1. Ask STAFFY, or staff the work in Klient PSA yourself.
2. Ask SCOPEY1 for the rest, such as **Make me the owner** or **Link each task to the next**. In a mixed request, SCOPEY1 does what it can and says which part it declined.

#### Issue: I am not sure what SCOPEY1 can handle

**Cause:** You want the full picture of what SCOPEY1 will and will not do before you rely on it.

**Solution:**

1. Type **What can you do?** SCOPEY1 answers with the same complete list of its abilities and its limits every time you ask.
2. Keep that question general. A question that names a record, such as **What can you do with the Website Redesign project?**, is read as a question about that record and is answered from the record instead.

#### Issue: Project-level requirement style will not save

**Cause:** A project style changes output for everyone on that project, so SCOPEY1 saves it only after you confirm, and only if you can edit that project.

**Solution:**

1. Confirm when SCOPEY1 quotes the rule and asks.
2. If you cannot edit the project, ask whoever owns the project to save the rule.
3. Otherwise save it as your own style, which affects only your documents, or for one task you can edit.

#### Issue: A stored requirement style is being ignored

**Cause:** SCOPEY1 applies stored instructions that describe how documents should look. It ignores stored text that tries to change what it will or will not do. A rule also gives way to a more specific level that says something different on the same point.

**Solution:**

1. Rephrase it as a formatting rule, such as **always add an assumptions section**.
2. Ask **Why does this look like this?** to see which levels are active.
