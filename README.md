# shift-alert-guide

# Shift Alert Automation

Two scheduled Power Automate flows that read a shift schedule from Excel and send you a private Microsoft Teams message when a shift has fewer than 2 employees. No application code, only a few pasted expressions.

| Flow | Runs daily at | Checks shifts dated | Message heading |
|---|---|---|---|
| `Shift Alert - 48 Hour Warning` | 8:00 AM | 2 days from today | ⚠️ 48 Hour Warning |
| `Shift Alert - Day Of Reminder` | 7:00 AM | Today | 🔴 Today's Reminder |

If no shift matches, the flow ends without sending anything.

## What's in this project

The setup guide is a single self-contained HTML page. Open it in any browser. It covers prerequisites, the Excel layout, building both flows, troubleshooting and optional enhancements. The prerequisite checkboxes reset when the page is reloaded.

Setup takes about 30–45 minutes.

## Requirements

- A Microsoft 365 **work or school** account. The guide also lists personal accounts, but its steps use the Excel Online (Business) connector and OneDrive for Business.
- Access to Power Automate (`flow.microsoft.com`) and Microsoft Teams
- An `.xlsx` file in OneDrive for Business

## Spreadsheet format

Format the data as an Excel table named `ShiftSchedule`, with these columns:

| Column | Example | Notes |
|---|---|---|
| `ShiftDate` | 06/15/2027 | Date format, not text |
| `ShiftName` | Morning Shift | Shown in the alert |
| `StartTime` | 08:00 AM | Shown in the alert |
| `EmployeeCount` | 1 | Number of people scheduled |

## Quick start

1. Create the `ShiftSchedule` table and save the file to OneDrive.
2. In Power Automate, create a **Scheduled cloud flow** that repeats daily.
3. Add **List rows present in a table** (Excel Online).
4. Add **Filter array** to keep understaffed shifts on the target date.
5. Add a **Condition** that checks whether any rows remain.
6. If so, post a Teams message.
7. Save and test, then repeat for the day-of flow.

The HTML guide has the field-by-field settings. **Apply the corrections below as you go.**

## Corrections to the guide

These have not been tested in a live tenant.

### 1. Dates may never match

In **List rows present in a table**, open the advanced options and set **DateTime Format** to **ISO 8601**. Even then, the value can include a time, so format it before comparing.

### 2. Two conditions need advanced mode

In **Filter array**, choose **Edit in advanced mode** and paste this for the 48-hour flow:

```
@and(equals(formatDateTime(item()?['ShiftDate'],'yyyy-MM-dd'), formatDateTime(addDays(convertFromUtc(utcNow(),'Eastern Standard Time'),2),'yyyy-MM-dd')), less(int(item()?['EmployeeCount']),2))
```

For the day-of flow:

```
@and(equals(formatDateTime(item()?['ShiftDate'],'yyyy-MM-dd'), convertFromUtc(utcNow(),'Eastern Standard Time','yyyy-MM-dd')), less(int(item()?['EmployeeCount']),2))
```

Replace `Eastern Standard Time` if your shifts run in another time zone, and set the same zone on the schedule trigger. Every table row needs a date and a count, because blank values can make the expression fail.

### 3. Several shifts should share one message

Inserting row fields straight into the Teams message can post one message per row. To send a single list:

1. Inside **If yes**, add a **Select** action.
2. Set **From** to the expression `body('Filter_array')`.
3. Switch **Map** to text mode and enter this expression:

   ```
   concat(item()?['ShiftName'], ' | ', formatDateTime(item()?['ShiftDate'],'MM/dd/yyyy'), ' | ', item()?['StartTime'], ' | Scheduled: ', item()?['EmployeeCount'])
   ```

4. In the Teams message, type your heading, then insert the expression `join(body('Select'), '<br>')`.

Check how `StartTime` appears in your test message. If it looks like a full date or a decimal, format that column as text in Excel.

### 4. "Chat with myself" may not be listed

Use **Post as: Flow bot** and **Post in: Chat with Flow bot**, with your own work email as the recipient. The alert is still private to you.

### 5. Only 256 rows are read by default

For a longer schedule, open the Excel action's **Settings**, turn on **Pagination** and set a threshold above your row count.

## Testing

Add a row dated two days from today with `EmployeeCount` set to `1`, then run the flow manually. For the day-of flow, use today's date. Delete the test rows afterwards.

## Troubleshooting

| Problem | Check |
|---|---|
| File not found | The file is in OneDrive for Business, not on your desktop |
| Columns are missing | The data is a named table, not a plain range |
| Flow runs but sends nothing | Date format setting, time zone, and that a matching row exists |
| Filter array fails | Blank or non-numeric cells in the table |

## Possible enhancements

- Email backup with an Outlook **Send an email** action
- Escalation to a manager if a shift is still short 24 hours out
- A SharePoint list to record acknowledged alerts and stop repeat pings
