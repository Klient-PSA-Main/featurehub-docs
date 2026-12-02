---
title: "Project Transpose - Feature Reference"
type: "Feature Reference"
feature: "Project Transpose"
category: "Project Management"
published: "2026-03-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009IgrKAE"
keywords: "project transpose, feature reference, transpose dates, task selection tree, specific date, number of days, flow action, task assignment schedules, Klient PSA, Salesforce"
---

# Project Transpose - Feature Reference

*Feature Reference · [Project Transpose](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009IgrKAE)*

---

Feature Reference

# Project Transpose

Comprehensive documentation for all Project Transpose capabilities organized by category.

Accessing Project Transpose

[1.1 Quick Action](#feature-1-1) [1.2 Project Workspace](#feature-1-2) [1.3 Global Workspace](#feature-1-3) [1.4 Flow Action](#feature-1-4)

Selecting What to Transpose

[2.1 Entire Project](#feature-2-1) [2.2 Specific Tasks](#feature-2-2) [2.3 Task Selection Tree](#feature-2-3)

Choosing the Transpose Method

[3.1 Specific Date](#feature-3-1) [3.2 Number of Days](#feature-3-2)

Processing & Results

[4.1 Save & Validate](#feature-4-1) [4.2 Processing](#feature-4-2) [4.3 Results](#feature-4-3) [4.4 Error Handling](#feature-4-4) [4.5 Task Assignment Schedules](#feature-4-5)

---

## 1. Accessing Project Transpose

### 1.1 Transpose Project Quick Action

Launch the Transpose Project modal directly from a project record using the quick action button in the toolbar.

#### What it does

Adds a **Transpose Project** quick action button to the Krow__Project__c record page toolbar. It appears as the third button after Gantt and Kanban. Clicking it opens the Transpose Project modal pre-loaded with the current project context.

#### Who it's for

Project Managers and team leads who are already viewing a specific project record and need to shift task dates quickly.

#### Why use it

Provides the fastest path to transpose when you are already on the project record. No need to navigate to a workspace or search for the project -- the context is already set.

![Screenshot of the complete Transpose Project modal showing transpose type, task tree, date method, and save button](https://klient.com/wp-content/uploads/2026/07/project-transpose-f1-modal-all-options-scaled.png)

#### How to Use It

1. Navigate to a **Krow__Project__c** record in Salesforce.
2. In the record page toolbar, locate the **Transpose Project** button (third button, after Gantt and Kanban).
3. Click **Transpose Project** to open the modal.
4. The project is automatically selected -- proceed to choose your transpose type and method.

#### Tips

- The quick action button is available on any Krow__Project__c record page where the action has been added to the page layout.
- Since the project context is already known, you skip the project selection step and go directly to transpose configuration.

### 1.2 Transpose in Project Workspace

Access the Transpose Project modal from within the Project Workspace, with the current project pre-selected.

#### What it does

Launches the Transpose Project modal from the Project Workspace. Because the workspace already has a project context (via the recordId), the project selection step is skipped and you go directly to transpose configuration.

#### Who it's for

Project Managers who are actively working in the Project Workspace and want to transpose dates without leaving their current view.

#### Why use it

Keeps you in your workflow. You can review task details in the workspace, decide a transpose is needed, execute it, and continue working -- all without navigating away.

#### How to Use It

1. Open the **Project Workspace** for your project.
2. Click the **Transpose Project** option in the workspace toolbar.
3. The modal opens with the current project pre-selected -- proceed to configure your transpose.

#### Tips

- The workspace passes the project recordId to the transpose component, so the project selection step is automatically bypassed.
- After a successful transpose, the workspace refreshes to show updated task dates.

### 1.3 Transpose in Global Workspace

Launch the Transpose Project modal from the Global Workspace toolbar, starting with a project selection step.

#### What it does

Opens the Transpose Project modal from the Global Workspace. Since there is no project context in the global view, the first step presents a **Select Project** combobox with a "Search projects..." placeholder so you can find and choose the target project.

#### Who it's for

Resource Managers and PMO leads who manage multiple projects and need to transpose dates across different projects without navigating to each one individually.

#### Why use it

Enables transposing any project from a single central location. Ideal for batch planning sessions where multiple projects need date adjustments.

#### How to Use It

1. Open the **Global Workspace**.
2. Click the **Transpose Project** option in the toolbar.
3. In the **Select Project** combobox, type to search for your project using the "Search projects..." placeholder.
4. Select the desired project from the dropdown results.
5. Proceed to configure your transpose type and method.

#### Tips

- The project search combobox filters as you type, making it easy to find the right project.
- You must select a project before any other transpose options become available.

### 1.4 Flow Action: Transpose Project Dates

A global invocable action that allows Salesforce Flows to programmatically transpose project dates without user interaction.

#### What it does

Provides a global invocable action called **Transpose Project Dates** that can be used in Salesforce Flows (Screen Flows, Record-Triggered Flows, Autolaunched Flows, and Scheduled Flows). It accepts input parameters to define which project, what to transpose, and how to calculate new dates, then returns success/failure status with a count of updated tasks.

#### Who it's for

Salesforce Admins and developers who need to automate date transpositions as part of larger business processes or scheduled operations.

#### Why use it

Enables fully automated transpose operations. Use it to auto-shift project dates when a deal closes, a milestone is hit, or on a recurring schedule -- no manual intervention required.

#### Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| projectId | Text | Yes | The Salesforce Id of the Krow__Project__c record to transpose. |
| transposeType | Text | Yes | Specifies what to transpose: entire project or specific tasks. |
| taskId | Text | No | Required when transposeType targets specific tasks. The Id of the selected Krow__Task__c record (includes children and dependents). |
| dateMethod | Text | Yes | How to calculate new dates: specific date or relative offset. |
| newStartDate | Date | Conditional | Required when dateMethod is specific date. The target start date for the transpose. |
| timeValue | Number | Conditional | Required when dateMethod is relative offset. The numeric amount to shift (e.g., 5). |
| timeUnit | Text | Conditional | Required when dateMethod is relative offset. The unit of time: Days, Weeks, or Months. |
| direction | Text | Conditional | Required when dateMethod is relative offset. Whether to shift Earlier or Later. |

#### Output Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| success | Boolean | True if the transpose completed successfully, false otherwise. |
| message | Text | A descriptive message with details about the result or error. |
| tasksUpdated | Number | The count of Krow__Task__c records whose dates were updated. |

#### How to Use It

1. Open **Salesforce Flow Builder** and create or edit a Flow.
2. Add an **Action** element and search for **Transpose Project Dates**.
3. Configure the input parameters: set **projectId** to the target project, choose the **transposeType**, **dateMethod**, and the corresponding date or offset parameters.
4. Map the output parameters (**success**, **message**, **tasksUpdated**) to Flow variables for downstream logic.
5. Save and activate the Flow.

#### Tips

- Always check the **success** output before proceeding with dependent steps in your Flow.
- Use this action in Scheduled Flows to automatically transpose project dates on a recurring basis.
- Combine with Record-Triggered Flows to auto-transpose when a project status changes or an opportunity closes.

## 2. Selecting What to Transpose

### 2.1 Transpose Entire Project

Select the radio option to shift all task dates in the project at once.

#### What it does

When you select the **Transpose Entire Project** radio option, every Krow__Task__c record in the project has its Krow__Start_Date__c and Krow__Due_Date__c shifted by the same offset. No task selection tree is displayed because all tasks are included automatically.

#### Who it's for

Project Managers who need to shift an entire project timeline -- for example, when a project start is delayed or moved up.

#### Why use it

Saves significant time compared to manually editing each task. One action updates every task while preserving the relative spacing between all dates.

#### How to Use It

1. Open the Transpose Project modal from any entry point (Quick Action, Project Workspace, or Global Workspace).
2. Under the transpose type section, select the **Transpose Entire Project** radio button.
3. Proceed to choose your date method (specific date or number of days).

#### Tips

- This option is ideal when the entire project shifts uniformly, such as a delayed kick-off.
- The task selection tree is hidden when this option is selected since all tasks are included.

### 2.2 Transpose Specific Tasks (Parent, Children & Dependent Tasks)

Select the radio option to transpose only a specific parent task along with its children and dependent tasks.

#### What it does

When you select the **Transpose Specific Tasks** radio option, the task selection tree appears below. You choose a parent task, and the transpose operation applies to that task plus all of its child tasks and dependent tasks. This allows surgical date adjustments to a portion of the project without affecting unrelated tasks.

#### Who it's for

Project Managers who need to adjust dates for a specific phase or milestone without moving the entire project timeline.

#### Why use it

Provides granular control over which tasks are transposed. When only one phase is delayed, you can shift just that phase and its dependents while leaving the rest of the project untouched.

#### How to Use It

1. Open the Transpose Project modal.
2. Select the **Transpose Specific Tasks (Parent, Children & Dependent Tasks)** radio button.
3. The task selection tree appears below the radio options.
4. Browse or expand the tree to find the parent task you want to transpose.
5. Click on the task row to select it (the row highlights in blue).
6. Proceed to choose your date method.

#### Tips

- Selecting a parent task automatically includes all its children and dependent tasks in the transpose.
- Only one task can be selected at a time in the tree.
- Review the tree carefully to understand the parent-child and dependency relationships before selecting.

### 2.3 Task Selection Tree

A hierarchical tree component that displays project tasks with their start and due dates for selection.

#### What it does

Displays project tasks in a hierarchical tree with expandable chevrons for parent-child relationships. The tree has three columns: Task (400px wide), Start Date (120px wide), and Due Date (120px wide). Clicking a row selects it with a blue highlight (#d9edff). The tree has a maximum height of 160px with vertical scrolling for longer task lists.

#### Who it's for

All users who select the Transpose Specific Tasks option and need to visually browse and choose which parent task to transpose.

#### Why use it

Provides a clear visual representation of the project task hierarchy so you can make informed selections. The date columns let you see current dates before deciding what to transpose.

#### Tree Columns

| Column | Width | Description |
| --- | --- | --- |
| Task | 400px | Task name with expandable chevron icons for parent tasks that have children. |
| Start Date | 120px | The Krow__Start_Date__c value for each task. |
| Due Date | 120px | The Krow__Due_Date__c value for each task. |

#### How to Use It

1. After selecting **Transpose Specific Tasks**, the task selection tree loads automatically.
2. Click the **chevron icon** next to a parent task to expand or collapse its children.
3. Scroll vertically if the task list exceeds the 160px maximum height.
4. Click a task row to select it -- the row highlights in blue (#d9edff).

#### Tips

- If the project has no tasks, the tree displays: "No tasks found for this project".
- The selected row highlight (#d9edff) provides clear visual confirmation of your selection.
- The tree respects the project's task hierarchy, so expanding a parent reveals all nested children.

## 3. Choosing the Transpose Method

### 3.1 Transpose to a Specific Date

Choose a specific target date and shift all selected task dates so the earliest start date aligns with your chosen date.

#### What it does

When you select the specific date method, a date picker labeled **Select New Start Date** appears. The component calculates the difference between the earliest Krow__Start_Date__c among the selected tasks and your chosen date, then shifts all selected tasks by that offset. The date picker is locale-aware and uses timezone-safe date handling (fix applied January 2026).

#### Who it's for

Project Managers who have a firm target start date -- for example, when a client confirms a new project kick-off date.

#### Why use it

Lets you set an exact target date rather than calculating an offset manually. All tasks shift proportionally so relative spacing is preserved.

#### How to Use It

1. In the date method section, select **Transpose to a Specific Date**.
2. Use the **Select New Start Date** date picker to choose your target date.
3. The system calculates the offset from the earliest selected task's start date to your chosen date.
4. Click **Save** to apply the transpose.

#### Tips

- The date picker respects your Salesforce locale for date formatting.
- Timezone-safe handling ensures dates are calculated correctly regardless of user timezone (fix applied January 2026).
- All selected tasks shift by the same number of days, preserving relative spacing.

### 3.2 Transpose by Number of Days

Shift selected task dates by a relative offset using a combination of time value, time unit, and direction.

#### What it does

Presents a three-column layout for defining a relative offset: a **Time Value** numeric input (minimum 1), a **Time Unit** combobox (Days, Weeks, or Months), and a **Direction** combobox (Earlier or Later). The system converts the offset to days and shifts all selected task dates accordingly.

#### Who it's for

Project Managers who know how much time to add or remove but do not have a specific target date in mind.

#### Why use it

Quick and intuitive for common scenarios like "push everything out by 2 weeks" or "move everything earlier by 5 days".

#### Offset Configuration

| Field | Type | Options | Limits |
| --- | --- | --- | --- |
| Time Value | Numeric input | Any positive integer | Minimum 1; maximum depends on unit |
| Time Unit | Combobox | Days, Weeks, Months | Max 10 Days, 8 Weeks, 12 Months |
| Direction | Combobox | Earlier, Later | N/A |

#### How to Use It

1. In the date method section, select **Transpose by Number of Days**.
2. Enter the **Time Value** (e.g., 5).
3. Select the **Time Unit** from the combobox: Days, Weeks, or Months.
4. Select the **Direction**: Earlier or Later.
5. Click **Save** to apply the transpose.

#### Tips

- Maximum allowed values: 10 days, 8 weeks, or 12 months.
- The minimum time value is 1 -- you cannot enter 0 or negative numbers.
- All three fields (Time Value, Time Unit, Direction) must be set before the Save button becomes enabled.

## 4. Processing & Results

### 4.1 Save & Validate

The Save button validates all required selections before submitting the transpose operation.

#### What it does

The **Save** button uses the brand variant (blue styling) and remains disabled until all required selections are complete. Validation rules require: a transpose type must be selected, a date method must be chosen, and the corresponding date or time value/unit/direction fields must be filled. For specific tasks mode, a task must be selected in the tree.

#### Who it's for

All users performing a transpose operation.

#### Why use it

Prevents incomplete or invalid transpose operations by enforcing all required fields before submission. The disabled state provides clear visual feedback about what still needs to be configured.

#### Validation Rules

- **Transpose type** must be selected (Entire Project or Specific Tasks).
- **Date method** must be chosen (Specific Date or Number of Days).
- If Specific Date: the **Select New Start Date** field must have a date value.
- If Number of Days: **Time Value**, **Time Unit**, and **Direction** must all be set.
- If Specific Tasks: a task must be selected in the task selection tree.

#### Tips

- If the Save button is disabled, review your selections to ensure all required fields are complete.
- The button uses the brand variant (blue) to stand out as the primary action.

### 4.2 Processing

A loading spinner overlay displays while the transpose operation is being processed.

#### What it does

After clicking Save, a full overlay with a loading spinner appears with "Processing..." alt text. The overlay prevents any user interaction while the API call is in progress, ensuring the operation completes without interruption.

#### Who it's for

All users -- this is an automatic UI state during transpose execution.

#### Why use it

Provides clear visual feedback that the operation is in progress and prevents accidental double-submissions or navigation away during processing.

#### Tips

- Do not navigate away or close the modal while the spinner is active.
- Processing time depends on the number of tasks being transposed.

### 4.3 Success Results

A toast notification confirms successful transpose with a count of updated tasks.

#### What it does

Upon successful completion, a green success-variant toast notification appears with the message: "Successfully transposed {N} tasks" where {N} is the number of Krow__Task__c records updated. The modal closes and the underlying view refreshes to reflect the new dates.

#### Who it's for

All users -- this is an automatic confirmation after a successful transpose.

#### Why use it

Provides immediate confirmation that the operation succeeded and tells you exactly how many tasks were affected, so you can verify the scope was correct.

#### Tips

- Check the task count in the toast to confirm the expected number of tasks were updated.
- After the toast, navigate to the project's task list or Gantt view to visually verify the new dates.

### 4.4 Error Handling

A red alert banner displays dynamic error messages when the transpose operation fails.

#### What it does

If the transpose operation encounters an error, a red alert banner appears at the top of the modal with a dynamic error message describing what went wrong. The modal remains open so you can correct the issue and try again.

#### Who it's for

All users -- this appears automatically when an error occurs during transpose processing.

#### Why use it

Provides actionable error information so you can understand and resolve the issue without contacting support. Keeping the modal open allows you to adjust settings and retry immediately.

#### Tips

- Read the error message carefully -- it often indicates exactly what needs to be fixed.
- Common errors may include insufficient permissions or validation rule conflicts on task records.
- If the error persists, contact your Salesforce administrator with the error message details.

### 4.5 Task Assignment Schedule Behavior

How Task Assignment Schedules (TAS) respond to transposed task dates depends on the TAS mode.

#### What it does

When task dates change via transpose, Krow__Task_Assignment_Schedule__c records behave differently based on their mode. In non-Manual mode, TAS records are automatically redistributed through the trigger chain: TaskTriggerHandlerClass calls Utils.updateTaskAssignmentHourFromTask, which invokes PlannedHoursSplitService to recalculate the hour distribution. In Manual mode, TAS records remain unchanged -- their planned hours are not redistributed.

#### Who it's for

Project Managers and Resource Managers who rely on Task Assignment Schedules for resource planning and need to understand how transpose affects hour allocations.

#### Why use it

Understanding this behavior prevents surprises in resource planning. Non-Manual TAS auto-adjust to the new dates, while Manual TAS preserve hand-tuned allocations -- both are intentional design choices.

#### Behavior by Mode

| TAS Mode | Behavior After Transpose | Trigger Chain |
| --- | --- | --- |
| Non-Manual (default) | Planned hours are automatically redistributed across the new date range. | TaskTriggerHandlerClass → Utils.updateTaskAssignmentHourFromTask → PlannedHoursSplitService |
| Manual | Planned hours remain unchanged. TAS records are not modified. | No trigger chain fires for TAS redistribution. |

#### Tips

- If you use Manual TAS mode, review and adjust your planned hour allocations after transposing.
- Non-Manual TAS redistribution happens automatically via the trigger chain -- no additional action is needed.
- Check Krow__Task_Assignment_Schedule__c records after transpose to confirm hours are distributed as expected.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Transpose Project Quick Action | Accessing Project Transpose | Launch transpose from a project record toolbar |
| 1.2 | Transpose in Project Workspace | Accessing Project Transpose | Launch transpose from Project Workspace with project pre-selected |
| 1.3 | Transpose in Global Workspace | Accessing Project Transpose | Launch transpose from Global Workspace with project search |
| 1.4 | Flow Action: Transpose Project Dates | Accessing Project Transpose | Automate transpose in Salesforce Flows |
| 2.1 | Transpose Entire Project | Selecting What to Transpose | Shift all task dates in the project |
| 2.2 | Transpose Specific Tasks | Selecting What to Transpose | Shift dates for a parent task, its children, and dependents |
| 2.3 | Task Selection Tree | Selecting What to Transpose | Browse and select tasks in a hierarchical tree |
| 3.1 | Transpose to a Specific Date | Choosing the Transpose Method | Set an exact target start date |
| 3.2 | Transpose by Number of Days | Choosing the Transpose Method | Shift by a relative offset (days, weeks, months) |
| 4.1 | Save & Validate | Processing & Results | Validate and submit the transpose operation |
| 4.2 | Processing | Processing & Results | Loading overlay during API execution |
| 4.3 | Success Results | Processing & Results | Toast confirmation with task count |
| 4.4 | Error Handling | Processing & Results | Red alert banner with dynamic error message |
| 4.5 | Task Assignment Schedules | Processing & Results | TAS redistribution behavior by mode |

**Total Features: 14**
