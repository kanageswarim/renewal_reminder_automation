# Supplier Certification Validity Reminder (Power Automate)

An automated flow that emails suppliers when their registration or certification is about to expire, or has already expired. It reads supplier data from a SharePoint list and needs no manual follow-up.

## Problem
Tracking supplier certificate validity and sending reminders by hand is slow and easy to miss.

## Solution
A scheduled Power Automate flow runs every day and checks each supplier's validity date:

- **Weekly reminders** during the last 30 days before expiry (30, 23, 16, 9 and 2 days left)
- **Daily reminders** from the expiry day onwards
- The mail text changes with the status: "expires in X days", "expires today" or "expired X days ago"
- Replies go to the responsible person through the **Reply To** field

## Tools
Power Automate, SharePoint List, Office 365 Outlook

## SharePoint list structure
| Column | Purpose |
|---|---|
| Supplier name | Used in the mail greeting |
| Location | Reference |
| Validity date | Drives the reminder logic |
| From mail id | Set as Reply To |
| To mail id | Supplier's mail address |

## Flow steps
1. **Recurrence:** runs daily at 10:00 AM IST.
2. **Get items:** fetches suppliers whose validity date is within the next 30 days, plus all expired ones.
3. **Apply to each:** loops over every supplier returned.
4. **Compose (DaysLeft):** calculates days remaining until expiry.
5. **Condition:** decides whether today is a mail day (weekly before expiry, daily after).
6. **Compose (MessageLine):** builds the status sentence for the mail.
7. **Send an email (V2):** sends the reminder, with Reply To set to the responsible person.

## Key expressions
Days remaining:
```
div(sub(ticks(startOfDay(items('Apply_to_each')?['ValidityDate'])), ticks(startOfDay(utcNow()))), 864000000000)
```

Mail-day condition:
```
or(
  lessOrEquals(int(outputs('DaysLeft')), 0),
  and(
    lessOrEquals(int(outputs('DaysLeft')), 30),
    equals(mod(sub(30, int(outputs('DaysLeft'))), 7), 0)
  )
)
```

## Challenges solved
- **Send As permission denied:** sending from individual mailboxes needs Exchange permissions, so the flow sends from the owner's account and sets **Reply To** to the responsible person.
- **Type mismatch error in Condition:** the Compose output was treated as text, fixed by wrapping it in `int()`.
- **Email spacing:** used `<p>` and `<br>` in the HTML body for clean line spacing.

## Screenshots
![Flow overview](screenshots/flow-overview.png)

## Sample data
See `sample-data.csv` (dummy data only).
