---
title: "Klient Survey Question"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXdqKAG"
keywords: "survey question, nps question, csat question, question type, rating scale question, add a question to a survey, question order sequence, required question, questionnaire item, high and low labels"
---

# Klient Survey Question

> The Klient Survey Question object contains the information for a specific question within a related Klient Survey.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXdqKAG)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [How Calculated Fields Work](#calc)
- [Related Articles](#related-articles)

# Klient Survey Question

The Klient Survey Question object holds an individual question that belongs to a Klient Survey, including its type and answer options.

The API name of this object is `Krow__Survey_Question__c`.

---

# Good to Know

- This is a detail record in a master-detail relationship with **Klient Survey** (through the **Survey** field); it inherits sharing and ownership from its parent survey and is deleted with it. A question cannot be moved to a different survey once saved.
- The record name (**Survey Question ID**) is system-generated as an auto-number in the format SQ-000.
- It has 2 related child objects: **Klient Survey Answers** (each answer given to this question, deleted with the question) and **Klient Survey** (a survey can point to one of its questions in the **Question Embedded In Email** field, so that question can be answered directly from the survey email).
- When a question is edited, **Sequence** must be filled in and cannot be 0; otherwise the save is blocked with the message "Question sequence can not be empty or null".
- When you change a question's **Sequence**, the other questions on the same survey are automatically renumbered to make room. Tick **Skip Survey Ques Sequence Auto Reorder** in Klient Configuration to turn this off and manage the order yourself.
- When a question is edited and **Question Rich Text** is empty, it is filled in automatically from **Question Text**.

---

# Data Model

The following objects are related to this object:

| **Related Object** | **API Name** | **Relationship** |
| --- | --- | --- |
| Klient Survey | `Krow__Survey__c` | Parent (master-detail, through the Survey field). The survey shows its questions in the Survey Questions related list. |
| Klient Survey Answers | `Krow__Survey_Question_Response__c` | Child (master-detail, through the Survey Question field). Shown in the Survey Question Responses related list. Answers are deleted with the question. |
| Klient Survey | `Krow__Survey__c` | Child (lookup, through the Question Embedded In Email field). Shown in the Klient Surveys related list. If the question is deleted, the field on the survey is cleared. |

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Survey Question ID | Auto Number | Unique reference number Salesforce gives each survey question when it is saved, in the format SQ-001, SQ-002 and so on. It cannot be edited and does not control the order in which questions appear (that is the Sequence field). |
| `Krow__Question_Text__c` | Question Text | Long Text Area(131072) | Plain-text wording kept from earlier versions of Klient Surveys; the Survey Builder now saves the wording to Question Rich Text, so this is usually blank. Used only as a fallback when Question Rich Text is empty. |
| `Krow__Question_Type__c` | Question Type | Picklist | The kind of answer the respondent gives: CSAT (star rating), NPS (0-to-N score with Low Label and High Label), Emoji (faces), Text (free text), Picklist (one option) or MultiPicklist (several options from Picklist Value). It decides how the question is shown, which fields apply, where the answer is stored on the Klient Survey Answer, and whether it can be embedded in the survey email (CSAT, NPS, Emoji and Picklist only).<br>⚙ **Setting: controls display, the fields used and where the answer is stored** — [How it works](#calc-type) |
| `Krow__Sequence__c` | Sequence | Number(2, 0) | Position of the question in the survey (1 = first); questions are shown in this order. The Survey Builder sets it as you add and drag questions. An edited question cannot have a blank or 0 Sequence. Changing it on the record shifts the other questions of the survey to make room, unless Skip Survey Ques Sequence Auto Reorder is ticked in Klient Configuration. Also identifies the question embedded in the survey email.<br>⚙ **Setting: Sets the order; a change re-numbers the other questions unless the skip setting is ticked** — [How it works](#calc-sequence) |
| `Krow__Category__c` | Category | Picklist | Optional theme picked in the Survey Builder: Quality, Schedule, Budget or Performance. Used to group and report on answers; it does not change how the question works. |
| `Krow__Picklist_Value__c` | Picklist Value | Long Text Area(32768) | Answer options for a Picklist or MultiPicklist question, entered one per line in the Survey Builder (at least two) and stored in a structured format. Edit them in the builder: text in another format stops the options showing. |
| `Krow__Question_Rich_Text__c` | Question Rich Text | Rich Text Area(131072) | The question wording from the Survey Builder’s text editor, shown to respondents on the survey page and in the survey email. If blank, Question Text is shown and copied here the next time the question is edited. |
| `Krow__Rating_Scale__c` | Rating Scale | Number(2, 0) | Top of the scale for rating questions. CSAT and Emoji show 1 up to this number (2-5, default 5); NPS shows 0 up to it (1-10, default 10), so NPS 10 gives 11 choices. Not used for other types. |
| `Krow__High_Label__c` | High Label | Text(255) | Caption at the right-hand (highest) end of an NPS question’s scale. The Survey Builder pre-fills "Extremely likely", which is also shown when the field is blank. NPS questions only. |
| `Krow__Low_Label__c` | Low Label | Text(255) | Caption at the left-hand (0) end of an NPS question’s scale. The Survey Builder pre-fills "Not at all likely", which is also shown when the field is blank. NPS questions only. |
| `Krow__CSAT_Rating_Labels__c` | CSAT Rating Labels | Long Text Area(32768) | Custom captions for each star of a CSAT question, set in the Survey Builder and stored highest rating first, for example "Excellent","Good","OK","Poor","Very Poor". If blank, standard captions are used. CSAT only. |
| **Relationships** |  |  |  |
| `Krow__Survey__c` | Survey | Master-Detail(Klient Survey) | The Klient Survey this question belongs to, set by the Survey Builder; it cannot be changed later. Access follows the survey, deleting the survey deletes its questions, and the survey’s Total Question field counts them. |
| **Configuration & Behavior** |  |  |  |
| `Krow__Required__c` | Required | Checkbox | Tick to make respondents answer this question. Required questions show a red asterisk, and the survey’s Submit button stays disabled until every required question is answered. Unticked by default; set with the Required option in the Survey Builder.<br>⚙ **Setting: Ticked: the survey cannot be submitted until this question is answered** — [How it works](#calc-required) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique 18-character identifier for the question record. Set automatically and cannot be changed. |
| `IsDeleted` | Deleted | Checkbox | Ticked by Salesforce when the record is in the Recycle Bin. Questions removed in the Survey Builder, or deleted with their survey, are deleted this way. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Record currency, present only in orgs with multiple currencies enabled. Survey questions hold no money amounts, so it has no effect. |
| `CreatedDate` | Created Date | Date/Time | Date and time the question was created. Set by Salesforce. Used as the tie-breaker when two questions have the same Sequence. |
| `CreatedById` | Created By ID | Lookup(User) | User who created the question. Set by Salesforce. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time the question was last changed. Set by Salesforce. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last changed the question. Set by Salesforce. |
| `SystemModstamp` | System Modstamp | Date/Time | Date and time the record was last changed by a user or by an automated system process. Set by Salesforce. |
| `LastViewedDate` | Last Viewed Date | Date/Time | Date and time the current user last opened this question record. Set by Salesforce. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | Date and time the current user last opened this record or a record linked to it. Set by Salesforce. |

---

# How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are settings that change how the question behaves on the survey page and in the survey email. Set them in the Survey Builder rather than on the record.

### 1. What Question Type changes

Question Type decides which other fields apply, the range of answers offered, and where the answer is stored on the Klient Survey Answer.

| **Question Type** | **Answers offered** | **Fields used** | **Answer stored in** | **Can be embedded in email** |
| --- | --- | --- | --- | --- |
| CSAT | 1 to Rating Scale stars (2-5, default 5) | Rating Scale, CSAT Rating Labels | Rating | Yes |
| NPS | 0 to Rating Scale (1-10, default 10) | Rating Scale, Low Label, High Label | Rating | Yes |
| Emoji | 1 to Rating Scale faces (2-5, default 5), Very Bad to Very Good | Rating Scale | Text Response (the caption, such as "Very Good") | Yes |
| Picklist | One option | Picklist Value | Picklist Response | Yes |
| MultiPicklist | Several options | Picklist Value | Picklist Response | No |
| Text | Free text | None | Text Response | No |

- **NPS starts at 0.** An NPS scale of 10 gives 11 buttons; CSAT and Emoji start at 1.
- **Blank Rating Scale.** The survey page falls back to 5 for CSAT and 10 for NPS.
- **Picklist Value** is only saved for Picklist and MultiPicklist questions.
- **One-click answers.** When the survey has just the embedded question and the recipient clicks an answer in the email, the response is saved straight away.

**Example.** An NPS question with Rating Scale 10 shows **0, 1, 2 ... 10** (11 choices), with "Not at all likely" at the 0 end and "Extremely likely" at the 10 end unless Low Label and High Label are changed. A CSAT question with Rating Scale 4 and no CSAT Rating Labels shows **4 stars** captioned Very Poor, Poor, Good, Excellent.

**Example.** A CSAT question with Rating Scale 3 and CSAT Rating Labels "Love it","Fine","Not for me": 1 star = **Not for me**, 2 stars = **Fine**, 3 stars = **Love it**. A Picklist question with the lines Yes, No and Not sure saves Picklist Value as [{"optionLabel":"Yes"},{"optionLabel":"No"},{"optionLabel":"Not sure"}].

### 2. How Sequence keeps the order

- **Survey Builder.** Questions are numbered 1, 2, 3 ... as they are added, and re-numbered 1 to N when questions are dragged or deleted. Survey pages list questions by Sequence (blank values first, then by Created Date).
- **Blank or 0 is blocked on edit.** Saving an existing question with a blank or 0 Sequence fails with "Question sequence can not be empty or null". New records are not checked.
- **Changing Sequence on the record.** The other questions of the same survey between the old and new positions move by one: moving a question up pushes them down, moving it down pulls them up.
- **Skip Survey Ques Sequence Auto Reorder** (Klient Configuration). When ticked, only the edited question changes and duplicate numbers are possible.
- **Email question.** When the builder saves a survey with an embedded email question, it finds that question by its Sequence and stores it in the survey’s Question Embedded In Email field.

**Example.** A survey has questions 1-4. Changing question 4 to Sequence **2** moves the old question 2 to **3** and the old question 3 to **4**. Changing question 1 to Sequence **3** instead moves the old question 2 to **1** and the old question 3 to **2**. With Skip Survey Ques Sequence Auto Reorder ticked, the first change leaves two questions at Sequence **2**.

### 3. What Required does

A required question shows a red asterisk next to its number, and the survey’s Submit button stays disabled until every required question has an answer. An answer given by clicking in the survey email already counts; when that is the survey’s only required question, Submit is enabled straight away.

**Example.** A survey has 3 questions and questions 1 and 3 are Required. The respondent answers question 1: Submit stays **disabled**. They answer question 3 and leave question 2 empty: Submit is **enabled**. If question 1 is the embedded email question and the only required one, a respondent who clicked an answer in the email can submit **straight away**.

---

# Related Articles

[Klient Survey](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-survey-object-reference&tab=helparticle)
[Klient Survey Answer](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-survey-answer-object-reference&tab=helparticle)
