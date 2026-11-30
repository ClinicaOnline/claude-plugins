---
name: find-customer
description: Find a customer (pet owner) or pet in ClinicaOnline and open their customer file (תיק לקוח). Use when the user says "תמצא את הלקוח", "חפש לקוח", "מי הבעלים של", "תפתח את התיק של", "מה הטלפון של", "איזה חיות יש ל...", or searches by name, phone, chip number, ID number, customer number or pet name. Requires clinica-core.
---

# Find a customer and open the file

Follow `clinica-core` first: the user must be signed in.

## 1. Search

Go to **תיקי לקוחות** (`/vetclinic/therapists/patientlistvet.aspx`). At the top, under `ניהול תיקי לקוחות`:

1. **Search type**: dropdown `selectType` (id ends with `_selectType`). Pick by what the user gave you:

   | Value | Label | Use when the user gives… |
   |---|---|---|
   | 1 | לפי שם לקוח או חלק ממנו | a name or part of one (default) |
   | 10 | לפי מספר טלפון (F2) | a phone number |
   | 3 | לפי מספר שבב | a microchip number |
   | 4 | לפי מספר ת.ז. | an ID number |
   | 5 | לפי מספר לקוח | a customer number |
   | 11 | לפי מספר לקוח מתוכנה קודמת | an old-system number |
   | 200 | לפי שם המשלם | a payer name |
   | 40 | חיפוש חופשי | free search |
   | 60 | לקוח לא פעיל | an inactive customer |

2. Type the value in `TextBoxSearch`. If the user gave a pet name, also fill `TextBoxPetName` (`שם החיה:`).
3. Click `חיפוש` (`search1`) or press Enter. Wait about 2 seconds.

The A–ת letter row searches by first letter. Use it only if the user asks for it.

## 2. Read the results

The results grid (`רשימת לקוחות` tab) has the columns: מס' לקוח · שם הלקוח (owner name in navy, `+ pet names` in purple) · כתובת · טלפון בית · טלפון נייד · SMS icon · mail icon.

- Read rows with `get_page_text` or `read_page`.
- **Never click the SMS (phone) or mail (envelope) icons.** They start sending a message.
- **One match**: say who it is (name, city, pets) and continue.
- **Several matches**: list them briefly (name, city, pets, last 4 digits of the mobile number) and ask which one. Don't guess.
- **No match**: say so. Suggest another search type (phone, pet name, partial name). Don't create a customer unless asked (`הוספת לקוח` is a write and needs confirmation).

## 3. Open the customer file

Click the customer's **name** in the results row. This opens `registerp3vet.aspx` through a postback. Then:

1. Wait about 3 seconds. If a modal message appears (for example `רופא מפנה: ...`), read it and close it with `סגור`.
2. Confirm the header shows `תיק לקוח <number>` and the right name.
3. **Select the pet:** click its icon at the top, or use the pet dropdown (`SelectBoxName`). Always confirm which pet you're working on when the customer has more than one.

## 4. Answer common questions from the file

| Question | Where |
|---|---|
| Phone / email / address | File header, or side menu `פרטי הלקוח` |
| Pets and their details | Pet icons, pet dropdown, tab `פרטי החיה` |
| Past visits | Side menu `ביקורים/טיפולים`. It filters by date range (default: last month). Tick `הראה כל ההסטוריה` and click `בצע/רענן` for everything. |
| Vaccines / prescriptions / labs / documents | Tabs `חיסונים`, `מירשמים`, `מעבדה`, `מסמכים` |
| Balance | Side menu `כספים` (the red number is the open balance). Report it only if asked. |
| Upcoming appointments | Side menu `תורים`, or the calendar tab `איתור תור` (see appointments) |

Answer briefly. Don't paste whole records into the chat.

## Picking a customer inside the calendar

The new-appointment popup has its own picker: `בחר שם לקוח` opens an iframe titled `איתור לקוח` with `TextBoxSearch` (name), `TextBoxPetName`, `TextBoxPhone` and a `חיפוש` button. Click the customer's name in its results. The popup then fills the name, the phones and the pet list. See the appointments skill.
