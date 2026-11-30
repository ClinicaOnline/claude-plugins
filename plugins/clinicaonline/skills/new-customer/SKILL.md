---
name: new-customer
description: Register a new customer (pet owner) and/or add a new pet to an existing customer in ClinicaOnline. Use when the user says "תפתח תיק ללקוח חדש", "לקוח חדש", "תוסיף לקוח", "תוסיף חיה", "יש לו כלב חדש", "תרשום גור חדש", or gives owner and pet details to register. Requires clinica-core and find-customer.
---

# New customer / new pet

Follow `clinica-core` first. **Always search first** (`find-customer`: by mobile number, then by name) to avoid duplicates. If a likely match exists, show it and ask before creating a new file.

## A. New customer

**תיקי לקוחות** → button **`הוספת לקוח`** (top, next to the title). This opens `registerp3vet.aspx?newpatientFromList=1` with the form `פרטי הלקוח`.

| Label | Element | Notes |
|---|---|---|
| תאריך פתיחת תיק | `TextBoxRegDate` | Today by default |
| שם משפחה* | `TextBoxLastName` | **Required** |
| שם פרטי* | `TextBoxFirstName` | **Required** |
| ת.ז/ע'מ/ח.פ | `TextBoxIN` | 9 digits |
| תאריך לידה | `ctl00_Temp_TextBoxDateBirth1` | dd/MM/yyyy |
| עיר/ישוב* | `TextBoxCity` | **Required** |
| רחוב / מס' | `TextBoxAddress`, `TextBoxStNumber` | |
| כניסה/דירה, ת.ד., מיקוד | `TextBoxEN`, `TextBoxPO`, `TextBoxZipCode` | |
| טלפון בית | `TextBoxPhone` | |
| טלפון נייד (+ שם) | `TextBoxCellPhone`, `TextBoxCellPhoneName1` | Main mobile; reminders go here |
| טלפון נוסף ×2 (+ שם) | `TextBoxCellPhone2/3`, `TextBoxCellPhoneName2/3` | |
| כתובת אימייל | `TextBoxEmail`; checkbox `nomail` = ללקוח אין כתובת מייל | |
| קבלת תזכורות | `check1` מייל (✓), `check2` הודעת טקסט, `check3` WhatsApp (✓) | Clinic defaults. Change only if the user says. |
| חומר פרסומי | `publishstuff` | Marketing consent. Tick only if the customer agreed. |
| רופא מפנה | `TextBoxReffer` | |
| אופן הגעת הלקוח | `TextBoxArrive` | Clinic-defined list |
| הערות / הערה מתפרצת | `TextBoxNotes_5`, `TextBoxJumpNote2` | The pop-up note shows every time the file opens |
| מחירון | `selectPriceCust` | |
| לקוח עסקי | `busCust` | |
| שליחת מייל | `checkEmail` (✓) | |
| **מייל/סמס ברכה ללקוח חדש** | `welcomeCheck` (**✓ by default**) | **Sends a welcome message on save.** List it in the confirmation. |

Then:
1. Fill only what the user gave. Never invent ID numbers, addresses or emails. `מיקוד` fills itself from the city.
2. Confirm: name, city, phones, email, reminder channels, and **"תישלח הודעת ברכה"** (or unticked).
3. Click `שמור` (`submit-record`) by id. **Never click `מחיקת כרטיס לקוח` (`Button2`).**
4. **Required fields differ per clinic** (verified in production). Each missing one shows a yellow warning tooltip next to the field, one at a time, and nothing is saved. Seen so far:
   - `חובה להכניס מספר זהות` → ask the user for the ID number;
   - `חובה להכניס מייל` → ask for an email, or tick `nomail` (ללקוח אין כתובת מייל) **only if the user confirms there is none**;
   - `חובה להכניס אופן הגעה` → ask the user which option from the clinic's `TextBoxArrive` list.
   Read each warning, ask the user, fill it in, and save again.
5. **Unique mobile number** (verified): if the mobile already belongs to another customer, the save is rejected with a popup `קיים לקוח עם אותו מספר טלפון. תיק מספר: N. שם הלקוח: …`. The customer is **not** created. Close the popup with `סגור` and tell the user that customer N already has this number. Ask whether this is the same person (then use the existing file) or which other number to use.
   If no message appears and you're unsure whether the save worked, search for the customer in `תיקי לקוחות` before trying again, so you don't create a duplicate.
6. Success: the header shows `תיק לקוח <number>` + name + city + phone, and the page **jumps straight to the `חיה חדשה` form** for the first pet. Report the customer number.
7. Continue with **B** if the user gave pet details. Otherwise leave the empty pet form unsaved.

## B. Add a pet to a customer

Open the customer's file (`find-customer`), then side menu **`הוספת חיה`**. The tab `חיה חדשה` opens.

| Label | Element | Notes |
|---|---|---|
| שם החיה* | `TextBoxPetName` | **Required** |
| סוג החיה | `TextBoxType` | Autosuggest field. Typing the full word (כלב / חתול …) with real keystrokes is enough (verified). |
| גזע | `TextBoxBreed` | Autosuggest, depends on the type |
| מין | radio `sex2` = זכר (default), `sex1` = נקבה | |
| צבע | `TextBoxColor` | |
| מעוקר/מסורס + בתאריך | `neutered1`, `ctl00_Temp_TextBoxCastDate` | |
| תאריך לידה / גיל | `ctl00_Temp_TextBoxDateBirth`, `age1` | Use one of them |
| פטור מאגרה | `ptor` | Rabies-fee exemption reason |
| מספר שבב + הוכנס בתאריך | `IDNumber`, `ctl00_Temp_TextBoxShvavDate` | 15 digits typically |
| מספר לוחית / סגיר / סוג דם | `TextBoxPanel`, `TextBoxSagir`, `TextBoxBlodType` | |
| מחירון, סוג מזון | `selectPriceList`, `TextBoxFood` | |
| הערות / הערה מתפרצת / רגישות | `TextBoxNotes`, `TextBoxJumpNote`, `check_sensitive` | Allergies or sensitivities → `רגישות` |
| לקוח מבוטח + שם הביטוח | `InsCust`, `txtInsuranceName` | |

Then:
1. Confirm the summary: owner, pet name, type, breed, sex, birth date or age, chip, neutered.
2. Click `שמור` (`submitHistory`). **Do not click `מחק חיה` (`Button1`) or `העברת בעלות` (`button_movepet`).**
3. Success (verified): a green check and `הפעולה בוצעה בהצלחה!`, plus a new pet icon at the top of the file and a pet-dropdown entry (`טסט - כלב - - זכר -`). Report back.

To edit an existing pet, select it and use the tab `פרטי החיה` (same fields, same `שמור`).
