---
title: "PLANNY1 - eLearning"
type: "eLearning"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-07-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACcbKAG"
keywords: "PLANNY1, Agentforce project manager, Agentforce PSA agent, Agentforce portfolio management, Agentforce morning brief, Agentforce project health, Agentforce Klient PSA, AI project management agent, Salesforce Agentforce agent, project risk Agentforce"
---

# PLANNY1 - eLearning

> Interactive course on PLANNY1, the AI project manager: how the chat works, why context-aware and embedded modes change the answer, the four views it is built for, the automated morning and night briefs, and the setup req

*eLearning · [PLANNY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACcbKAG)*

---

PLANNY1 is an AI project manager you talk to. Ask it what needs attention, what the week ahead looks like, or how a project is really doing, and it answers from your live Klient PSA data — with clickable links straight to the records it is talking about.

It also works the other way round: briefs arrive on a schedule whether or not you remember to ask.

## In this course you'll learn

- How the chat works, and the shortcuts worth knowing on day one
- Why PLANNY1 answers differently depending on where you opened it
- The four questions it is built to answer well
- The briefs that arrive automatically, morning and night
- What has to be set up before any of it works

## Talking to PLANNY1

PLANNY1 appears as a chat panel. Open it and you get a welcome screen with **suggested starters** — use them the first few times; they show you the shape of question it answers best.

![The PLANNY1 welcome screen showing four suggested starter chips aimed at project managers.](https://klient.com/wp-content/uploads/2026/07/planny1-welcome-screen-agentforce-chat-interface-1-scaled.png)

The starters cover the four things it is built for: Morning Brief, Night Recap, Week Ahead and Priority List.

![The PLANNY1 chat component showing the Morning Brief, Night Recap, Week Ahead and Priority List starter chips.](https://klient.com/wp-content/uploads/2026/07/planny1-chat-component-starter-chips.png)

Responses are not plain text. PLANNY1 renders full markdown: tables for portfolio views, headers and ranked bullet lists for attention items, bold for emphasis — and, most usefully, **clickable links to Salesforce records**. A response about a slipping task contains a link to that task, so reading the answer and acting on it are the same motion.

#### Shortcuts

**Enter** sends your message. **Shift+Enter** adds a new line without sending — which matters when you want to give PLANNY1 several points in one question instead of firing off half a thought.

**Clear History** in the chat header starts a fresh session. Use it when you switch topics, so earlier context stops colouring the answers.

#### The disclaimer that never goes away

Below the input box sits a permanent notice: *PLANNY1 can make mistakes. Verify important project decisions.* It cannot be dismissed, and that is deliberate.

Treat PLANNY1's output as a well-informed first pass, not as an authority. It is very good at surfacing the thing you had not noticed; it is still your call whether to act on it.

## Where You Open It Changes the Answer

The same question can produce different responses depending on where the chat component is sitting. This is the single most useful thing to understand about PLANNY1.

#### Context-aware mode — on a project or task record

When the component is placed on a **project** or **task** record page, it reads the record you are looking at and scopes every question to it automatically.

So on a project record you can simply ask *"What needs attention?"* and get an answer about *that* project — no need to name it. Opening PLANNY1 from inside the record you are worried about is almost always faster than describing the record to it.

#### Embedded mode — the utility bar or a sidebar

An administrator can switch the component into a compact layout for narrow spaces such as the Salesforce utility bar. That keeps PLANNY1 one click away everywhere in the console without giving up a full page to it.

The trade-off is width: the compact layout is for quick questions, not for reading a wide portfolio table comfortably.

#### Slack

PLANNY1 is also reachable through Slack, which is where most people will actually read their briefs. Same agent, different doorway.

## The Four Questions It Answers Well

PLANNY1 will attempt anything, but it is purpose-built around four project-management views. Asking for these gets the best answers.

![A PLANNY1 morning brief showing a project portfolio health summary with the urgent items ranked.](https://klient.com/wp-content/uploads/2026/07/planny1-morning-brief-agentforce-portfolio-urgency-1.png)

The attention list is the one to reach for when you need to know what to do next rather than how things are going.

![A PLANNY1 ranked attention-items table for a project, showing overdue milestones, blocked tasks and escalated issues alongside the next action for each.](https://klient.com/wp-content/uploads/2026/07/planny1-attention-items-ranked-priority-list-1.png)

#### Portfolio view

Everything you own, together, as a table — the starting point when you manage several projects and need to know which one to open first.

#### Project health snapshot

How one project is actually doing, pulled from its live data rather than from the last status report someone typed.

#### Attention items

A ranked list of what is going wrong or about to. Each item links to the record, so you can fix it as you read.

#### Week ahead

What is coming — deadlines, milestones and commitments — so the week is planned rather than survived.

There are resource-focused equivalents too, so a team member gets a brief about their own work rather than a portfolio they do not own.

## Briefs That Come to You

The part people underuse: you do not have to ask. PLANNY1 delivers on a schedule — including into Slack, so the brief reaches you where the team already is.

![A PLANNY1 morning brief delivered into a Slack channel, showing portfolio health with SPI and CPI indicators and overdue task counts.](https://klient.com/wp-content/uploads/2026/07/planny1-slack-morning-brief-portfolio-health.png)

- **Morning Brief** — what matters today, before the day starts.
- **Night Recap** — what actually happened, at the end of it.

Both come in a project-manager flavour and a resource flavour, so the content matches the reader's role rather than sending everyone the same portfolio.

### How the automation works

A scheduled job runs each morning — **8am UTC** — and iterates over everyone holding the PLANNY1 permission set, generating a PM brief for project owners and a resource brief for team members, then delivering both through every configured channel at once. A matching job handles the night report.

Two things follow from that. First, briefs are **pushed, not pulled** — nothing is missed because somebody forgot to check. Second, **8am UTC is not 8am for you**: if your team is in another timezone, work out when that actually lands locally before deciding the schedule is wrong.

Delivery channels are configurable, which is how the same brief reaches people in Slack, in Salesforce, or both.

## Setup

Four things have to be in place. If PLANNY1 is silent or missing, the cause is almost always one of them.

![Salesforce permission set assignments showing Klient PLANNY 1 and Agentforce Agent PLANNY1 Permissions both enabled.](https://klient.com/wp-content/uploads/2026/07/planny1-permission-sets-assignment.png)

#### The permission set

Users need the PLANNY1 permission set. It does double duty: it grants access, and it is also the list the scheduled jobs iterate over. **No permission set, no automated briefs** — not just no access.

#### The Agentforce bot template

PLANNY1 runs on an Agentforce agent, deployed from its bot template. This is what actually answers the questions.

#### Scheduled report setup

The morning and night jobs have to be scheduled. Chat can work perfectly while briefs never arrive, and this is why — they are separate pieces of setup.

#### Page layout placement

The chat component has to be placed where people will use it — on the project record page for context-aware answers, and in the utility bar in embedded mode for always-available access. Placement is what decides whether you get context-aware behaviour at all.

You open PLANNY1 from a project record page and ask "What needs attention?" without naming the project. What happens?

- It asks you which project you mean
- It answers about that project — context-aware mode reads the record from the page
- It returns attention items across your whole portfolio
- It returns nothing until you provide a project name

When the component sits on a project or task record page it scopes every question to that record automatically. That is why opening PLANNY1 from inside the record you are worried about is faster than describing the record to it.

The AI disclaimer under the input box can be dismissed once you have read it.

- True
- False

False. "PLANNY1 can make mistakes. Verify important project decisions." is permanent and cannot be dismissed — deliberately, because responsibility for project decisions stays with you no matter how good the analysis looks.

Chat works fine, but nobody on the team is receiving morning briefs. What should you check first?

- Whether the component is in embedded mode
- Whether the scheduled reports are set up, and whether users hold the PLANNY1 permission set the job iterates over
- Whether users are pressing Enter instead of Shift+Enter
- Whether the AI disclaimer has been dismissed

Chat and briefs are separate pieces of setup — the agent can answer perfectly while no schedule exists. The morning job also iterates over PLANNY1 permission set holders, so a user without it gets no brief even though the schedule is running.

Your team is in New York and reports the morning brief "arrives at a strange time". What is the likely explanation?

- The schedule is misconfigured and should be re-created
- The job fires at 8am UTC, which is not 8am local — it needs converting to your timezone
- Briefs are delivered when each user first logs in
- Delivery channels are queued and deliver at random times

The morning scheduler runs at 8am UTC. For a distributed team that is a different local hour for everyone, so "strange time" is usually the schedule working exactly as designed rather than a fault.

Which of these does PLANNY1 give you directly in the chat? Select all that apply.

- A portfolio view of the projects you own
- A ranked list of attention items
- Clickable links that open the related Salesforce records
- A view of the week ahead
- Direct editing of task records inside the chat window

PLANNY1 is built around portfolio, project health, attention items and the week ahead, and it renders record links so you can jump straight to the thing that needs fixing. The editing happens on the record you open — the chat gets you there, it is not itself an editor.
