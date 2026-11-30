---
name: vaccines-prescriptions
description: Read and record vaccines (חיסונים) and write prescriptions (מירשמים) for a pet in ClinicaOnline. Use when the user says "תרשום חיסון", "קיבל משושה/כלבת/מרובע", "מתי החיסון הבא", "אילו חיסונים חסרים", "תוציא מרשם", "תרשום לו רימדיל פעמיים ביום", or asks about a pet's vaccine history. Requires clinica-core and find-customer.
---

# Vaccines and prescriptions

Follow `clinica-core`, then open the customer's file and **select the right pet** (`find-customer`).

## Vaccines (חיסונים)

Side menu **`חיסונים`** (or the tab `חיסונים`).

### Read
The grid shows: `שם החיסון · תאריך חיסון · מועד הבא לחיסון (red = overdue, green = upcoming) · תזכורת ראשונה · תזכורת שנייה`. Tick `כולל היסטוריית חיסונים` for the full history. `חיפוש לפי שם חיסון` (`SelectVacForSearch`) filters by vaccine. Answer "what's due / overdue" from the `מועד הבא` column.

Don't click `הדפס/שלח במייל`, `פנקס חיסונים`, or `דווח חיסונים למרפאט` unless asked.

### Record a vaccine given today
Two ways:
- **An existing row** for the vaccine (a due one): the row's **`בצע חיסון`** button records it as done. Use it when the vaccine already appears as due.
- **A new vaccine:** click **`הוסף חיסון`** (`button_addVacc`). A form row appears with an index suffix (`_N`, e.g. `_12`):

| Label | Element | Notes |
|---|---|---|
| שם החיסון | `SelectBoxVacName<N>` | The clinic's vaccine list (filtered by species and status). **If the requested vaccine isn't listed, stop and tell the user.** |
| כמות | `amountvacc_<N>` | Default 1 |
| תאריך | `TextBoxDate_<N>` | Default today |
| מועד הבא לחיסון | `alert_vacc_<N>` + `vacc_<N>` (ימים/שבועות/חודשים), or a date in `date_vacc_<N>` | Usually prefilled by the clinic's vaccine plan. Keep it unless told. |
| חיוב | radios `charge_<N>` **חיוב (default)** / `nocharge_<N>` ללא חיוב / `futurevac_<N>` חיסון עתידי | **חיוב adds the vaccine's price to the customer's balance.** Use חיסון עתידי to schedule without giving it. |
| שם הרופא המטפל | `doctor_<N>` (or free text `doctorVacc_<N>`) | |
| הערה/פרטי אצווה | `TextBoxVaccNote_<N>` | Batch number |
| גורם משלם (rabies) | `select_pay_<N>`, `agrasum_<N>` | Rabies fee payer and amount |

Confirm the vaccine, pet, date, next due date, **charge or no charge (with price)** and doctor. Then click `שמור` (`button_save_vacc`). `ביטול` (`button_cancel_vacc`) discards the new row.

Verified in production:
- After `שמור` there is **no success message**. The grid simply reloads. Verify that the row exists with today's date.
- **The clinic's vaccine plan schedules the next dose automatically.** Example: saving `חיסון משושה ראשון` added a `חיסון משושה שני` row due in 21 days (`מועד הבא` in green). Mention it in the report.
- With `ללא חיוב` the balance (`כספים`) stays unchanged. With `חיוב` it increases by the vaccine price.

**Good to know:** a price-list item in the `טיפולים מונעים` category added to a **visit** (e.g. `שעלת`) is also recorded automatically as a vaccine. Don't record it twice. Free text such as "חיסון כלבת" in a visit's `הטיפול שניתן` field does **not** create a vaccine record.

## Prescriptions (מירשמים)

Side menu **`מירשמים`**: a list of past prescriptions (date + summary), filtered by date range (`בצע/רענן`).

### New prescription
Click **`הוסף מירשם`**. An iframe opens (`forms.aspx?formname=pres&…`) with the clinic letterhead, the doctor, today's date (`date1`) and the owner and pet details prefilled.

One drug line (suffix `1`, then `2`, … after `הוסף שורה` / `add1`):

| Column | Element | Values |
|---|---|---|
| שם התרופה | `medname<N>` | Drug name and strength |
| תצורה | `type<N>` | Tabs, Caps, Oral Sus, Syr, Eye drops, Ear drops, Cream, Oint, Other |
| מנה | `dose<N>` + `doseType<N>` | drops, ml, mg, tabs, caps, units |
| מספר פעמים ביום | `times<N>` | |
| מס' ימים לקחת | `days<N>` | |
| סה"כ מינון | `quantity<N>` | Total quantity |
| הוראות שימוש | `instruct<N>` | Free-text instructions |
| הערות | `TexBoxPresNotes` | Max 250 |

Rules:
- Write only what the user (the vet) dictated. **Never suggest or fill in doses yourself.** If the dose, frequency or duration is missing, ask.
- `סה"כ מינון` (`quantity<N>`) is **calculated automatically** from dose × times × days (e.g. 1 tab × 2 × 5 = 10). Check it and quote it in the confirmation.
- Confirm the full prescription line by line, then click **`שמור`** (`save1`). Verified: the iframe closes by itself and the prescription appears in the `מירשמים` list (e.g. `Rimadyl 50mg, טבליות. סה"כ 10 טבליות, למשך 5 ימים, 2 פעמים ביום, 1 למנה`).
- **Don't click `שלח במייל ללקוח` / `שלח במייל-אחר` / `הדפס`** unless the user asks. Printing opens a print dialog.
- To abandon without saving, close the iframe with `סגור` (top left).
