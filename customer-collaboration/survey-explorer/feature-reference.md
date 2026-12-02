---
title: "Survey Explorer - Feature Reference"
type: "Feature Reference"
feature: "Survey Explorer"
category: "Customer Collaboration"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGRFKA4"
keywords: "survey explorer, survey reporting, survey results, NPS score, CSAT score, response rate, survey analytics, survey trends, survey breakdown, customer feedback reporting, survey export, Salesforce survey reporting, Klient PSA surveys, emoji satisfaction, picklist responses, verbatim comments"
---

# Survey Explorer - Feature Reference

> Comprehensive reference for every Survey Explorer capability in Klient PSA: the survey list, the shared period and scope filter, the Responses, Insights, Trends and Breakdown tabs, and CSV export.

*Feature Reference · [Survey Explorer](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGRFKA4)*

---

Feature Reference

# Survey Explorer

Comprehensive documentation for all Survey Explorer capabilities organized by category.

Finding a Survey

[1.1 Survey List Panel](#feature-1-1) [1.2 Survey Selection and Summary Strip](#feature-1-2)

Scoping the Window

[2.1 Time Period Filter](#feature-2-1) [2.2 Response Status Filter](#feature-2-2) [2.3 Account and Project Filters](#feature-2-3) [2.4 Shared Scope Across Tabs](#feature-2-4)

Reading Responses

[3.1 Responses Table](#feature-3-1) [3.2 Sorting the Responses Table](#feature-3-2) [3.3 Expanding a Response](#feature-3-3) [3.4 Large-Window Answer Loading](#feature-3-4)

Summarising Answers

[4.1 Response Rate](#feature-4-1) [4.2 NPS Cards](#feature-4-2) [4.3 CSAT Cards](#feature-4-3) [4.4 Emoji Satisfaction](#feature-4-4) [4.5 Picklist and Multi-select Cards](#feature-4-5) [4.6 Text Answer Cards](#feature-4-6) [4.7 Card Type Filter](#feature-4-7)

Tracking Trends

[5.1 Trend Cards per Question](#feature-5-1) [5.2 Time Grain](#feature-5-2) [5.3 Show Measure Filter](#feature-5-3) [5.4 Question Filter](#feature-5-4)

Comparing Groups

[6.1 Grouping Axis](#feature-6-1) [6.2 Per-question NPS and CSAT Columns](#feature-6-2) [6.3 Total Row and Null Groups](#feature-6-3)

Exporting

[7.1 Export from Any Tab](#feature-7-1) [7.2 The Responses Export](#feature-7-2)

---

## 1. Finding a Survey

### 1.1 Survey List Panel

The left-hand panel of the **Klient Survey Explorer** tab lists every survey you can see and narrows that list by name, type, status and order.

#### What it does

Lists the Survey (`Krow__Customer_Survey__c`) records available to you, with a **Search surveys** box and **Type**, **Status** and **Sort by** controls that filter and reorder the list without leaving the page.

#### Who it's for

Project managers, delivery leads, customer success managers and PMO analysts who own more surveys than fit comfortably on one screen.

#### Why use it

Reaching the right survey is a two-second job rather than a scroll through a full object list, and the ordering options surface the surveys that actually carry data.

![The survey list panel of Survey Explorer with the search box, the Type, Status and Sort by pickers and the survey rows.](https://klient.com/wp-content/uploads/2026/11/survey-explorer-survey-list-panel-search-and-filters.png)

#### How to Use It

1. Open the **Klient Survey Explorer** tab from the App Launcher.
2. Type into **Search surveys** to match on survey name or description — the placeholder reads *Search by name or description...*
3. Narrow the list with **Type** — **All Types**, **NPS** or **CSAT**.
4. Narrow it further with **Status** — **All Statuses**, **Active** or **Inactive**.
5. Reorder with **Sort by** — **Name (A-Z)**, **Most responses** or **Recently modified**.
6. Click a survey to load it into the panel on the right.

#### Tips

- Search, **Type**, **Status** and **Sort by** all work on the list already loaded, so switching between them is instant.
- **Most responses** is the fastest way to find the surveys worth analysing — a survey with no responses has nothing for the tabs to summarise.
- The **Status** values here describe the survey itself (**Active** or **Inactive**), not the state of its responses. Response state is filtered separately by **Response status**.

### 1.2 Survey Selection and the Summary Strip

Selecting a survey loads its header, filter bar and a summary strip that states, in plain language, exactly which responses the tabs below are describing.

#### What it does

Loads the selected survey into the right-hand panel and shows a summary strip above the tabs, with tiles for **Responses**, **Completed**, **Sent**, **Draft** and **Response rate**, plus a line stating the date range and any account or project scope in force.

#### Who it's for

Anyone reading or presenting survey numbers who needs to state what those numbers cover before quoting them.

#### Why use it

Every figure on every tab is scoped by the same window. The strip makes that scope explicit, so a number pasted into a status report can be captioned accurately.

#### How to Use It

1. Click a survey in the list panel. The right-hand panel loads its header, filter bar and summary strip.
2. Read the summary line for the response count and date range now in force.
3. Check the account and project scope appended to that line when either filter is set to something other than **All accounts** or **All projects**.
4. Read the **Responses**, **Completed**, **Sent** and **Draft** tiles for the shape of the window, and **Response rate** for the completion rate over it.
5. Move to the **Responses**, **Insights**, **Trends** or **Breakdown** tab.

#### Tips

- Selecting a different survey resets the card type filter, the account and project scope and the table sort — the incoming survey may have entirely different question types and groups, and a filter carried over from the last survey could hide the only content the new one has.
- The header, filter bar and summary strip sit above the tab set deliberately: switching tabs never changes the window, so two tabs can always be read against each other.

## 2. Scoping the Window

### 2.1 Time Period Filter

The **Time period** control sets the date window that every tab and every export describes.

#### What it does

Offers seven windows — **This Week**, **Last Week**, **Last Month**, **Last 3 Months**, **Last Year**, **Custom Range** and **All Time** — filtering responses on the date the response was created, which is the date it was sent.

#### Who it's for

Project managers reporting on a delivery phase, account teams reviewing a quarter, and executives comparing a period against the one before it.

#### Why use it

Feedback ages. A window keeps the analysis on the period being discussed instead of blending years of sentiment into one figure.

#### How to Use It

1. Open the **Time period** picklist in the filter bar.
2. Choose one of the fixed windows, or choose **Custom Range**.
3. For **Custom Range**, set the **From** and **To** dates that appear beside it. The hint below them reads *Both dates are included in the range.*
4. Read the summary strip to confirm the dates now in force.

#### Tips

- The **Response rate** tile compares the current window against the window of equal length immediately before it. That comparison is skipped for **All Time**, and for a **Custom Range** left open at one end — there is no equal-length period to compare against.
- A **Custom Range** can be left open at one end. Setting only **From** reports everything since that date; setting only **To** reports everything up to it.
- Widen the period when the **Trends** tab has only a single point to draw — one bucket is not a trend, and the tab says so.

### 2.2 Response Status Filter

The **Response status** control restricts the window to responses in one state.

#### What it does

Filters the window to **All Statuses**, **Completed**, **Sent** or **Draft**. A Survey Response (`Krow__Survey_Response__c`) is created as **Sent** and the same record is flipped to **Completed** when the respondent submits, so the three states partition the population without double-counting anyone.

#### Who it's for

Analysts who want scores drawn only from finished submissions, and delivery teams chasing the responses that were sent but never came back.

#### Why use it

Unfinished feedback and final feedback are different things. Separating them keeps a partly-completed draft from being quoted as a settled opinion.

#### How to Use It

1. Open **Response status** in the filter bar.
2. Choose **Completed** to read only finished submissions, **Sent** to see what is still outstanding, or **Draft** for partly-answered responses.
3. Return to **All Statuses** to restore the full window.

#### Tips

- The **Response rate** tile deliberately ignores this filter. While a status filter is active the tile carries the note *across all statuses*, so you know why the number did not move — see 4.1.
- The **Account** and **Project** option lists are rebuilt from the responses that survive this filter, so switching status can change which accounts and projects are on offer.

### 2.3 Account and Project Filters

The **Account** and **Project** controls narrow the window to one customer or one engagement, with option lists built from the responses actually in the window.

#### What it does

Adds a single-select **Account** and **Project** picklist, each defaulting to **All accounts** and **All projects**. Options are derived from the responses inside the current period and status — never from every Account or Project (`Krow__Project__c`) in the org — and each option carries the number of responses behind it, for example *Acme Corp (37)*.

#### Who it's for

Account managers reviewing one customer, project managers reviewing one engagement, and anyone preparing a customer-specific readout.

#### Why use it

One survey often spans many customers. Scoping to one account turns a portfolio-wide average into a number that customer would recognise.

#### How to Use It

1. Open **Account** and pick a customer. Each entry shows its response count in brackets.
2. Open **Project** — the list has narrowed to the projects belonging to the account you chose.
3. Choose **No account** or **No project**, listed last and carrying their own counts, to isolate responses that were never linked to one.
4. Return either control to **All accounts** or **All projects** to widen the scope again.

#### Tips

- Because the counts come from the responses in the current window, an account with no responses in that period simply is not offered. Widen the **Time period** to bring it back.
- Picking a project first pre-selects its account, so the two controls never contradict each other.
- If a change to the period or status leaves your selection with no responses behind it, the filter resets itself to All and says so in an inline note — *Filter reset to All: Acme Corp has no responses in this period.* It never drops a selection silently, and never leaves you reading a window you did not choose.
- Side-by-side comparison of several accounts is the **Breakdown** tab's job — these controls are deliberately single-select.
- Responses are matched on the account recorded on the response itself, not on the account behind its project.

### 2.4 Shared Scope Across Tabs

One filter bar drives the **Responses**, **Insights**, **Trends** and **Breakdown** tabs and every export, so all four always describe the same set of responses.

#### What it does

Keeps the survey header, the filter bar and the summary strip above the tab set. Changing any filter reloads every tab together; switching tabs never changes the window.

#### Who it's for

Anyone who moves between the raw responses and the summaries while building a readout, and anyone who has to defend the numbers afterwards.

#### Why use it

An average computed over a different range than the table beneath it is actively misleading. A single shared window makes that mismatch impossible.

#### How to Use It

1. Set the window once using **Time period**, **Response status**, **Account** and **Project**.
2. Move freely between **Responses**, **Insights**, **Trends** and **Breakdown** — the window follows you.
3. Use **Export** on any tab to take that same window away as a file.

#### Tips

- Because every tab shares the scope, a score on **Insights** and a group row on **Breakdown** can be quoted in the same sentence without a caveat.
- The one deliberate exception is the **Response rate**, which ignores the status filter — and only that filter — for the reason given in 4.1.

## 3. Reading Responses

### 3.1 Responses Table

The **Responses** tab lists the individual Survey Response records inside the window, one row each, across eight columns.

#### What it does

Shows every response in the window with the columns **Response**, **Status**, **Contact**, **Account**, **Project**, **Sent**, **Answered** and **Answers**, newest first. A leftmost control with the assistive label **Expand** opens each row.

#### Who it's for

Delivery teams following up on individual feedback, and anyone who needs to get from a summary figure back to the person who gave it.

#### Why use it

Summaries tell you a score moved; the table tells you who moved it. Every insight on the other tabs is traceable back to a named response here.

#### How to Use It

1. Open the **Responses** tab after selecting a survey.
2. Read across the row: **Response** names the record, **Status** shows whether it is **Completed**, **Sent** or **Draft**, and **Contact**, **Account** and **Project** place it.
3. Use **Sent** for the date the response went out and **Answered** for the date it came back.
4. Check **Answers** for how many questions that respondent actually answered.
5. Click the response name to open the Survey Response record.

#### Tips

- **Sent** is the date the response record was created. A Survey Response is created at send time, so its creation date is its send date.
- The **Contact** cell falls back to the respondent's email address when no contact is linked; **Account** and **Project** show a dash for responses that were never linked to one.
- Very large windows list the most recent responses only. When that happens the table says how many of the total it is showing and invites you to narrow the **Time period**. The tiles in the summary strip always describe the full window regardless.

### 3.2 Sorting the Responses Table

Every data column header is a sort control, reordering the rows already on screen without reloading them.

#### What it does

Sorts the table on **Response**, **Status**, **Contact**, **Account**, **Project**, **Sent**, **Answered** or **Answers**, ascending or descending, entirely on the rows already loaded. The two date columns sort on true chronology rather than on the formatted text, blank cells always sink to the bottom, and no column is sorted when the tab first loads.

#### Who it's for

Anyone scanning a long response list for the oldest outstanding invitation, the busiest account or the most thoroughly answered submission.

#### Why use it

Reordering is instant because nothing is re-fetched, and the rules behind it are the ones that make a sorted list trustworthy.

#### How to Use It

1. Click any data column header on the **Responses** tab to sort by it.
2. Click the same header again to reverse the direction.
3. Click a different header to sort by that column instead.

#### Tips

- **Sent** and **Answered** sort on the underlying date, not on the displayed text — so dates fall in true chronological order regardless of how your locale formats them.
- Rows with an empty cell sink to the bottom in both directions. Sorting **Answered** ascending gives you the earliest replies, not a block of responses that never came back.
- Nothing is sorted on load. Rows arrive newest-first, an order no single column reproduces, so the table shows no sort indicator until you pick one.
- The **Expand** control at the start of each row is not a sortable column.
- Sorting resets when you select a different survey.
- On a window large enough to be capped, the sort applies to the rows on screen rather than to the whole window. The table states this, so a sort is never mistaken for a complete ranking.

### 3.3 Expanding a Response to See Its Answers

Each row expands in place to show every answer that respondent gave, question by question.

#### What it does

Opens an inline panel beneath the row listing each question and the answer given to it, including the questions the respondent skipped.

#### Who it's for

Account managers preparing for a customer conversation, and support or delivery staff investigating a specific piece of feedback.

#### Why use it

Reading one respondent's answers together gives them context that a per-question summary cannot — a low score next to the comment explaining it.

#### How to Use It

1. Click the **Expand** control at the start of any row on the **Responses** tab.
2. Read the question-and-answer list that opens beneath the row.
3. Click again to collapse the row.

#### Tips

- Questions the respondent skipped are shown with a no-answer marker rather than omitted, so the expanded view reconciles with the **Answers** count on the row.
- Several rows can be expanded at once for a side-by-side read.

### 3.4 Large-Window Answer Loading

On windows holding a very large number of answers, answers arrive when you expand a row rather than all at once, and a notice explains it.

#### What it does

When the selected window contains more than 10,000 answers, the table loads its rows without their answers and fetches each response's answers at the moment you expand it. A notice above the table says so.

#### Who it's for

Customers running long surveys, high-volume surveys, or wide windows over both.

#### Why use it

The table stays fast on the largest surveys, and you still get every answer — one row at a time, on demand.

#### How to Use It

1. Select a wide window on a large survey and open the **Responses** tab.
2. Read the notice: *This selection contains more than 10,000 answers. To keep the page responsive, answers load when you expand a response.*
3. Expand any row — its answers load at that moment and then behave exactly as usual.
4. Narrow the **Time period**, or scope with **Account** or **Project**, to bring the window back under the threshold and restore up-front loading.

#### Tips

- Only the **Responses** table changes behaviour. The **Insights**, **Trends** and **Breakdown** tabs and the exports are unaffected.
- The notice says "more than 10,000" rather than an exact number on purpose — the count stops as soon as the threshold is passed, so an exact total would be a guess.

## 4. Summarising Answers (Insights tab)

### 4.1 Response Rate

The **Response rate** tile reports how many of the survey invitations in the window came back completed.

#### What it does

Divides **Completed** responses by **Completed** plus **Sent** plus **Draft** — every response record in the window — and shows the result as a percentage, with movement against the equivalent preceding window.

#### Who it's for

Programme leads and customer success managers tracking whether the survey programme itself is working, ahead of any question about what the answers say.

#### Why use it

A score drawn from a small fraction of the people asked carries different weight from one drawn from most of them. The rate is the context every other number on the page needs.

![The Survey Explorer summary strip with Responses, Completed, Sent and Draft counts and the response rate across all statuses.](https://klient.com/wp-content/uploads/2026/11/survey-explorer-response-rate-tile-summary-strip.png)

#### How to Use It

1. Select a survey and set the window with **Time period**, **Account** and **Project**.
2. Read the **Response rate** tile in the summary strip.
3. Read the movement beneath it — it compares against the window of the same length immediately before this one, and reads **No change** when the two match.

#### Tips

- **The rate is always computed across every status, whatever the Response status filter is set to.** A rate over a status-filtered set is meaningless — filtered to **Completed** it would always read 100%. While a status filter is active, the note *across all statuses* appears beside the tile so the unchanged number is never a mystery.
- **A window in which nothing was sent shows an em dash, not 0%.** No invitations went out, so there is no rate to report; 0% would read as "nobody responded" when the truth is "nothing went out".
- The rate *does* take the **Account** and **Project** scope, so it always describes the same population as the tabs beneath it.
- The rate is counted across the whole window, not from the rows in the table — so it stays correct even when the table is showing only the most recent responses.
- The movement figure is computed from the unrounded rates and rounded once, so a fraction of a point can never be inflated into a whole one.

### 4.2 NPS Cards

One card per NPS question, scoring promoters against detractors over the answers in the window.

#### What it does

Draws a card for every NPS question on the survey, showing its Net Promoter Score, the promoter / passive / detractor split as a stacked bar, the **Average rating** and the full question text.

#### Who it's for

Executives and account leads who report loyalty as a single headline figure and need the distribution behind it.

#### Why use it

The score and the split sit together, so a flat score driven by an even promoter-detractor rise is visibly different from a genuinely neutral one.

#### How to Use It

1. Open the **Insights** tab for a survey that has NPS questions.
2. Read each card's score, then its promoter, passive and detractor bands.
3. Read the question text on the card to know exactly what was asked.

#### Tips

- Cards are drawn from the survey's questions, not from its answers — so a question nobody answered in the window still gets a card honestly reporting nothing, rather than disappearing.
- A blank rating is skipped, never counted as zero. Averaging blanks as zero would drag a score down and misreport a question people simply left alone.
- Because 0 is a legitimate NPS answer, an unscored question shows an em dash rather than 0 — the two are genuinely different and stay distinguishable.
- The score is calculated from the unrounded promoter and detractor shares and rounded once, so one promoter, one passive and one detractor nets to exactly 0.

### 4.3 CSAT Cards

One card per CSAT question, reporting the mean satisfaction score on that question's own rating scale.

#### What it does

Draws a card for every CSAT question, showing its **Average score**, the distribution across the rating values, how many people answered, and the full question text.

#### Who it's for

Delivery managers and service owners tracking satisfaction at the level of a specific experience rather than overall loyalty.

#### Why use it

Each question is reported on the scale it was actually asked on, so a three-point question is never silently stretched onto a five-point axis.

#### How to Use It

1. Open the **Insights** tab for a survey that has CSAT questions.
2. Read the **Average score** on each card and the distribution beneath it.
3. Check the answered count before quoting a mean from a small number of ratings.

#### Tips

- Like NPS, blank ratings are skipped rather than averaged as zero, and a question with no ratings at all reports an em dash instead of 0.
- A survey can mix rating scales across its CSAT questions. Each card keeps its own, so the numbers are only ever compared like with like.

### 4.4 Emoji Satisfaction

A distribution of the faces respondents chose on Emoji questions — reported as a spread, never as a score.

#### What it does

Draws a card per Emoji question, badged with the size of its face scale (for example **Emoji · 5 faces**), leading with the **Most chosen** face — its glyph, its label and its share **of respondents** — then one bar per face from worst to best. Every face on the question's scale is drawn even when nobody chose it.

#### Who it's for

Teams running lightweight pulse questions where a face is easier to answer than a number.

#### Why use it

It reports exactly what respondents were shown. A face is a choice, not a measurement, so the card reports where people landed rather than inventing an average from it.

#### How to Use It

1. Open the **Insights** tab for a survey with Emoji questions.
2. Read the **Most chosen** face for the most common reaction and its share of respondents.
3. Read the bars beneath, ordered worst to best, for the full spread.

#### Tips

- **The card never produces a score.** Respondents were shown faces, not numbers; averaging them would report a figure nobody was ever offered.
- Faces at zero are still drawn, so an unused end of the scale is visible rather than absent.
- If a question's face scale was changed after answers were collected, answers on the old faces are kept in a separate marked group rather than dropped, so the bars still reconcile with the answer count.
- A question with no answers yet reads **No answers yet** in place of the leading face, and blank answers are counted as skipped rather than folded into the distribution.

### 4.5 Picklist and Multi-select Cards

Option-choice questions reported as a share of respondents per option, with no score attached.

#### What it does

Draws a card per option-choice question, badged **Picklist** or **Multi-select**, leading with the **Most chosen** option and then one bar per option showing its share **of respondents**.

#### Who it's for

Teams whose surveys are built on choices rather than ratings — the most common shape of question in real Klient surveys.

#### Why use it

Choice questions finally get a first-class summary, reported in the only terms that are honest for them.

#### How to Use It

1. Open the **Insights** tab for a survey with option-choice questions.
2. Read the **Most chosen** option at the top of each card.
3. Read the bars beneath for each option's share of respondents.
4. On a **Multi-select** card, read the note stating how many selections came from how many respondents — for example *84 selections from 40 respondents — options can total over 100%*.

#### Tips

- **These cards never carry a score.** The options are nominal — "Finance" is not more or less than "Engineering" — so there is no average, no percentage-of-maximum and no red-amber-green grading. Colouring them would invent a ranking the data does not carry.
- **The percentage base is respondents, not selections.** Because a respondent can pick several options, the shares can add up to more than 100%. The card states this rather than hiding it — dividing by selections would make the bars total a tidy 100% while understating how many people chose each option.
- An answer whose option is no longer configured on the question is shown and marked rather than dropped, so the bars keep reconciling with the answer count.
- Blank answers are classified as skipped, so the card can report an honest skipped count.

### 4.6 Text Answer Cards

Free-text questions reported by answer rate, then quoted verbatim with attribution.

#### What it does

Draws a card per Text question leading with the answer rate — the one thing genuinely measurable about free text — then lists the answers people wrote, each with the respondent's name, account, date and status.

#### Who it's for

Account teams and delivery leads who need the words behind a score, and anyone preparing quotes for a customer review.

#### Why use it

Written comments are usually the most actionable part of a survey and the hardest part to reach. Here they are on the page, attributed and ready to act on.

#### How to Use It

1. Open the **Insights** tab for a survey with Text questions.
2. Read the answer rate at the top of the card, and the average length of the answers written.
3. Read the quoted answers, each showing who wrote it, for which account, and when.
4. Click **Show all** on the card to reveal the collapsed answers, and **Show fewer** to close them again.

#### Tips

- **There is no score, no chart and no sentiment.** Free text has no scale and no option set — there is nothing to average and nothing to bucket.
- **Blank, empty and whitespace-only answers are counted as skipped, not as short answers.** In real survey data most text rows are blank; folding them in would turn a question most people skip into one that looks universally answered. A comment of three spaces is not feedback.
- A question with no answer rows at all shows an em dash rather than 0%. Asked-and-universally-skipped is a real 0%, and the two must stay distinguishable.
- **Average length is measured over the people who wrote something**, not over everyone asked — otherwise it would be a statement about the skip rate wearing the costume of a statement about how much people write.
- An anonymous survey link legitimately has no contact, so the card shows **Anonymous** rather than a blank byline, and a quote from a **Draft** response is badged so unfinished feedback is not read as final.
- Very long comments are clipped in the quote and labelled with the full character count. The clipped part is still counted in every statistic — only the display is shortened, so the average length never shrinks because of it.
- When more comments exist than the card can carry, it says so separately from the collapsed ones and suggests narrowing the time period — so the card never implies the rest is one click away when it is not.

### 4.7 Card Type Filter

A row of pills labelled **Show**, above the card stack, chooses which question types are on screen.

#### What it does

Offers five toggles — **NPS**, **CSAT**, **Emoji**, **Picklist & Multi-select** and **Text** — all on by default, showing and hiding whole card types instantly.

#### Who it's for

Anyone reviewing a long survey who wants only the ratings, or only the written comments, on screen at a time.

#### Why use it

It shortens a long tab to the part you are reading, and doubles as a legend — each type keeps its own colour, matching the cards below.

#### How to Use It

1. Open the **Insights** tab. The **Show** pill row sits above the cards.
2. Click a pill to hide that type; click it again to bring it back.
3. If you switch every type off, click **Show all cards** to restore them.

#### Tips

- **The filter is display-only.** Hiding a type never re-reads the data, so the cards left on screen keep exactly the numbers they already had — and bringing a type back is instant.
- Only the types the survey actually contains are offered, and the row hides itself entirely when fewer than two types are available — a lone toggle whose only other position is "show nothing" is a way to break the view, not to filter it.
- "Every type switched off" and "this survey has no supported questions" are different messages. The first offers **Show all cards**; telling you a survey has nothing to summarise when you just switched the pills off would be untrue.
- The filter resets to all-on when you select a different survey, so it can never hide the only type the next survey has.

## 5. Tracking Trends

### 5.1 Trend Cards per Question

The **Trends** tab, headed **Trends over time**, plots the window chronologically — response rate first, then one card for each NPS and each CSAT question.

#### What it does

Draws a line chart per measure: **Response rate**, then one card per NPS question and one per CSAT question in survey order, each titled with its question and badged with its measure. Cards of the same type share an axis; each CSAT card keeps that question's own rating scale.

#### Who it's for

Executives and delivery leads watching whether satisfaction is moving, and in which direction, on each specific question.

#### Why use it

A survey that asks two loyalty questions gets two answers. Pooling them into one line reports a blend that answers neither — real data has shown two questions on the same account scoring dozens of points apart.

#### How to Use It

1. Open the **Trends** tab after selecting a survey.
2. Read the **Response rate** card first for the volume behind everything below it.
3. Read each question card, using its title to know which question the line describes.
4. Hover a point to read its exact value and full date.

#### Tips

- Cards of one measure share an axis domain, so reading two NPS questions side by side stays a fair comparison.
- **Each CSAT card uses its own rating scale.** A single shared axis would have to take the widest scale on the survey, stretching a three-point question's line into the top half of a five-point axis and making a good score look mediocre.
- A period with no responses breaks the solid line rather than dropping it to zero — an unanswered week is not 0% and not an NPS of 0, and drawing through it would invent data. A faint dashed bridge spans the gap so the eye can still follow the line while the gap still reads as "no data here".
- Axis labels on a week view drop the year to stay readable, but the hover readout, the subtitle, the table and the export all keep the full date, where two same-day labels a year apart would be genuinely ambiguous.

### 5.2 Time Grain

The **By** control chooses whether each point on the trend lines represents a week, a month, a quarter or a year.

#### What it does

Buckets the window by **Week**, **Month**, **Quarter** or **Year**. Left unset, the grain is chosen to suit the length of the window.

#### Who it's for

Anyone matching the chart to their reporting rhythm — a weekly delivery stand-up or a quarterly business review.

#### Why use it

The right grain is the difference between a readable trend and noise. A weekly view of two years is unreadable; a yearly view of one quarter has nothing to say.

#### How to Use It

1. Open the **Trends** tab.
2. In the **By** control, choose **Week**, **Month**, **Quarter** or **Year**.
3. Widen the **Time period** if the chart has too few points to show a direction.

#### Tips

- A finer grain over a low-volume survey produces many empty periods. If the line is mostly gaps, step up to **Month** or **Quarter**.
- A window that yields only a single point cannot show a trend; the tab suggests widening the period rather than drawing a lone dot as if it were a direction.

### 5.3 Show Measure Filter

The **Show** control on the **Trends** tab chooses which measures are charted.

#### What it does

Toggles **Response rate**, **NPS** and **CSAT** on and off, all on by default. Fewer visible measures get more width, so a single chart fills the tab.

#### Who it's for

Anyone presenting one measure at a time, or comparing just two of the three.

#### Why use it

A single line at full width is far easier to read from across a meeting room than three small charts side by side.

#### How to Use It

1. Open the **Trends** tab.
2. Click **Response rate**, **NPS** or **CSAT** in the **Show** row to hide that measure.
3. Click it again to bring it back, or use **Show all measures** to restore every measure.

#### Tips

- The control hides itself on a survey where only the response rate can be charted — there would be nothing to choose between.
- **Response rate**, **NPS** and **CSAT** are deliberately never drawn on one shared axis. They run on genuinely different scales, and forcing them together would make a change in one look like a change in another.

### 5.4 Question Filter

The **Questions** control offers a pill per question, choosing which questions get a trend card.

#### What it does

Lists every chartable question as a coloured pill under **Questions**, opening on the first eight and summarising the selection as *8 of 50 questions* — or *All 6 questions* when everything is charted — with **Show all** and **Reset** beside it.

#### Who it's for

Anyone working with a long survey who wants two or three questions charted side by side rather than fifty.

#### Why use it

Every question on the survey is one click from being charted — on a long survey, the ninth question onward is reachable rather than out of reach.

#### How to Use It

1. Open the **Trends** tab on a survey with several rating questions.
2. Click a pill under **Questions** to hide that question's card, or to bring a hidden one back.
3. Click **Show all** to chart every question at once.
4. Click **Reset** to return to the opening set.

#### Tips

- Each pill carries the colour of its card, so the row doubles as a legend for the charts below.
- Hovering a card title shows the full question text where the title has been shortened to fit.
- Opening on the first eight keeps a long survey readable on arrival; the summary beside the pills tells you how many more are waiting.

## 6. Comparing Groups (Breakdown tab)

### 6.1 Grouping Axis

The **Breakdown** tab rolls the same window up by account, by project or by project owner, retitling itself to match.

#### What it does

The **Group results by** control offers **Account**, **Project** and **Project owner**, and the card retitles itself **Results by account**, **Results by project** or **Results by project owner**. Each group gets a row with **Group**, **Responses**, **Completed** and **Response rate**, plus a score column per rating question. Columns sort on click.

#### Who it's for

Portfolio and practice leaders comparing customers, engagements or delivery owners against each other.

#### Why use it

Where the **Account** and **Project** filters answer "how is this account doing", the **Breakdown** tab answers "which accounts are doing worst" — in one table, without switching scope repeatedly.

![The Breakdown tab of Survey Explorer grouped by account, showing responses, completed, response rate and per-question NPS and CSAT columns.](https://klient.com/wp-content/uploads/2026/11/survey-explorer-breakdown-tab-results-by-account.png)

#### How to Use It

1. Open the **Breakdown** tab after selecting a survey.
2. In **Group results by**, choose **Account**, **Project** or **Project owner**.
3. Read **Responses**, **Completed** and **Response rate** for each group.
4. Click a column header to sort the table by that column.

#### Tips

- Sorting by **Response rate** surfaces the accounts that are not answering, which is often a more useful signal than the scores themselves.
- Always read a group's score next to its **Responses** count. A score from two responses is not comparable with one from two hundred.
- Column sorting is instant — it reorders the rows already on screen rather than reloading the tab.

### 6.2 Per-question NPS and CSAT Columns

Rating questions become score columns in the breakdown table — pooled when the survey asks one, one column each when it asks several.

#### What it does

Adds a score column per rating measure. A survey with a single NPS or CSAT question keeps one column headed **NPS** or **CSAT**; a survey with several gives each question its own column headed compactly by its sequence number — **NPS Q3**, **CSAT Q7** — with the full question text shown on hover.

#### Who it's for

Anyone comparing groups on a survey that asks more than one loyalty or satisfaction question.

#### Why use it

Two questions get two answers. In real data, one account has scored dozens of points apart on two NPS questions in the same survey — a single blended column would have reported neither honestly.

#### How to Use It

1. Open the **Breakdown** tab on a survey with rating questions.
2. Read across each group's row to compare its score on each question.
3. Hover a compact column header such as **NPS Q3** to read the full question text.
4. Click a score column header to rank the groups on that question.

#### Tips

- Score columns appear only when the survey actually has questions of that type, so the table never carries an empty column.
- **A per-question CSAT column keeps that question's own rating scale.** Only a pooled column rescales, and it does so precisely because a pooled figure really does mix questions asked on different scales — that column is headed **CSAT (≈ /5)** so the rescaling is never hidden.
- Compact headers keep the table narrow where full question text would push the score columns off screen — the hover text is always the complete question.

### 6.3 The Total Row and the Null Groups

An **All responses** row closes the table, and responses with no account, project or owner get a group of their own.

#### What it does

Adds a final **All responses** row carrying the survey-wide figures for the same window, and gives responses with no value on the grouping axis their own row — **No account**, **No project** or **No project owner**.

#### Who it's for

Anyone judging whether a group is above or below the overall picture, and data owners looking for responses that were never linked to a record.

#### Why use it

The total row is the baseline every group row is read against, and the null groups keep the table reconciling with the response count in the summary strip.

#### How to Use It

1. Open the **Breakdown** tab and read the **All responses** row at the foot of the table.
2. Compare each group's **Response rate** and scores against it.
3. Look for a **No account**, **No project** or **No project owner** row — it shows how many responses in the window carry no link on that axis.

#### Tips

- The **All responses** row describes the same window as the group rows above it, so a group can be compared against it directly.
- A large null group usually means invitations are going out without an account or project attached. Isolate them by choosing **No account** or **No project** in the filter bar to see exactly which responses they are.
- Null groups are shown rather than dropped, so the group rows always add up to the total.

## 7. Exporting

### 7.1 Export from Any Tab

One button in the panel header downloads whatever the active tab is showing, over the window in force.

#### What it does

Renames itself to match the active tab — **Export responses**, **Export insights**, **Export trends** or **Export breakdown** — and downloads a comma-separated file of exactly what that tab describes, for the same period, status, account and project.

#### Who it's for

Anyone building a deck, a customer report or a spreadsheet analysis from survey data.

#### Why use it

What you see is what you get. The export is scoped by the same filters as the screen, so a file can never contain more, or less, than the tab it came from.

#### How to Use It

1. Set the window with **Time period**, **Response status**, **Account** and **Project**.
2. Open the tab you want to export.
3. Click the export button in the panel header — its label names the tab it will export, and its tooltip reads *Download a CSV of what this tab shows for the selected period*.
4. For a large responses export, watch the progress count and click **Cancel** to stop it.

#### Tips

- Files are named after the survey, the tab and the date range, so a folder of exports stays self-describing.
- Exporting a tab with nothing on it reports: *Nothing to export yet — this tab has no data for the selected period.* Widen the window and try again.
- Where a tab's figures were capped, the file ends with a row saying so — an export never looks complete when it is not.
- An answer that starts with a symbol a spreadsheet would read as a formula is exported so that it stays text, so pasted survey answers cannot execute when the file is opened.
- Spreadsheet applications typically clip any single cell when opening a comma-separated file. The file itself always contains the complete answer, even when the application shortens what it displays.

### 7.2 The Responses Export

**Export responses** produces one row per response, with a column for each question headed by the full question text.

#### What it does

Writes one row per Survey Response with fixed columns — **Response**, **Status**, **Contact**, **Email**, **Account**, **Project**, **Project owner**, **Link type**, **Views**, **Created**, **Answered** and **Answered count** — then one column per question in survey order, each headed with the full question text.

#### Who it's for

Analysts who want the raw response set in a spreadsheet, and anyone who has been trying to get question text into a report.

#### Why use it

The columns are headed with the question people were actually asked, so a spreadsheet reads as a survey rather than as a list of record identifiers.

#### How to Use It

1. Set the window, then open the **Responses** tab.
2. Click **Export responses**.
3. Watch the progress count while the file is built, and click **Cancel** to stop it if the window is larger than you meant.
4. Open the downloaded file — one row per response, question columns to the right of the fixed columns.

#### Tips

- The export is built independently of the table on screen, so it covers the whole window even when the table itself is showing only the most recent responses.
- Written answers are exported in full, without the display clipping the **Insights** cards apply.
- Multi-select answers arrive as their labels joined together in one cell, and ratings as the bare number, so the columns stay usable in a pivot.
- The export can never show more than the tab does — the same record access applies to both.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Survey List Panel | Finding a Survey | Find the right survey by name, type, status or response volume |
| 1.2 | Survey Selection and the Summary Strip | Finding a Survey | Load a survey and see exactly which responses the tabs describe |
| 2.1 | Time Period Filter | Scoping the Window | Restrict every tab to a fixed or custom date range |
| 2.2 | Response Status Filter | Scoping the Window | Separate completed submissions from sent and draft responses |
| 2.3 | Account and Project Filters | Scoping the Window | Narrow the window to one customer or one engagement |
| 2.4 | Shared Scope Across Tabs | Scoping the Window | Keep every tab and export describing the same population |
| 3.1 | Responses Table | Reading Responses | See individual responses with contact, account, project and dates |
| 3.2 | Sorting the Responses Table | Reading Responses | Reorder responses instantly by any data column |
| 3.3 | Expanding a Response | Reading Responses | Read one respondent's answers together, in context |
| 3.4 | Large-Window Answer Loading | Reading Responses | Keep very large surveys responsive by loading answers on expand |
| 4.1 | Response Rate | Summarising Answers | Measure how many invitations came back completed |
| 4.2 | NPS Cards | Summarising Answers | Report loyalty per question with its promoter-detractor split |
| 4.3 | CSAT Cards | Summarising Answers | Report satisfaction per question on that question's own scale |
| 4.4 | Emoji Satisfaction | Summarising Answers | Show where respondents landed on a face scale, without a score |
| 4.5 | Picklist and Multi-select Cards | Summarising Answers | Summarise option-choice questions as shares of respondents |
| 4.6 | Text Answer Cards | Summarising Answers | Read written feedback verbatim, with attribution and answer rate |
| 4.7 | Card Type Filter | Summarising Answers | Show only the question types you are reviewing |
| 5.1 | Trend Cards per Question | Tracking Trends | Watch each rating question move over time on its own chart |
| 5.2 | Time Grain | Tracking Trends | Bucket the trend by week, month, quarter or year |
| 5.3 | Show Measure Filter | Tracking Trends | Chart one measure at full width instead of three side by side |
| 5.4 | Question Filter | Tracking Trends | Choose which questions get a trend card on a long survey |
| 6.1 | Grouping Axis | Comparing Groups | Roll results up by account, project or project owner |
| 6.2 | Per-question NPS and CSAT Columns | Comparing Groups | Compare groups question by question rather than on a blend |
| 6.3 | The Total Row and the Null Groups | Comparing Groups | Read each group against the overall figure and find unlinked responses |
| 7.1 | Export from Any Tab | Exporting | Download exactly what the active tab shows, for the same window |
| 7.2 | The Responses Export | Exporting | Get one row per response with a column per question, headed by its text |

**Total Features: 26**
