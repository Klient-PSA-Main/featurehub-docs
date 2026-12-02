---
title: "💡 Expenses - Description on Expense Lines - Release Notes - 51.12"
type: "Release Notes"
feature: "Expenses"
category: "Time & Expense"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BNqvKAG"
keywords: "expense line description, expense description, add expense, expense CSV import, quoted CSV, RFC 4180, Windows-1252, accented characters, expense REST API, Klient PSA"
---

# 💡 Expenses - Description on Expense Lines - Release Notes - 51.12

> Expense lines now have a Description field, up to 500 characters, on the Add Expense Line form, in the CSV import and in the Expense REST API.

*Release Notes · [Expenses](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BNqvKAG)*

---

Release 51.12 — Update

# Expenses: Description on Expense Lines

Expense lines now have a **Description** field, up to 500 characters, on the **Add Expense Line** form, in the CSV import and in the Expense REST API.

- To import descriptions, add a **Description** column as the last column of your CSV, after **Rate Unit**. Existing 20-column files import unchanged.
- The CSV import now keeps commas inside quoted text, such as "Taxi, airport to hotel", and accented characters from Excel on Windows, such as **Stéphanie**.
- The **Import Expenses** page now shows the file you picked and a spinner while it runs, and a file too large to import gets a clear message instead of an error page.

![Add Expense Line form on an Expense report showing Expense Date, Expense Type Taxi, Expense Amount 86.40 and the new multi-line Description field filled with a taxi journey note](https://klient.com/wp-content/uploads/2026/09/expenses-add-expense-line-description-field-51-12.png) ![Redesigned Import Expenses card with an upload icon, the heading Choose a CSV file to import, a Choose file button showing the selected file expenses-september-2026.csv, and Cancel and Import Expenses buttons in the footer](https://klient.com/wp-content/uploads/2026/09/expenses-import-expenses-page-51-12.png)

*Learn more: [Expense Line](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXIrKAO)*

*Release 51.12 — October 7, 2026*
