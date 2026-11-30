---
name: appointments
description: View, find and book appointments in the ClinicaOnline clinic calendar (יומן קליניקה). Use when the user says "מה יש מחר ביומן", "אילו תורים יש היום", "יש מקום פנוי", "תקבע תור", "קבע תור ל...", "מתי התור של", "תזיז את התור", "תבטל תור", or asks about a doctor's schedule. Requires clinica-core; uses find-customer for picking the customer.
---

# Appointments — clinic calendar

Follow `clinica-core` first. Open **יומן קליניקה** (`/vetclinic/managersA/newcalander.aspx`).

## Calendar layout

- **Tabs:** `שבועי` (weekly, one doctor) · `יומי` (daily, a column per doctor) · `חודשי` · `משימות` (tasks) · `איתור תור` (find a customer's appointments).
- **Mini month calendar** at the top right. `<` and `>` change the month. Days from neighbouring months appear greyed in the first and last rows, so click the day **in the correct row** and then verify.
- **Selected-day label** `#LabelSelectedDay` (e.g. `יום ג 01/12/2026`). **Always verify it after changing the day.** It's easy to click the wrong "1".
- Rows are time slots (usually 15 min, `7:00`, `7:15`, …). Grey rows are outside the doctor's working hours.
- `הראה רק רופאים הפעילים היום` limits the columns to doctors working that day.

## Read the schedule

Each appointment is a `div` with class `one_App` (numeric id = EventID). Its text is `HH:MM-HH:MMname`. To list the day's appointments:

```js
[...document.querySelectorAll('div.one_App')].filter(d=>d.offsetParent && d.id).map(d=>d.innerText.trim())
```
(The `d.id` filter drops the colour-legend block `מבוטחים`, which shares the class. A hatched background (`insured-bg`) marks an insured customer.)

Grey rows mean outside the doctor's working hours, but the system still allows booking there. If the user asks for a grey slot, mention that it's outside working hours and proceed if they confirm.

**Times:** `HoursFrom` / `HoursTo` accept any minute (e.g. `20:12`), not only the 15-minute grid. Triple-click the field and type `HH:mm`.

In the daily view, the doctor is the column header above the appointment. Use a screenshot if you need to map columns. The colour and letter legend shows the status: התקבל, סיים טיפול, מאושר, אין תשובה, הודעה, לא הגיע, אחר, הגיע (A), מומחה (S), ניתוח (O), לקוח אישר (P), חיה נפטרה.

Hovering shows details. A **single click** opens the appointment popup for editing. A **double click** opens the customer file. Don't single-click just to read: use the text, and hover if needed.

**Free slots:** a slot is free when the row is white (not grey) in that doctor's column and no `one_App` block covers it. Answer with concrete times ("10:00, 10:15, 11:30 are free with Dr. X").

**Find a customer's appointments:** tab `איתור תור`. Type the name in `patientName` or use `בחר שם לקוח`, set the date range, then click `בצע`.

## Book an appointment

1. Go to the right day (verify `#LabelSelectedDay`). In the daily view, use the correct doctor's column. In the weekly view, pick the doctor in `היומן של:` first.
2. **Click the empty slot** at the start time. The popup `popup1` opens with:

   | Field | Element | Notes |
   |---|---|---|
   | מתי | `…TextBoxWhen` (date, read-only text), `HoursFrom`, `HoursTo` | Prefilled from the slot. Set `HoursTo` for the requested length. |
   | מה | `MeetType` | `תור ראשון` (first visit) / `תור` (regular) / `משימה` (task). Default `תור`. Use `תור ראשון` for a new customer. |
   | מי | radio `newP2` לקוח רשום / `newP3` אחר | Registered customer → use the picker. |
   | שם | `TextBoxWhat` (read-only) + link `בחר שם לקוח` | Opens the `איתור לקוח` iframe. Search and click the name. |
   | שם החיה | `selectpet` | Filled after picking the customer. **Choose the pet the user named.** |
   | תזכורת עצמית | `TextBoxRemindTime` + `TextBoxRemindAlert` | Staff self-reminder. Leave it unless asked. |
   | תזכורת ללקוח | checkbox `rempat` | **Checked by default.** Sends the customer a reminder. |
   | סטטוס | radio `confirm` | Leave `?` unless told. |
   | סוג הטיפול | `TextBoxTreatments1` | The clinic's treatment types. Pick one only if the user named one. Checkboxes `ניתוח`, `בדיקת מומחה`. |
   | טלפון בית / נייד | `TextBoxPhone`, `TextBoxCellPhone` | Prefilled from the customer. |
   | נושא | `TextBoxNotes` | Free-text reason (max 250 chars). |
   | פגישה מחזורית | `TextBoxMeetNum`, interval select | Recurring. Only if asked. |

3. **Confirm with the user before saving**, in one short block:
   > תור ל**{customer}** – **{pet}**, **{day dd/MM/yyyy} {from}–{to}**, אצל **{doctor}**, סוג: {type}. נושא: {notes}. **הלקוח יקבל תזכורת** (or: no reminder).
4. Click `אישור` (`submit-event`). **Target it by id or `find` ref, not by coordinates.** The popup grows after a customer is picked (pet row added), so the buttons move.
   - Success (verified in production): the popup **closes by itself** and a new block appears in the grid, e.g. `20:15-20:30אלמוג sms onlyמרפאט` (time, customer, then the insurer if any). Some setups show `הפגישה נרשמה ביומנך.` in the popup first. Close it with `סגור`. **Always verify** by re-reading the `div.one_App` blocks (ignore the legend block with an empty id) and checking that a block with the requested time and customer exists.
   - `תאריך זה כבר עבר. להמשיך` → the date is in the past. **Stop and ask the user.** Never click `כן?` on your own.
   - A duplicate-phone or validation message → report it as is.
   - If a no-show warning appears (`הלקוח מסומן כבעייתי - לא מגיע לתורים!`), tell the user before saving.
5. Report back in one or two sentences.

To cancel the popup without saving, click `ביטול` / `סגור` (`close-button2`).

## Move, copy or cancel an existing appointment

Each of these needs explicit confirmation from the user before the final click.

### Open an appointment
Single-click the block (the click is deferred about 1 s, so wait 2–3 s). The **edit popup** shows מתי, שם, תזכורות, סטטוס, סוג הטיפול, phones, נושא (often prefilled with `שם החיה: <pet>`), the creator and creation time, the links `מחק פגישה` and `תיק לקוח`, and the buttons `עדכון` · `ביטול` · `העתקה` · `העברה`. To close without changes, click `ביטול` (`close-button2`).

### Move (verified in production)
1. In the edit popup, click `העברה`. The popup closes and the calendar is in "move" mode.
2. Go to the target day if needed (verify `#LabelSelectedDay`), then click the **target slot**. The popup reopens with the new date and time (the length is kept, e.g. 20:45–21:00) and a **`הדבקת פגישה`** button. `בטל העתקה` aborts.
3. Check the date and time in the popup, then click `הדבקת פגישה`. The popup closes.
4. Verify: the block appears at the new time and the old slot is empty. **The EventID changes**: a move creates a new appointment and deletes the old one. Don't rely on the old id afterwards.

### Copy
Same flow with `העתקה` instead of `העברה`. The original stays and a duplicate is pasted at the new slot.

### Change status (arrived, confirmed, no-show, …)
Pick the radio in `סטטוס` (`הגיע`, `התקבל`, `סיים טיפול`, `מאושר`, `אין תשובה`, `הודעה`, `לא הגיע`, `אחר`) and click `עדכון`. Verify the status colour or letter on the block.

### Cancel = delete (verified in production)
- Selecting status **`ביטל`** and clicking `עדכון` is **blocked**: a warning tooltip says `יש לבצע מחיקת פגישה כדי לעדכן סטטוס זה!` and nothing is saved.
- To cancel, click **`מחק פגישה`**. The popup adds the row `למחוק? כן? לאו?`.
  - **Before clicking `כן?`**, confirm with the user. Say clearly that the appointment will be **removed from the calendar**. If `ביטל` is selected when deleting, the system appears to log it as a customer cancellation , so select `ביטל` first when the customer cancelled.
  - If the user declines, click `לא?` and then `ביטול` to close the popup. Status changes made in the popup are discarded.
- After deleting, verify that the block is gone and report back.

If anything in the popup differs from what this skill describes, stop and tell the user rather than improvising.
