---
title: "Project Analytics Component - Feature Reference"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WVlKAM"
keywords: "project analytics fields, progress ring color meaning, over budget red indicator, margin calculation, hours completion percent, custom field mapping analytics, multi currency project, refresh analytics, flexipage component, project metric definitions, what does blue ring mean, green ring percent complete"
---

# Project Analytics Component - Feature Reference

> Comprehensive documentation for all Project Analytics capabilities organized by category.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WVlKAM)*

---

# Project Analytics - Feature Reference

Comprehensive documentation for all Project Analytics capabilities organized by category.

## Table of Contents

### Visual Indicators

- [1. % Complete Progress Ring](#completion-ring)
- [2. % Logged to Estimated Hours Ring](#hours-ring)
- [3. Actual vs Budgeted Progress Bar](#financial-bar)
- [4. Over-Budget Indicator](#over-budget)
- [5. Status Color Coding](#status-colors)

### Information Panels

- [6. Project Info Box](#project-info)
- [7. Project Hours Box](#project-hours)
- [8. Margin Rate Display](#margin-rate)

### Configuration & Behavior

- [9. Size Variants](#size-variants)
- [10. Hours Completion Calculation](#hours-calculation)
- [11. Custom Field Mapping](#custom-fields)
- [12. Multi-Currency Support](#multi-currency)
- [13. Real-Time Refresh](#real-time-refresh)
- [14. Flexipage Placement](#flexipage)

---

## 1. Visual Indicators

### 1.1 % Complete Progress Ring

Animated circular progress indicator displaying overall project completion percentage.

#### What it does

Displays the value from `Krow__Project_Complete__c` as a visual ring that fills proportionally

#### Who it's for

Project Managers, Executives, anyone monitoring project progress

#### Why use it

Instant visual indicator of project progress without opening reports

#### Visual Specifications

| Property | Value |
| --- | --- |
| Ring Color (Normal) | **#00FF00** (Green) |
| Ring Color (Over 100%) | **Red** |
| Background Circle | #d3d3d3 (Light Gray) |
| Label | "% Complete" |
| Animation | 2-second ease-in-out fill transition |

#### Source Field

`Krow__Project__c.Krow__Project_Complete__c` (Percent field)

### 1.2 % Logged to Estimated Hours Ring

Animated circular indicator comparing logged hours against estimated hours.

#### What it does

Shows hours utilization percentage based on configurable calculation method

#### Who it's for

Project Managers, Resource Managers monitoring hours consumption

#### Why use it

Quickly identify projects consuming hours faster than planned

#### Visual Specifications

| Property | Value |
| --- | --- |
| Ring Color (Normal) | **#0076D2** (Blue) |
| Ring Color (Over 100%) | **Red** |
| Background Circle | #d3d3d3 (Light Gray) |
| Label | "% Logged To Estimated Hour(s)" |
| Animation | 2-second ease-in-out fill transition |

#### Calculation Methods

Controlled by `Krow__Hours_Completion_Percent__c` picklist:

| Picklist Value | Formula |
| --- | --- |
| Task Estimated | (Total_Hours_Logged__c × 100) ÷ Estimated_Hours__c |
| Task Scheduled | (Total_Hours_Logged__c × 100) ÷ Task_Scheduled_Hours__c |
| Project Estimated | (Total_Hours_Logged__c × 100) ÷ Estimated_Project_Hours__c |

### 1.3 Actual vs Budgeted Progress Bar

Horizontal progress bar comparing invoiced amount to expected revenue.

#### What it does

Displays financial health with currency-formatted actual and budgeted amounts

#### Who it's for

Project Managers, Finance teams, Executives tracking profitability

#### Why use it

Immediate visibility into budget consumption without running financial reports

#### Display Elements

| Element | Source Field | Label |
| --- | --- | --- |
| Left Amount | `Krow__Invoiced_Amount__c` | "Actual" |
| Right Amount | `Krow__Expected_Revenue__c` | "Budgeted" |
| Progress Fill | Calculated: (Invoiced ÷ Expected) × 100 | ARIA: "Actual vs Budgeted" |

#### Visual Specifications

- Bar Color (Normal): **#0076D2** (Blue)
- Bar Color (Over 100%): **Red**
- Bar Height: 1rem
- Text Style: 1.2em, #828282 (Gray), bold

### 1.4 Over-Budget Indicator

Automatic color change when values exceed 100%.

#### What it does

Progress rings and bars turn red when percentage exceeds 100%

#### Who it's for

Anyone reviewing project health who needs visual alerts

#### Why use it

Impossible to miss warning signs - red color demands attention

#### Behavior

- Applies to: % Complete ring, Hours ring, Financial bar
- Trigger: Calculated percentage > 100
- Action: Ring/bar fill color changes from normal color to **red**
- Resets: Returns to normal color when value drops below 100%

### 1.5 Status Color Coding

Project status displays with color-coded indicator based on configured Color Mapping.

#### Default Status Colors

| Status Value | Color | Hex Code |
| --- | --- | --- |
| Not Started | Gray | #BBBBBB |
| In Progress | Blue | #3366FF |
| At Risk | Red | #FF0000 |
| Complete | Green | #33CC00 |
| Default (other values) | Blue | #0070d2 |

#### Tips

- Colors are configured via the Color Mapping feature
- Custom status values use the default blue color unless configured

## 2. Information Panels

### 2.1 Project Info Box

Compact panel displaying key project classification fields.

#### Fields Displayed

| Label | Source Field | Description |
| --- | --- | --- |
| Status | `Krow__Project_Status__c` | Current project status (with color indicator) |
| Type | `Krow__Project_Type__c` | Internal or Customer project type |
| Billing Type | `Krow__Billing_Type__r.Name` | Name of related Billing Type record |

### 2.2 Project Hours Box

Detailed breakdown of all hours-related metrics.

#### Fields Displayed

| Label | Source Field | Description |
| --- | --- | --- |
| Estimated | `Krow__Estimated_Hours__c` or `Krow__Estimated_Project_Hours__c` | Total estimated hours for the project |
| Logged | `Krow__Total_Hours__c` | Total approved hours (Billable + Non-Billable) |
| Scheduled | `Krow__Task_Scheduled_Hours__c` | Sum of scheduled hours from all tasks |
| Billable | `Krow__Billable_Hours__c` | Total billable hours logged |
| Non-Billable | `Krow__Non_Billable_Hours__c` | Total non-billable hours logged |

### 2.3 Margin Rate Display

Calculated profit margin percentage with manual refresh capability.

#### What it does

Displays margin percentage with a refresh button for on-demand updates

#### Who it's for

Project Managers, Finance teams tracking profitability

#### Why use it

Quick profitability check without navigating to financial reports

#### Calculation

Default formula: `(Margin__c × 100) ÷ Invoiced_Amount__c`

Custom formula: Configured via `Krow__Margin_Percent_API_Name__c` in Klient Configuration

#### Refresh Button

- Icon: `utility:refresh`
- Variant: bare
- Action: Re-fetches all analytics data from Apex

## 3. Configuration & Behavior

### 3.1 Size Variants

Three layout options for flexible page placement.

#### Available Variants

| Variant | Best For | Grid Behavior |
| --- | --- | --- |
| **Large** (Default) | Full-width subheader region | 4-column layout on large screens |
| **Medium** | Side panel or narrower regions | 2-column layout, stacks on mobile |
| **Small** | Compact sidebar placement | Single column, all elements stack |

#### How to Configure

1. Open **Lightning App Builder** for the Project record page
2. Select the **projectAnalytics** component
3. In the properties panel, set **Variant** to Small, Medium, or Large
4. Save and activate the page

### 3.2 Hours Completion Calculation

Configure how the % Logged to Estimated Hours is calculated.

#### Configuration Field

`Krow__Project__c.Krow__Hours_Completion_Percent__c` (Picklist)

#### Picklist Values

| Value | Compares Logged Hours Against |
| --- | --- |
| Task Estimated | Sum of estimated hours from all tasks (`Krow__Estimated_Hours__c`) |
| Task Scheduled | Sum of scheduled hours from all tasks (`Krow__Task_Scheduled_Hours__c`) |
| Project Estimated | Project-level estimated hours (`Krow__Estimated_Project_Hours__c`) |

### 3.3 Custom Field Mapping

Administrators can configure custom API names for financial calculations.

#### Configurable Fields

| Configuration Field | Purpose | Location |
| --- | --- | --- |
| `Krow__Margin_Percent_API_Name__c` | Custom field for margin percentage calculation | Klient Configuration |
| `Krow__Actual_API_Name__c` | Custom field for actual/invoiced amount | Klient Configuration |

### 3.4 Multi-Currency Support

Automatic currency formatting based on project or user settings.

#### Currency Detection

1. Checks if org has multi-currency enabled
2. Reads `CurrencyIsoCode` from the Project record
3. Falls back to user's default currency if not set

#### Display Format

- Uses `lightning-formatted-number` component
- Minimum fraction digits: 0
- Maximum fraction digits: 2
- Format style: currency

### 3.5 Real-Time Refresh

Component updates automatically when related data changes.

#### Refresh Triggers

- Page load or manual browser refresh
- Platform refresh events from related data changes
- Manual click on the Margin Rate refresh button

#### Technical Details

- Registers refresh handler on component initialization
- Uses Lightning Web Security-compatible event handling
- Returns Promise for async refresh completion

### 3.6 Flexipage Placement

Default placement on the Klient Project Record Page.

#### Default Configuration

| Property | Value |
| --- | --- |
| Flexipage | Krow_Project_Record_Page |
| Region | subheader |
| Variant | Large |
| Position | Between path assistant and tab set |

## Quick Reference Index

| # | Feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1 | % Complete Progress Ring | Visual Indicators | Track overall project completion |
| 2 | % Logged to Estimated Hours Ring | Visual Indicators | Monitor hours utilization |
| 3 | Actual vs Budgeted Progress Bar | Visual Indicators | Track financial health |
| 4 | Over-Budget Indicator | Visual Indicators | Alert when values exceed estimates |
| 5 | Status Color Coding | Visual Indicators | Visual status identification |
| 6 | Project Info Box | Information Panels | View project classification |
| 7 | Project Hours Box | Information Panels | Review hours breakdown |
| 8 | Margin Rate Display | Information Panels | Check profitability |
| 9 | Size Variants | Configuration | Adapt layout to page region |
| 10 | Hours Completion Calculation | Configuration | Customize hours comparison method |
| 11 | Custom Field Mapping | Configuration | Use custom fields for calculations |
| 12 | Multi-Currency Support | Configuration | Display correct currency symbols |
| 13 | Real-Time Refresh | Behavior | Keep metrics current |
| 14 | Flexipage Placement | Integration | Position on record page |

**Total Features: 14**
