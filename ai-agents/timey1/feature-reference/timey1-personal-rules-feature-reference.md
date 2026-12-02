---
title: "TIMEY1 - Personal Rules - Feature Reference"
type: "Feature Reference"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA"
keywords: ""
---

# TIMEY1 - Personal Rules - Feature Reference

> Complete reference for TIMEY1 personal rules: telling TIMEY1 lasting habits in your own words, every rule kind and written form, dates on rules, where rules apply, admin-always-wins, and the private TIMEY Preferences fil

*Feature Reference · [TIMEY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA)*

---

Feature Reference

# TIMEY1 - Personal Rules

Complete reference for TIMEY1 personal rules: the lasting habits each user tells TIMEY1 in their own words, how rules are added, seen, changed and removed, every kind of rule and its written form, where rules apply, how the administrator's settings always win, and the private TIMEY Preferences file that holds them. For the rest of TIMEY1, see the [TIMEY1 Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG).

Personal Rules

[1. What Personal Rules Are](#feature-1)[2. Add a Rule](#feature-2)[3. Kinds of Rule](#feature-3)[4. Weekdays and Dates on a Rule](#feature-4)[5. Where Rules Apply](#feature-5)[6. See, Change and Remove Rules](#feature-6)[7. Just This Draft, or Always?](#feature-7)[8. The Admin Always Wins](#feature-8)[9. Your TIMEY Preferences File](#feature-9)[10. Limits and What Is Not Possible](#feature-10)

---

## How Personal Rules Work

Personal rules are lasting habits each user tells TIMEY1 in their own words — *skip my lunch meetings*, *never log anything on Fridays*, *put standups on Daily Scrum in the current sprint*. A rule is made only when the user asks for one — with a rule sentence on its own, or with words such as *make it a rule*, *remember it*, *from now on* or *save that as a rule*. TIMEY1 writes each one down in a fixed form, shows it back, and saves it only after the user says yes. From then on it follows the rule every time it builds or saves time for that user. Rules belong to the user who set them and can only narrow what TIMEY1 does: they never loosen what an administrator has set (see [8. The Admin Always Wins](#feature-8)). Personal rules work in the panel and in Slack.

### 1. What Personal Rules Are

Tell TIMEY1 a habit once, and it follows it every week.

#### What it does

Turns what you say into a rule in its written form — for example **Skip meetings whose title contains "lunch"** — and keeps it in a private file of your own (see [9. Your TIMEY Preferences File](#feature-9)). Saved rules are applied when TIMEY1 fills your week, logs your meetings, logs time, suggests work and submits (see [5. Where Rules Apply](#feature-5)).

#### Who it's for

Every TIMEY1 user with recurring habits: meetings that are never work, days that are never worked, work that should never be suggested, a fixed rounding step, a project that always gets standups.

#### Why use it

You correct the same thing once instead of every week. The draft comes out the way you would have edited it by hand, and the reply says what your rules did.

#### Tips

- A user with no rules sees TIMEY1 behave exactly as it did before rules existed.
- Your rules are private. TIMEY1 will not show another person's rules.
- A rule is saved only when you ask for one and say yes to the rule TIMEY1 shows. Words such as "always" or "usually" that only describe your week in a change to your rows never save a rule by themselves (see [7. Just This Draft, or Always?](#feature-7)).

### 2. Add a Rule

Say the habit; check the rule TIMEY1 shows back; confirm.

#### What it does

Reads your words, works out which kind of rule they are, checks the rule against your own work, your org's fields and your administrator's limits, and shows it as *I'll remember this:* with the rule in its written form and what it does, then asks *Shall I save it?* with **Yes** and **No**. Nothing is saved until you say yes.

#### Who it's for

Any user setting up a habit, in plain words, without learning a syntax.

#### Why use it

You see exactly what TIMEY1 will follow before it follows it, so a misread rule never quietly changes your timesheet.

#### How to Use It

1. Tell TIMEY1 the habit in your own words, for example **"skip my lunch meetings"** or **"never log anything on Fridays"**. A rule sentence on its own, such as **"always skip meetings whose title contains webinar"**, is shown as a rule even with a draft open. Several habits can go in one message.
2. Read the preview. Each rule is shown in its written form with what it does; several rules are numbered.
3. Say **yes** to save them all, or pick some — **"1 and 3"**, **"all but 2"**. TIMEY1 replies with the rules it saved.

#### What TIMEY1 Checks Before Offering a Rule

- **Your words only.** What a rule is about — the meeting word, the weekday, the date, the number, the project or task — must be in what you said. TIMEY1 never invents a date, a number or a name; if one is missing, it asks.
- **Your own work.** A rule that names a project, task or account must match your own assignments. If it does not, nothing is saved and the closest matches are offered. The preview says which of your work the rule covers.
- **Your org's real values.** A rule on a field — *Project Status*, *Billable*, or one of your org's custom fields — is matched against the org's own fields and picklists. Your word is matched to the real value ("done" becomes *Completed*, a spelling slip is forgiven); a word that fits several values is asked about; a value the org does not have is refused, with the real values listed.
- **Two meanings, one question.** "next Friday" without a date asks which Friday. A meeting word that is also a project name asks whether you meant the meetings or the work.
- **One answer per question.** Some rules can only have one answer at a time: the daily or weekly maximum, rounding, the minimum entry, filling days, the language, the billable default, where unmatched meetings go, and whether to ask for notes. A new rule for the same question, with overlapping dates, replaces the old one, and the preview says *This replaces your rule: …*. Rules that add up — meetings to skip, work to avoid, days off — never replace each other.
- **Clashes are refused.** A rule that cannot hold alongside one you have is refused, naming the rule it clashes with — filling a day past its maximum, a weekly minimum above the weekly maximum, or sending time to work you said not to log on.
- **Past days off are asked about.** A day off that has already passed gets a question (did you mean next year?).
- **The administrator's limits.** See [8. The Admin Always Wins](#feature-8).

#### Tips

- To keep a change you just made to your timesheet as a rule, ask for it: **"make it a rule"**, **"remember it"**, **"from now on …"** or **"save that as a rule"**, then say yes to the rule shown.
- "only" in your words makes an **Only log time on** rule.
- A day you say you are back ("back on the 29th") never becomes a day off.
- A reason ("they're usually out of office") is not a rule, and nor is filler such as "thanks". Every part of your message that asks for something is either covered by a rule or asked about.
- A rule that differs from a saved one only in case, punctuation or spacing is the same rule, and is not saved twice.

### 3. Kinds of Rule

Every rule TIMEY1 can keep, with the words you might use and the written form it saves.

#### What it does

Covers what a person does by hand on their timesheet — which meetings become time, which days, which work, notes, billable, hours, where meeting time goes, how the week starts and when it is submitted — plus how TIMEY1 talks to you. Text to match is always written in double quotes.

#### Who it's for

Users deciding what to ask for, and anyone reading or hand-editing their rules file.

#### Why use it

Knowing the written forms tells you exactly what a rule will and will not do.

#### Meetings to Skip

You might say: **"skip my lunch meetings"**, **"ignore Busy blocks"**, **"skip anything under 15 minutes"**.

| Written form | What it does |
| --- | --- |
| `Skip meetings whose title contains "lunch"` | Meetings whose title contains that text are not put on the timesheet. |
| `Skip meetings whose title starts with "!"` | Meetings whose title starts with that text are not put on the timesheet. |
| `Skip meetings shorter than 15 minutes` | Short meetings are not put on the timesheet. |
| `Skip all-day meetings` | All-day meetings are not put on the timesheet. |
| `Skip meetings that start after 5 PM` | Meetings starting later are not put on the timesheet (or `before 8 AM`; `5:30 PM` works). |

Title text matches whatever the case, accents or emoji, and with or without a plural ending: `"town halls"` matches *Town Hall - Q4*, and `"standup"` matches *Daily Standups*.

#### Days Off

You might say: **"never log anything on Fridays"**, **"I'm off 10 to 20 Oct"**, **"nothing on public holidays"**.

| Written form | What it does |
| --- | --- |
| `Don't log anything on Fridays` | Nothing on that weekday. Several days: `on Mondays and Fridays`; both weekend days: `on weekends`. |
| `Don't log anything on public holidays` | Nothing on public holidays. |
| `Don't log anything on 3 Oct 2026` | Nothing that day (leave, a day off). |
| `Don't log anything from 10 Oct 2026 to 20 Oct 2026` | Nothing on those days, inclusive. |

#### Work

You might say: **"don't suggest the Acme Rollout project"**, **"never log on cancelled projects"**, **"only log on tasks assigned to me"**, **"never suggest old sprints"**. A work rule starts with one of three verbs:

- **Don't suggest** — the work is not suggested, but you can still log on it.
- **Don't log time on** — the work is not suggested, and logging on it directly asks first.
- **Only log time on** — only this work is suggested and logged; anything else asks first.

| Written form | What it applies to |
| --- | --- |
| `Don't suggest project "Acme Rollout"` / `… task "Grooming"` | Work whose name contains that text. |
| `Don't suggest projects for account "Acme Corp"` | That account's projects (or `tasks for account`). |
| `Don't log time on tasks where Billable is "No"` | Work with that field value. Any field, including your org's custom fields, by its label. |
| `Only log time on projects where Project Status is "Pipeline" or "In Progress"` | Work with any of those values. |
| `Don't suggest projects that have ended` | Projects whose end date has passed. |
| `Only log time on tasks assigned to me` | Your own task assignments (or `projects assigned to me`). |
| `Only suggest the current sprint` | For each day, only the sprint that is current then — the newest-started of projects named like *Administration - Sprint …* — never an older one. |

#### Notes

| Written form | What it does |
| --- | --- |
| `Always ask me for a note when logging time` | No entry is saved without a note. It may end with `on project "Acme"`, `on task "Build"` or `on projects for account "Acme Corp"`. |
| `Don't ask me for notes` | No note prompts, unless your administrator requires notes. |
| `Use the meeting title as the note` | Time from a meeting gets its title as the note. |
| `Put notes in the weekly note` | Notes go in the weekly note, not the daily ones. |
| `Use the note "client call" for meetings whose title contains "Acme"` | A fixed note for those meetings. |

#### Billable

| Written form | What it does |
| --- | --- |
| `Log meetings as non-billable` | Time from meetings gets that flag (`billable` or `non-billable`). |
| `Log time as billable by default` | The flag when nothing else decides it. |
| `Log time on project "Acme" as non-billable` | The flag for that project or task. |
| `Log meetings whose title contains "Acme" as billable` | The flag for time from those meetings. |

The billable flag is usually your administrator's. A billable rule that the timesheet settings control is refused, however it is worded (see [8. The Admin Always Wins](#feature-8)).

#### Hours

| Written form | What it does |
| --- | --- |
| `Fill each workday to 8 hours` | When filling, TIMEY1 says how far each day is short of that total and asks where the time goes. It never invents work to fill the gap. |
| `Round time to 15 minutes` | Each entry is rounded to the nearest step. `Round time up to 15 minutes` rounds up; `down` rounds down. Rounding applies to all your time, never to one task or meeting; asked for one, TIMEY1 says so and saves nothing. |
| `Log at least 30 minutes per entry` | A shorter entry is raised to that length. |
| `Don't log anything under 15 minutes` | Nothing shorter is put on the timesheet. |
| `Don't log more than 8 hours a day` | TIMEY1 asks before a day goes over. |
| `Don't log more than 40 hours a week` | TIMEY1 asks before a week goes over. |
| `Warn me if my week is under 40 hours` | TIMEY1 says so when a week is short. |

#### Where Meeting Time Goes

| Written form | What it does |
| --- | --- |
| `Put unmatched meetings on project "Admin"` | Meetings TIMEY1 cannot match go there (or on a `task`). |
| `Put meetings whose title contains "standup" on task "Daily Scrum"` | Those meetings always go there. |
| `… on task "Daily Scrum" in the current sprint` | The task of that name in whichever sprint is current, so the rule survives each new sprint. |

#### The Week and Submitting

| Written form | What it does |
| --- | --- |
| `Start each week from last week's timesheet` | When you fill an empty week, the draft starts as a copy of last week's rows. |
| `Show me the week before submitting` | TIMEY1 shows the week and asks before submitting. |
| `Don't submit a week under 40 hours` | A shorter week is not submitted. |

#### How TIMEY1 Talks

| Written form | What it does |
| --- | --- |
| `Answer me in French` | Replies in that language. |
| `Keep replies short` | Short replies. |
| `Don't show tips` | No tips. |

#### Tips

- Ask **"What rules can I set?"** for examples, or **"show me all rule types"** for every kind (see [6. See, Change and Remove Rules](#feature-6)).
- Looser wordings are read as the written form: "non-billable tasks" means `Billable is "No"`; "cancelled projects", "on-hold tasks" or "projects that are finished" mean a status; "previous" or "past" projects mean `projects that have ended`.
- A name with extra words around it is matched to the longest of your real project or task names inside it: "unplanned meetings of current sprint" is the task *Unplanned Meetings*, in the current sprint.

### 4. Weekdays and Dates on a Rule

Limit any rule to certain weekdays, to a date range, or both.

#### What it does

Any rule except the day-off rules may end with a weekday limit, a date suffix, or both — for example `Don't log more than 6 hours a day on Fridays`, or `Skip meetings whose title contains "gym" from 1 Oct 2026 to 15 Oct 2026`.

#### Who it's for

Users whose habits change on certain days or for a stretch of time — a short project, a season, a temporary arrangement.

#### Why use it

A rule that ends on its own does not have to be remembered and removed later.

#### Forms You Can Use

| Suffix | Meaning |
| --- | --- |
| `on Fridays` (or `on Mondays and Fridays`, `on weekdays`, `on Mon to Thu`) | Applies only on those weekdays. |
| `from 1 Oct 2026 to 15 Oct 2026` | From the first date to the second, inclusive. |
| `from 1 Oct 2026` | From that date on. |
| `until 15 Oct 2026` | Up to and including that date. |

#### Tips

- Dates can be written `1 Oct 2026`, `1 October 2026`, `Oct 1, 2026` or `2026-10-01`. A weekday may lead the date (`on Saturday 3 Oct 2026`) only if it matches the date.
- **Slash dates are refused.**`1/10/2026` is 1 October in France and 10 January in the US, so it is never guessed.
- A missing year means the current year. A yearless range that would end before it starts (`from 20 Dec to 5 Jan`) ends the following year.
- **"Don't log anything until 20 Oct 2026"** means from today, as people say it, and is saved with today as its start date.
- **A rule whose end date has passed is expired.** It stays in your list, marked as expired, and no longer applies. Remove expired rules with **"remove the expired ones"**.
- A dated day off still applies to its own dates when you fill that week late.

### 5. Where Rules Apply

Everywhere TIMEY1 builds, suggests, saves or submits time — as the work is done, not afterwards.

#### What it does

Applies your saved rules in every flow that touches your time, while the draft or entry is being built. Each reply ends with a line saying what your rules did, so nothing disappears silently.

#### Who it's for

Every user with saved rules who wants to know why a meeting is missing or a row went where it did.

#### Why use it

Because rules are applied when the draft is built, the preview you confirm is already the week your rules describe. When you save, your rules are checked once more for the rows you did not place by hand; if they would change the draft (for example, a rule saved in another chat), nothing is saved yet, the draft is shown as it now stands, and TIMEY1 asks for **yes** again.

#### Flows That Follow Your Rules

| Flow | What your rules do there |
| --- | --- |
| Fill my timesheet ([TIMEY1 Feature Reference, 2.1](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)) | Skipped meetings and days off are left out; meetings are placed by your rules; hours are shaped; work you do not want suggested is left out; an empty week can start from last week; a short day or week is pointed out. |
| Copy from schedule ([TIMEY1 Feature Reference, 2.2](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)) | Days off and work rules apply; hours are shaped; billable flags follow your rules where the admin allows. |
| Show my meetings ([TIMEY1 Feature Reference, 3.1](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)) | Meetings you skip are left out. |
| Log my meetings ([TIMEY1 Feature Reference, 3.2](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)) | Skipped meetings and days off are left out; meetings are placed by your rules; notes and billable flags follow your rules where the admin allows. |
| Log Time ([TIMEY1 Feature Reference, 4.1](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)) | A day off, **Don't log time on** work, or work outside an **Only log time on** rule asks first; a maximum asks before it is passed; hours are shaped. |
| Task and project suggestions and choice lists ([TIMEY1 Feature Reference, 4.2](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)) | Work you do not want suggested is not offered. |
| My Work ([TIMEY1 Feature Reference, 6.6](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)) | Work you do not want suggested is left out. |
| Submit ([TIMEY1 Feature Reference, 5.2](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)) | Shows the week first, or refuses a week under your minimum, when your rules say so. |

#### What the Reply Says

- *Skipped by your rules: Gym (Mon, Wed)* — meetings a rule left out, with their days.
- *Placed by your rules: Standup → Project > Task* — meetings a rule sent to a project and task.

#### Tips

- **Don't suggest** only hides work. You can still log on it directly, and TIMEY1 does not ask.
- A row you put on a task yourself stays there. When the draft is saved, rules are re-checked only for rows you did not place by hand.
- Every rule is checked again against your administrator's limits each time it is applied, not only when it was saved (see [8. The Admin Always Wins](#feature-8)).

### 6. See, Change and Remove Rules

Ask what TIMEY1 remembers, then change or remove rules in your own words.

![TIMEY1 chat answering What do you remember? with a numbered list of thirteen saved personal rules, such as Fill each workday to 8 hours, Skip all-day meetings and Skip meetings whose title contains lunch](https://klient.com/wp-content/uploads/2026/10/timey1-personal-rules-what-do-you-remember.png)

#### What it does

Lists your saved rules, numbered, and lets you remove or change them by name, by number or all at once. Every removal or change is shown first and done only after you confirm.

#### Who it's for

Users whose habits have changed, and anyone checking why TIMEY1 did something.

#### Why use it

You keep full control of your rules without opening the file.

#### Questions You Can Ask

| Ask | What you get |
| --- | --- |
| **"What do you remember?"** (also a starter button) | Your saved rules, numbered, with any line TIMEY1 cannot read (by line number) and any expired rule marked as expired. |
| **"What rules can I set?"** | Examples, marked as examples that are not saved. **"show me all rule types"** lists every kind. |
| **"What are the admin rules?"** or **"who set these rules?"** | The TIMEY1 Agent Instructions that apply to everyone, the ones on your own resource profile when you are allowed to read that field, and the timesheet settings that limit rules. |

#### How to Use It

1. Ask **"What do you remember?"** to see your rules and their numbers.
2. Remove rules by their words, by number or all at once — **"forget the gym rule"**, **"remove 3"**, **"3 and 5"**, **"all but 2"**, **"remove the expired ones"**, **"remove everything"**.
3. Change a rule by number or by its words — **"change 5 to Sundays"**, **"rule 13, make it yoga"**, **"make the max 10 hours"**.
4. Read the preview — exactly the lines that will go, or *I'll remove … / I'll remember …* for a change — and confirm. You can pick some ("1 and 3").

#### Tips

- A change gets every check a new rule gets. If the new rule cannot be offered, the old one is not removed either.
- When two rules fit your words equally, TIMEY1 asks which — unless you said "both", "all", "ones" or "rules". When a number and your words point at different rules, it asks too.
- A word that names none of your rules ("the yoga rule" when you have none) removes nothing, and your list is shown.
- A number with no words that change anything ("for #1 Fill each workday to 8 hours") is a new rule and removes nothing.
- A new answer to a one-answer question ("make the max 10 hours") replaces the old rule even if you do not name it.
- Comments, suggested rules and lines TIMEY1 cannot read are never touched by a removal.
- A bare number follows the last list TIMEY1 showed: "remove 3" after your rules list is rule 3, after a draft it is row 3. "#3" is always a timesheet row.

### 7. Just This Draft, or Always?

With a draft open, a change to this week changes the draft. A rule is saved only when you ask for one.

#### What it does

When a draft is open, a sentence that changes this week — for example "skip the DEV BOS meeting" — changes only the open draft, and TIMEY1 offers the rule: *Want … for every week too? Say make it a rule.* Words like "always" or "usually" that describe the week in a message that also changes rows are read the same way: the draft changes and the rule is offered, not saved. When your words could still mean either, TIMEY1 asks *Just this draft, or always?*

#### Who it's for

Users editing a draft who might, or might not, want the change every week.

#### Why use it

A one-off correction never turns into a permanent rule by accident, and a habit never has to be fixed twice.

#### What Happens With a Draft Open

| You say | What happens |
| --- | --- |
| A change to this week, such as **"skip the DEV BOS meeting"** | Only the open draft changes (*Changed only your open draft. No rule was saved.*) and the rule is offered. Say **make it a rule** to see it as a rule, then **yes** to save it. |
| Row changes with "always" describing the week, such as **"remove 8, DEV BOS always goes under L10"** | One plan for the changes. The rule is offered, not saved. |
| Row changes and a rule you ask for, such as **"remove 8, and from now on put DEV BOS under L10"** | One plan, ending with *And this rule, saved with your yes: …*. **yes** makes the changes and saves the rule. If you pick only some changes ("only 1"), the rule is not saved, and TIMEY1 says to say **make it a rule** to save it. |
| A rule sentence on its own, such as **"always skip meetings whose title contains webinar"** | Shown as a rule with **Yes** and **No**. Once saved, it also applies to the open draft. |

#### The Two Answers

When TIMEY1 asks *Just this draft, or always?*, the two answers are:

| Answer | What happens |
| --- | --- |
| **Just this draft** | Only the draft that is open now changes. No rule is saved. |
| **Always** | The rule is offered for saving as usual. Once saved, it also applies to this draft. |

#### Tips

- A rule saved while a draft is open applies to that draft at once. The draft keeps all its other rows.
- Words that ask for a rule — "make it a rule", "remember it", "from now on", "save that as a rule" — make it a rule; words about this draft — "this week", "these", "for now", a row number such as "#8" — make it an edit. With no draft open, a rule sentence is shown as a rule.
- Taken the wrong way? Say **"no rule, timesheet"** to have your previous message done on the timesheet instead, or **"I meant my rules"** to have it done on your rules.

### 8. The Admin Always Wins

A personal rule can only narrow what TIMEY1 does — never loosen what an administrator or manager has set.

#### What it does

Checks every rule when it is written, and again every time it is applied, against the timesheet settings and the Agent Instructions. A rule that would loosen them is refused when you write it, with the reason, and is never saved.

#### Who it's for

Administrators who need to know that personal rules cannot get round their configuration, and users who want to know why a rule was refused.

#### Why use it

Users get control over their own habits without any risk to billing, compliance or the boundaries an administrator set.

#### What a Personal Rule Cannot Override

- **Timesheet settings** — notes being required, the billable flag, and the weekly minimum and maximum. For example, `Don't ask me for notes` does not stop note prompts when your administrator requires notes, and a billable rule on a flag the settings control is refused.
- **Agent Instructions** — those written for TIMEY1 on the agent's Project Resource (see [TIMEY1 Feature Reference, 9. Agent Instructions](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)), and those on your own resource profile. A rule that goes against them is refused.

#### Tips

- Ask **"What are the admin rules?"** to see the Agent Instructions and timesheet settings that limit your rules (see [6. See, Change and Remove Rules](#feature-6)).
- The same principle applies to row changes: locked, submitted and approved lines, time off and holidays, a read-only billable flag and closed projects and tasks are always respected (see [TIMEY1 Feature Reference, 2.6](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)).

### 9. Your TIMEY Preferences File

Your rules are kept in a private Salesforce File that you can read and edit yourself.

#### What it does

Stores your rules, one per line, in a plain-text Salesforce File whose title starts with **TIMEY Preferences**, followed by your resource name and Id (**TIMEY Preferences - <your name> (<Id>)**), so an administrator can tell files apart. You own it, and it is attached to no record. Other users cannot find or open it; a system administrator who has the file's Id can open it, as with any Salesforce file. TIMEY1 finds it by its title and owner.

#### Who it's for

Users who prefer to see or edit their rules directly, and administrators and security reviewers asking where the rules live.

#### Why use it

Your rules are yours: kept in your org, under your name, readable by you at any time, with no new objects or fields.

#### What Is in the File

- **A short header** explaining the file. If a hand edit removes it, the next save puts it back.
- **Your rules**, one per line, in their written form.
- **A block of suggested rules, all commented out** with `#`. None of them applies until you delete the `#` at the start of the line. If you ask for a rule that is already there as a suggestion, that line is turned on rather than duplicated.

#### Editing It by Hand

1. Open your **TIMEY Preferences** file from your Salesforce Files and edit it as plain text: one rule per line, `#` at the start of a line for a comment.
2. Use the written forms in [3. Kinds of Rule](#feature-3). Hand-written lines are read a little more loosely — for example `Skip events containing lunch`, `Never` or `Dont` for `Don't`, short weekday names, optional quotes, `min`, `h` or `hours` for durations.
3. Ask **"What do you remember?"** to check. A line TIMEY1 cannot read is reported by its line number every time — it is never dropped and never deleted.

#### Tips

- When TIMEY1 saves, it rewrites every readable rule into its written form. Comments and lines it cannot read are left exactly as they are.
- The file is found by title, not extension, so a re-upload as `.md` still works. If you have two such files, the most recently changed one is used. A file titled just **TIMEY Preferences** is still found, and gets the full title on the next save.
- The file is read strictly: wordings that are understood in chat are not read from the file, so a stray line cannot quietly become a rule.
- Names keep their emoji and special characters exactly as they are on the record.

### 10. Limits and What Is Not Possible

What personal rules cannot do, and what TIMEY1 says when you ask.

#### What it does

Refuses a rule it cannot keep, says which limit it hit, and names the closest rule that works. It never guesses a rule into something you did not ask for.

#### Who it's for

Users whose habit does not fit a rule, and anyone setting expectations for personal rules.

#### Why use it

A clear "not possible, try this instead" is better than a rule that silently does something else.

#### Not Possible, by Design

- TIMEY1 knows only each meeting's title, start, end and whether it is all-day. So rules about **attendees**, the **organiser**, **optional, declined or tentative** meetings, or whether a meeting is **recurring** are not possible. TIMEY1 says so and offers the title word that would work.
- Timesheet hours are whole days, so rules about **part of a day's hours** are not possible. A time of day only works for skipping meetings by when they start.
- **"except" and "unless"** exceptions are not supported yet; TIMEY1 warns you when your words contain one.
- **"Don't log anything" with no dates** is refused, because it would block everything forever.
- A daily minimum is not a rule yet.
- **Rounding for one task or meeting** is not possible: rounding applies to all your time. A meeting's own time comes from how long it runs in your calendar.
- Anything that fits no written form is refused rather than guessed.

#### Language

Rules are written in English. A rule asked for in French gets a French reply saying that rules are in English for now. The rule `Answer me in French` changes the language TIMEY1 replies in, not the language rules are written in.
