---
title: "Klient Survey Answer"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXltKAG"
keywords: "survey answer, question response, rating given, respondent's answer, individual answer, nps score answer, text response answer, picklist answer, feedback answer"
---

# Klient Survey Answer

> The Klient Survey Answer object contains the answer to a specific question within a Klient Survey Response.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXltKAG)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [How Calculated Fields Work](#calc)
- [Related Articles](#related-articles)

# Klient Survey Answer

The Klient Survey Answer object stores the answer a recipient gave to a specific question within a Klient Survey Response.

The API name of this object is `Krow__Survey_Question_Response__c`.

---

# Good to Know

- Each answer is a detail record of two parents: the **Klient Survey Question** it answers and the **Klient Survey Response** it belongs to. It inherits sharing from its parents and is deleted when either parent is deleted. An answer cannot be moved to a different question or response after it is saved.
- The record name (**Survey Question Response ID**) is system-generated in the format SCR-0000.
- Where the answer is stored depends on the question type: CSAT and NPS answers go in **Rating**, Picklist and MultiPicklist answers go in **Picklist Response**, and Emoji and Text answers go in **Text Response**. If a respondent changes an answer, the existing answer record is updated rather than a new one being created — see [How Calculated Fields Work](#calc-where).
- **Promoter**, **Passive** and **Detractor** are calculated automatically from the Rating and the question type. For NPS questions, a Rating of 9 or 10 is a Promoter and 0 to 6 is a Detractor. For CSAT questions, a Rating of 4 or more is a Promoter and 3 or less is a Detractor. Passive is set when the answer is neither, so answers to Text, Picklist and Emoji questions always show Passive = 1 — see [How Calculated Fields Work](#calc-scoring).

---

# Data Model

This object is the detail side of two master-detail relationships: **Klient Survey Question** (`Krow__Survey_Question__c`), through the Survey Question field, and **Klient Survey Response** (`Krow__Survey_Response__c`), through the Survey Response field. On both parent pages the answers appear in the **Survey Question Responses** related list (relationship name `Krow__Survey_Question_Responses__r`). It has no child objects of its own.

Answers can be reported on with the **Surveys with Survey Responses with Survey Question Responses** report type.

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Survey Question Response ID | Auto Number | Unique reference Salesforce gives each answer when it is saved, in the format SCR-0001. It cannot be edited. |
| `Krow__Detractor__c` | Detractor | Formula(Number) | 1 when the answer is a Detractor (an unhappy respondent), else 0; added up in NPS and CSAT reports. A blank Rating counts as 0, so it scores as a Detractor.<br>⚙ **Formula: 1 if Rating is 0-6 on an NPS question or 1-3 on a CSAT question, else 0** |
| `Krow__Passive__c` | Passive | Formula(Number) | 1 when the answer is neither a Promoter nor a Detractor (NPS 7-8), else 0. Text, Picklist and Emoji answers also show 1, so filter on Question Type = NPS.<br>⚙ **Formula: 1 when Promoter and Detractor are both 0, else 0** |
| `Krow__Promoter__c` | Promoter | Formula(Number) | 1 when the answer is a Promoter (a happy respondent), else 0; added up in NPS and CSAT reports. The thresholds stay fixed whatever the Rating Scale.<br>⚙ **Formula: 1 if Rating is 9 or more on an NPS question or 4 or more on a CSAT question, else 0** |
| `Krow__Rating__c` | Rating | Number(18, 0) | The score chosen for an NPS question (0 up to the Rating Scale, 0-10 by default) or a CSAT question (stars, 1 up to the Rating Scale, 1-5 by default). Blank for other question types.<br>⚙ **Filled in by the survey page; drives Promoter, Passive and Detractor** — [How it works](#calc-scoring) |
| `Krow__Text_Response__c` | Text Response | Long Text Area(131072) | The answer to a Text question, or the label of the emoji chosen for an Emoji question (for example "Good" or "Very Bad"). Blank for NPS, CSAT and picklist questions.<br>⚙ **Filled in by the survey page, depending on the question type** — [How it works](#calc-where) |
| `Krow__Picklist_Response__c` | Picklist Response | Long Text Area(32768) | The option chosen for a Picklist question, or the options chosen for a MultiPicklist question, stored as a bracketed list such as ["Option A","Option B"]. Blank for other question types.<br>⚙ **Filled in by the survey page, depending on the question type** — [How it works](#calc-where) |
| **Relationships** |  |  |  |
| `Krow__Survey_Question__c` | Survey Question | Master-Detail(Klient Survey Question) | The question this answer belongs to, set by the survey page. Its Question Type decides which answer field is filled in and whether the answer is scored. Deleting the question deletes its answers. |
| `Krow__Survey_Response__c` | Survey Response | Master-Detail(Klient Survey Response) | The survey response (one respondent’s survey) this answer is part of, set by the survey page. There is one answer per question per response. Deleting the response deletes its answers.<br>⚙ **Answering the same question again updates the existing answer** — [How it works](#calc-where) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique 18-character identifier for this answer record. |
| `IsDeleted` | Deleted | Checkbox | Ticked by Salesforce when the record is in the Recycle Bin. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Currency of the record; only present in orgs with multiple currencies enabled. Not used by Klient PSA for survey answers, which hold no amounts. |
| `CreatedDate` | Created Date | Date/Time | When the answer was first saved. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the answer. For surveys answered through the public survey site this is the site’s guest user. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When the answer was last changed, for example when the respondent changes an answer before submitting. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the answer. |
| `SystemModstamp` | System Modstamp | Date/Time | When Salesforce or a user last changed the record; used by Salesforce for syncing. |
| `LastViewedDate` | Last Viewed Date | Date/Time | When the current user last opened this record. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | When the current user last opened or referenced this record, for example from a related list. |

---

# How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by the survey page or calculated from the answer. Answers are not typed in by users: the survey page creates them as the respondent answers.

### 1. Where each answer is stored

Each survey response holds one answer per question. The survey page saves the answer on submit, on autosave as the respondent answers, and when the respondent clicks an answer directly in the survey email. If the respondent answers the same question again, the existing answer is updated rather than a new one created. Which field holds the answer depends on the question’s Question Type:

| **Question Type** | **Answer stored in** | **What is saved** |
| --- | --- | --- |
| NPS | Rating | A score from 0 up to the question’s Rating Scale (0-10 by default) |
| CSAT | Rating | The number of stars, from 1 up to the Rating Scale (1-5 by default) |
| Picklist | Picklist Response | The option chosen |
| MultiPicklist | Picklist Response | The options chosen, as a bracketed list |
| Emoji | Text Response | The emoji’s label, for example Good or Very Bad |
| Text | Text Response | The text typed |

**Example.** A survey with three questions (NPS, MultiPicklist, Text) is answered by one respondent: the survey response gets **3** answers. The NPS answer has Rating **9**; the MultiPicklist answer has Picklist Response **["Option A","Option B"]**; the Text answer has the comment in Text Response. The respondent then changes the NPS score to 7 before submitting: the same answer is updated to Rating **7** and the response still has **3** answers.

### 2. Promoter, Passive and Detractor

These three formula fields show 1 or 0, so a report can add them up. They read the Rating and the Question Type of the linked Klient Survey Question. Only NPS and CSAT answers are scored; the thresholds are fixed and do not change with the question’s Rating Scale.

| **Question Type** | **Detractor = 1** | **Passive = 1** | **Promoter = 1** |
| --- | --- | --- | --- |
| NPS | Rating 0-6 | Rating 7-8 | Rating 9-10 |
| CSAT | Rating 1-3 | Never | Rating 4 or more |
| Text, Picklist, MultiPicklist, Emoji | Never | Always | Never |

- **Blank Rating counts as 0.** An NPS or CSAT answer with no Rating scores as a Detractor.
- **Passive is "neither".** It is 1 whenever Promoter and Detractor are both 0, which includes every answer to a non-rating question. Filter reports on Question Type = NPS when counting Passives; the standard NPS Survey Response report already does.
- **Small scales.** A CSAT question with a 2- or 3-star scale can never produce a Promoter.

**Example.** NPS answer with Rating 5: Detractor **1**, Passive **0**, Promoter **0**. NPS Rating 8: Passive **1**. NPS Rating 9: Promoter **1**. CSAT Rating 3: Detractor **1**; CSAT Rating 4: Promoter **1**. A Text answer: Detractor **0**, Promoter **0**, Passive **1**.

### 3. Working out an NPS score

For a set of NPS answers, NPS = (total Promoter − total Detractor) ÷ number of answers × 100.

**Example.** 10 NPS answers: 5 Promoters, 3 Passives, 2 Detractors. NPS = (5 − 2) ÷ 10 × 100 = **30**. If one Passive answer (Rating 8) is changed to 9, NPS = (6 − 2) ÷ 10 × 100 = **40**.

---

# Related Articles

[Klient Survey Question](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-survey-question-object-reference&tab=helparticle)
[Klient Survey Response](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-survey-response-object-reference&tab=helparticle)
