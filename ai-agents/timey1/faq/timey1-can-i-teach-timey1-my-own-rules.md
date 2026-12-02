---
title: "TIMEY1 - Can I teach TIMEY1 my own rules?"
type: "FAQ"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d5330AA"
keywords: ""
---

# TIMEY1 - Can I teach TIMEY1 my own rules?

> Yes. Tell TIMEY1 a lasting habit in your own words, such as "skip my lunch meetings" or "never log anything on Fridays". It shows the rule and saves it only after you confirm, in a private file only you can see.

*FAQ · [TIMEY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d5330AA)*

---

## Question

Can I teach TIMEY1 my own rules?

## Answer

Yes. Tell TIMEY1 a habit in your own words, such as "skip my lunch meetings", or ask for a change you just made to be kept with "make it a rule", "remember it" or "from now on". TIMEY1 shows the rule and saves it only after you say yes; words like "always" that just describe your week change the open draft and the rule is only offered. Rules are kept in your private Salesforce File TIMEY Preferences - <name> (<Id>) and never loosen what your administrator set.

**Yes.** Tell TIMEY1 a habit you want it to keep, in your own words, and it remembers it from then on — for example *skip my lunch meetings*, *never log anything on Fridays* or *put standups on Daily Scrum in the current sprint*.

**A rule is saved only when you ask for one, and only after you confirm.** A rule sentence on its own (*always skip meetings whose title contains webinar*) is shown as a rule, with Yes and No. To keep a change you made to your timesheet, say *make it a rule*, *remember it*, *from now on …* or *save that as a rule*. TIMEY1 shows each rule in its written form, with what it does, and saves it only after you say yes. Several rules at once are numbered, and you can confirm all of them or pick some (*1 and 3*).

The kinds of rule you can set:

- **Meetings to skip** — by a word in the title or how it starts, shorter than a number of minutes, all-day, or starting after or before a time
- **Days off** — weekdays, public holidays, a date, or a date range
- **Work** — *Don't suggest*, *Don't log time on* or *Only log time on* a project or task by name, an account's projects, work with a field value (custom fields too), ended projects, tasks assigned to you, or only the current sprint
- **Notes and billable**
- **Hours** — fill each workday to a total, rounding (of all your time, not one task or meeting), a minimum entry, skipping short entries, a daily or weekly maximum (TIMEY1 asks before going over), and a warning when a week is short
- **Where meeting time goes** — meetings TIMEY1 cannot match, or meetings with a title word, to a project or task
- **The week and submitting** — start from last week, show the week before submitting, or don't submit a week under a number of hours
- **How TIMEY1 talks** — the reply language, short replies, no tips

Any rule can be limited to some weekdays or to dates, for example *from 1 Oct 2026 to 15 Oct 2026*. A rule whose end date has passed stays and is shown as expired. Field values come from your org: your word is matched to the real value, and a value your org does not have is refused, with the real ones listed.

**Your rules apply everywhere TIMEY1 acts** — Fill my timesheet, Log my meetings, Show my meetings, Log Time, copying last week, suggestions and choice lists, My Work and Submit — while the work is built. When you save a draft, rules are checked again only for rows you did not place by hand: a row you put on a task stays there. Replies say what a rule did, for example *Skipped by your rules: Gym (Mon, Wed)*. *Don't log time on* and *Only log time on* make TIMEY1 ask first when you log directly; *Don't suggest* still lets you log.

**Where they are kept.** Your rules live in a private Salesforce File whose title starts with `TIMEY Preferences`, followed by your name and Id, owned by you and attached to no record. Other users cannot find or open it, and TIMEY1 will not show your rules to anyone else; as with any Salesforce file, a system administrator who has the file's Id can open it. You can open and edit the file by hand: a line TIMEY1 cannot read is reported to you by line number every time, never dropped. The file starts with a block of suggested rules, all turned off with a `#` — none applies until you remove the `#`. If you have no file, TIMEY1 works exactly as before.

**Seeing and changing them:**

- **What do you remember?** — lists your saved rules, numbered, with any unreadable or expired lines
- **What rules can I set?** — shows examples, marked as examples
- **What are the admin rules?** — shows the settings your administrator set that limit your rules
- Remove or change by asking — *forget the gym rule*, *remove 3*, *change 5 to Sundays*, *remove the expired ones*. TIMEY1 shows what will change and does it after you confirm.

**With a draft open, a change to this week changes only the draft.** Words like *always* or *usually* that just describe the week do not save a rule: the draft changes and TIMEY1 offers the rule (*Want … for every week too? Say make it a rule.*). A message that mixes row changes and a rule you ask for gives one plan, and the rule is saved with that plan's yes. When your words could still mean either, TIMEY1 asks *Just this draft, or always?* A rule saved while a draft is open applies to that draft at once. If TIMEY1 took a message the wrong way, say *no rule, timesheet* or *I meant my rules* and it is redone where you meant it.

**Rules are written in English for now.** A request in French gets a French reply saying so. Some rules cannot exist, by design, because TIMEY1 only knows each meeting's title, start, end and whether it is all-day: rules about attendees, the organiser, declined or tentative meetings, recurring meetings or part of a day's hours, and exceptions with "except" or "unless". TIMEY1 says so and names the closest rule that works.

Your rules can only narrow what TIMEY1 does, never loosen what your administrator set. Personal rules work in the panel and in Slack.
