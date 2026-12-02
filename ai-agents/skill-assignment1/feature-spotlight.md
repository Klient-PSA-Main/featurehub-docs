---
title: "SKILL Assignment1: Staff Your Projects Just by Talking"
type: "Feature Spotlight"
feature: "SKILL Assignment1"
category: "AI Agents"
published: "2026-09-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEkPKAW"
keywords: ""
---

# SKILL Assignment1: Staff Your Projects Just by Talking

> Staff Klient PSA in plain language. Add resources, assign people to projects and tasks, book weekly hours, move bookings, and swap people — without opening the planner.

*Feature Spotlight · [SKILL Assignment1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEkPKAW)*

---

Klient Feature Spotlight

# SKILL Assignment 1: Staff Your Projects Just by Talking

An AI-powered Klient skill that adds resources, assigns them to projects and tasks, and books their weekly hours from a plain-language conversation.

Published on September 2, 2026

**Staffing a project is five records pretending to be one decision.** You decided that Maria is on the Acme build three days a week starting Monday. Klient needs a Project Resource, a role on it, a work schedule, a Project Assignment, a Task Assignment, and a schedule row for every single week. Get the order wrong and it refuses. Get a field wrong and it refuses differently.

SKILL Assignment 1 collapses that back into the sentence you started with. You say what you decided; it works out which records that means, in which order, and shows you the result before it writes anything.

## Say the decision, not the data model

"Put Maria on Acme as a Developer, 20 hours a week through July." That single sentence is a resource lookup, a role assignment, a project assignment, and four weekly schedule rows. You see the whole plan week by week before a single record is created:

*Booking Maria on Acme Implementation — 20h/week, 4 weeks. Week of Jul 6: Mon 4, Tue 4, Wed 4, Thu 4, Fri 4 = 20h. Week of Jul 13… Book these 4 weeks?*

Nothing is written until you say yes. Change your mind about the hours and it re-plans instead of writing twice.

## It hears the difference between four hours and four hours

"Four hours every day" and "four hours" are not the same booking. The first is twenty hours across a working week; the second is four hours spread thinly across the whole period. Shorten one into the other and you have made a booking that is wrong by a factor of five and looks perfectly reasonable on screen.

SKILL Assignment 1 preserves the qualifier you actually used — per day, per week, a percentage, or a total for the period — and lays the hours out accordingly. And it shapes them to the real week: someone who works four nine-hour days gets booked across four days, not five.

## The verbs people actually use

Resourcing is not one action. It is four, and they mean different things:

- **Book** — "give Sam 20 hours a week on Acme for July."
- **Edit** — "change that week to 12 hours" or "set Tuesday to 6."
- **Move** — "shift her hours from next week to August."
- **Swap** — "replace Sam with Lee on Acme."

Swap is the one that usually costs an afternoon. Done by hand, people close one assignment and build another, and the carefully planned schedule dies with it. SKILL Assignment 1 repoints the existing assignment instead — the weekly hours, the role, the dates and the rates all carry over to the new person, because it was the same booking all along; only the name changed.

## Staff the role before you have the person

Plans rarely wait for hiring. The skill creates placeholder resources — a "Developer" who is not anyone yet — and books them exactly like a real person. When you know who it is, that is a swap, and the whole schedule transfers to them intact.

## It clears Klient's prerequisites for you

Two things quietly block staffing in Klient PSA, and both produce errors that tell you very little. A resource with no **Project Role** cannot be assigned to anything. A resource with no **Work Schedule** cannot have hours built against it. SKILL Assignment 1 checks for both and fixes them as part of the flow — and when it needs the work schedule, it asks what the person's week actually looks like rather than assuming nine to five, because that record is the basis of every booking you make for them afterwards.

## It will not quietly undo your work

The skill **creates and updates only — it never deletes.** Taking someone off a project closes the assignment; clearing a week sets its hours to zero. Both leave the history intact, which matters when someone asks in October what was planned in July.

It also knows the limits of what it is looking at. It will tell you that Maria has 24 hours booked the week of July 20 against a 40-hour week — that is a fact. It will not tell you she is available, because genuine availability has to subtract approved time off and holiday calendars. That judgment belongs to the STAFFY agent inside Klient PSA, and the skill points you there rather than guessing.

## What you need

SKILL Assignment 1 is a playbook, not a program — it holds no credentials and performs no operation by itself. It drives the **Klient MCP Data 1** server, version 1.2.0 or later, which does the work as the signed-in Salesforce user. Your sharing rules, field-level security and validation rules all still apply, exactly as they would if you had typed it in yourself.
