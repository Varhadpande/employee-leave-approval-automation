# Leave Approval Automation (Power Automate)

An automated leave request workflow built with **Power Automate, Excel, Outlook, SharePoint and Microsoft Lists**. An employee emails a validated Excel leave form. Two flows then store the file, turn it into structured data, route it to a manager for approval, and email the decision back. No manual tracking is needed.

---

## Table of Contents
1. [Business Objective](#business-objective)
2. [Architecture](#architecture)
3. [Solution Components](#solution-components)
4. [Leave Form Design](#leave-form-design)
5. [Flow 1: Leave Intake](#flow-1-leave-intake)
6. [Flow 2: Manager Approval](#flow-2-manager-approval)
7. [Key Logic](#key-logic)
8. [Challenges and Solutions](#challenges-and-solutions)
9. [Benefits](#benefits)
10. [Future Enhancements](#future-enhancements)

---

## Business Objective
Remove manual leave tracking. The solution gives a structured approval workflow, central storage, an approval audit trail and automated communication to employees.

## Architecture
Employee fills Excel form → emails it with the subject "Leave Request"
│
▼
Flow 1: Leave Approval (intake)
Outlook trigger → save file to SharePoint → create worksheet + table
→ add row → read rows → create item in SharePoint List
│
▼
SharePoint List: table_leave_request
│ (new item created)
▼
Flow 2: Manager Flow (approval)
Get user profile → start and wait for approval → update list item
→ email the decision to the employee


## Solution Components

| Component | Role |
|---|---|
| Excel leave form | Structured request with validation |
| Outlook mailbox | Trigger for incoming requests |
| SharePoint document library | Stores uploaded leave forms |
| Excel Online actions | Create worksheet and table, add and read rows |
| Microsoft Lists / SharePoint List | Central record with status and manager comments |
| Power Automate approvals | Manager decision capture |

## Leave Form Design
**Fields:** Employee ID, Employee Name, Start Date, End Date, Type of Leave, Reason for Leave.

**Validations:**
- The start date must be in the future.
- The end date cannot be earlier than the start date.
- Leave type comes from a dropdown.

The same six fields are used in the form, the workbook table and the SharePoint list.

## Flow 1: Leave Intake
1. **Trigger:** *When a new email arrives (V3)*, filtered by recipient mailbox, attachments included, and subject containing "Leave Request".
2. **Create file:** Saves the attachment to a SharePoint folder, with a timestamp in the file name.
3. **Create worksheet and create table:** Prepares the uploaded workbook for processing.
4. **Add a row into a table:** Inserts the leave data.
5. **List rows present in a table:** Reads the structured data back.
6. **Create item:** For each row, adds a record to the `table_leave_request` SharePoint List.

## Flow 2: Manager Approval
1. **Trigger:** *When an item is created* in the leave request list.
2. **Get user profile (V2):** Resolves the employee from the Created By email.
3. **Start and wait for an approval:** Sends the manager the employee name, ID, dates, leave type and reason.
4. **Update item:** Writes the outcome and the manager's comments back to the list.
5. **Send an email (V2):** Notifies the employee of the decision.

## Key Logic

**Unique file naming** avoids overwrites:
concat(utcNow(), items('For_each')?['name'])


**List update mapping:**
- `Status` ← approval `Outcome`
- `Managers Comment` ← approval `Comments`

**Email subject:** `Your Leave Request has been <Outcome>`

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| A local Excel attachment can't be used directly by Excel Online actions | Save it to SharePoint first |
| Uploaded workbook had no table structure | Create the worksheet and table before processing rows |
| Attachments always arrive as an array | Use an *Apply to each* loop even for a single file |
| Duplicate file names could overwrite files | Prefix the file name with a UTC timestamp |
| Decision and comments needed to be saved and emailed | Map both fields carefully into the list and the email |
| Bad data from users | Excel validation rules on the form |

## Benefits
- Less manual effort in collecting, validating and approving leave.
- Better data quality from the validated form and table-based ingestion.
- Better visibility, since both files and leave records live in SharePoint.
- Automated approval and status emails.
- A reusable pattern for travel, access, reimbursement or document approvals.

## Future Enhancements
- Replace the Excel email form with a Microsoft Forms or Power Apps front end.
- Look up the manager dynamically from Microsoft Entra ID (Azure AD) instead of a fixed approver.
- Add a leave balance check and calendar integration.
- Send reminders and escalations for pending approvals.
- Add a Power BI report on leave trends.

## Screenshots
Add images of the Excel form, both flows, the SharePoint list and the approval email here.
