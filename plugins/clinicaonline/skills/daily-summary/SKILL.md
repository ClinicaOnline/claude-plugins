---
name: daily-summary
description: Summarise the clinic's day or week in ClinicaOnline — appointments per doctor, unconfirmed appointments, open follow-ups (מעקבים), staff tasks (משימות) and overdue vaccines. Use when the user asks "מה יש היום", "סיכום יום", "מה מחכה לי מחר", "אילו מעקבים פתוחים", "מי לא אישר תור", "מי מאחר בחיסון", "מה המשימות שלי", or wants to mark a follow-up as done. Read-only except marking a follow-up done. Requires clinica-core.
---

# Daily summary

Follow `clinica-core` first. This skill only reads, except for **marking a follow-up done**, which needs confirmation.

## 1. Appointments (calendar)

Open **יומן קליניקה**, tab `יומי`, then pick the day in the mini calendar and verify `#LabelSelectedDay` (see appointments). For a range, use `שבועי` per doctor (`היומן של:`).

List the appointments:

```js
[...document.querySelectorAll('div.one_App')].filter(d=>d.offsetParent && d.id).map(d=>d.innerText.trim())
```

Each entry reads `HH:MM-HH:MM<customer><insurer?>`. Group them by doctor (one column per doctor in the daily view; use a screenshot to map columns if there are several) and sort by time.

**Status:** each block's status colour or letter follows the legend: מאושר (green), אין תשובה (dark blue), הודעה (purple), לא הגיע (red), הגיע (A), התקבל (orange), סיים טיפול (light green), מומחה (S), ניתוח (O), לקוח אישר (P). "Not confirmed" = no מאושר or לקוח אישר mark. If a status is unclear, hover over the block to read the tooltip rather than single-clicking it.

## 2. Follow-ups (מעקבים)

**תיקי לקוחות** → tab **`מעקב לקוחות`**. Filters:

| Filter | Element |
|---|---|
| Doctor | `SelectBoxNames` (כל הרופאים) |
| Performer | `SelectBoxEmpNames` (כל המבצעים) |
| Category | `SelectCats222` |
| Date range | two date fields (default: about a week back to a few days ahead) |
| Include completed | checkbox `כולל מעקבים מבוצעים` |

Click `בצע / רענן` and read the grid: `תאריך · נושא · שם הלקוח (+pet) · תאריך יצירה · טלפון בית · טלפון נייד · שם הרופא · ביצוע`.

**Never click these:**
- the **mobile number**: it opens an SMS send;
- the **`?` / check icon in `ביצוע`**: it toggles "done" **immediately on click**, with no confirmation;
- `יצוא לאקסל`, unless asked.

The customer name opens the file. `לחץ לעריכה` opens the follow-up text for editing.

**Mark a follow-up done:** only when the user asks. Confirm which row (customer, pet, date, subject), then click the icon in `ביצוע` **once**. It changes from `?` (`l_gold.png`) to a check (`c_gold.gif`) and the row turns yellow. Clicking again un-marks it. Verified in production: after `בצע / רענן` the completed follow-up **disappears** from the default list. It shows again (with ✓) only when `כולל מעקבים מבוצעים` is ticked. Use that view to verify.

## 3. Staff tasks (משימות)

Calendar tab **`משימות`**: pick the employee in `המשימות של:` (`SelectBoxEmpNames`), set the date range, choose `הצג רק משימות עתידיות` / `הצג גם משימות מאושרות` as needed, then click `הצג`. Read the list. `הוסף משימה` creates a task (a write: confirm first).

## 4. Overdue vaccines

**תיקי לקוחות** → tab **`תזכורות חיסונים`**. Filter `סינון לפי:` (`כל התזכורות לחיסונים`, `מאחרים יותר משבועיים`, `חיסונים שטרם בוצעו`, `תזכורות למנויים`, …), `חפש אחורה עד: N חודשים`, a date range, then `בצע/רענן`. Read the results.

**Do not click `שלח תזכורות חיסון`, `סמס לרשימה`, `שליחת וואצאפ מרוכז` or `מייל לרשימה`.** These are bulk sends. If the user wants reminders sent, explain that this reaches every customer in the list and costs credits, and have them press it themselves.

## 5. Write the summary

Keep it short, grouped like this:

> **היום (יום ג 01/12):** 14 תורים
> **ד"ר כהן:** 09:00 לוי (רקסי), 09:30 כהן (מיצי), … — 3 לא אישרו
> **מעקבים פתוחים:** 4 — 2 דחופים (לוי – בדיקת תפרים, …)
> **חיסונים באיחור:** 7 (מאחרים >שבועיים)

Show phone numbers only if asked. Offer the obvious next step (for example "לקבוע תור ל…?") without doing it.
