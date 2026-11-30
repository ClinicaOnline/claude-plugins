---
name: add-visit
description: Record a new visit (ביקור) for a pet in the ClinicaOnline customer file. Use when the user says "תוסיף ביקור", "תרשום ביקור", "תתעד ביקור", "תכניס סיכום ביקור", "רשום שהכלב של ... הגיע עם ...", or dictates visit notes (reason, findings, diagnosis, treatment, weight, temperature). Also for reading past visits. Requires clinica-core and find-customer.
---

# Add a visit to a pet's file

Follow `clinica-core`, then use `find-customer` to open the right **customer file** and select the right **pet**. Confirm both with the user if there is any doubt. A visit on the wrong pet is a medical-record error.

## Read past visits

Side menu `ביקורים/טיפולים` (or the tab `ביקורים`). It filters by date range (`סינון לפי טווח תאריכים`, default: last month). For older visits, widen the range or tick `הראה כל ההסטוריה`, then click `בצע/רענן`. Summarise briefly. Don't click `הדפסה/מייל`.

## Open the new-visit form

Side menu `ביקור/טיפול חדש` → submenu → **`ביקור חדש`**. (`טיפול חדש` is a different form. Use it only if the user asks for "טיפול".) The form `ביקור חדש` opens in the main area.

## Fields

| Label | Element | Fill with |
|---|---|---|
| שם החיה | `TextBoxPetName1` | Prefilled. **Verify it is the right pet.** |
| תאריך / שעה | `ctl00_Temp_TextBoxDate` (dd/MM/yyyy), `TextBoxTime` | Default: now. Change only if the user gives another date or time. |
| הרופא המטפל | `SelectBoxTherapist` | Default: the signed-in doctor. Set it if the user names another. Required. |
| היסטוריה/סיבת הביקור | `TextBoxReason` | Reason / anamnesis |
| ממצאים ובדיקות | `TextBoxFinds` | Findings, exam |
| אבחנה | `TextBoxAnamneza` | Diagnosis |
| הטיפול שניתן | `TextBoxNotes2` | Treatment given |
| נתונים שנמדדו | `TextBoxWeight` (kg), `TextBoxTemprature` (°C), `TextBoxPulse`, `TextBoxBreath`, `TextBoxBlodPres3` | Numbers only |
| הערות / מירשם | `TextBoxNotes5` | Prescription and notes (max 500) |
| הנחיות/מדבקה | `TextBoxInstruct` | Owner instructions / label (max 500) |
| מעקב | `TextBoxRemindTime` + `TextBoxRemindAlert` (ללא מעקב/ימים/שבועות/חודשים/שנים), `RemDescription`, `SelectExec2` (who), `SelectCats22` (category) | **Prefilled from clinic preferences** (e.g. 2 days). Keep it, or set what the user asked. If the user says "no follow-up", choose `ללא מעקב` and set the number to 0. |
| תזכורת ללקוח | `selectfollowRem2` (ללא תזכורת / הודעת טקסט דחויה / הודעת טקסט מיידית / מייל), `remFollowupText2`, date | Default `ללא תזכורת`. Set only if asked. **It sends a message to the customer.** |
| סיום פרוצדורה | checkbox `sentProc`, link `שלח סמס` | **Don't touch** unless the user asks to notify the customer. |
| פריטים מהמחירון | link `tests1` → iframe `iFrame1` (`showprices.aspx?type=tests`) | Billing. Add only if the user asks. Type the name in `search1`, click `חפש`, tick the row's checkbox, then `בחר פריטים מסומנים` (`constSelect`). The iframe closes and a row appears in the form with `price_0_<id>`, `amount_0_<id>`, `discount_…`, `total_…`. **Quote the price and total in the confirmation.** On save, the amount is added to the customer's balance (`כספים`). |
| פריט ידני | link `manual1` | Manual billing line. Same confirmation rule. |
| קבצים מצורפים | `צרף מסמך/ים` (`Button8`) → iframe `cletter.aspx` | **This does not upload files.** It saves only a **link**: either a path on the clinic computer's disk (needs the ClinicaOnline Chrome extension / IE ActiveX, so it is not available to Claude), or a cloud URL (Google Drive / Dropbox) under `הוספת מסמך מענן` (`linkedUrl` → `שמור קישור`). If the user wants a file attached, ask for a cloud link, or tell them to attach it themselves on the clinic computer. Close the dialog with `סגור` and the visit form stays intact. |
| צבע להצגה ברשימה | divs inside `#colors` with ids `00FF7F` (green), `FFFF00` (yellow), `EE82EE` (pink), `87CEFA` (light blue), `FF6347` (red), `FFA500` (orange), `D3D3D3` (grey) | Click the div. It's selected when `colorSelected == "1"`. |

Put the user's text in the matching fields. Split dictated notes sensibly (reason / findings / diagnosis / treatment), keep the user's own wording, and never invent clinical content. If the user didn't give something, leave it empty.

## Confirm, then save

1. Show the user a compact summary: pet, owner, date and time, doctor, each filled field, the follow-up (`מעקב: בעוד 2 ימים` / `ללא`), and whether the customer will get any message or billing items.
2. After a clear "yes", click `שמור` (`submit_sessionGeneral`) at the bottom of the form. It's best to call `.click()` on the element by id, because the form is long and coordinates shift.
3. Success (verified in production): the form is replaced by a green check and **`הפעולה בוצעה בהצלחה!`**. Other side effects:
   - the pet's weight in the header updates to the visit weight;
   - `כספים` increases by any price-list items;
   - the follow-up date appears next to `יצירת מעקב`;
   - an immediate-SMS reminder is sent right away.
   Then open `ביקורים/טיפולים` and confirm that the new visit row (in the chosen colour) shows the doctor, diagnosis, treatment, items, instructions and reminder text.

Filling tip: text fields can be set by id with JS (set `.value`, then dispatch `input`/`keyup`/`change`). The save reads the values straight from the fields. For an immediate SMS reminder, choose `הודעת טקסט מיידית` in `selectfollowRem2` and put the message in `remFollowupText2`. That text also satisfies the follow-up-content check.
4. Validation messages to expect: `יש לבחור שם חיית מחמד`, `יש לבחור שם רופא`, `תאריך לא חוקי`, `יש להכניס תוכן למעקב` (follow-up needs text: ask the user, or switch to `ללא מעקב`), `יש להכניס מועד לתזכורת`, `ערך לא חוקי` (a non-numeric measurement). Fix the field after asking the user when the fix changes meaning, and retry once.
5. `תקלה בשמירת הביקור` → stop and report it. Do not retry blindly; it could create a duplicate.

Report back in one or two sentences: which pet, which date, which doctor, and the follow-up.
