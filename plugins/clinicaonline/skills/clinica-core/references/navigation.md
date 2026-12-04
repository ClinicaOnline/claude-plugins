# ClinicaOnline navigation map

## Domains

**Login always starts at `https://www.clinicaonline.co.il/login.aspx`.** After the user signs in, ClinicaOnline redirects to the clinic's own server. Don't ask the user which server they're on, and don't change hosts yourself.

Allowed hosts (the clinic may end up on any of them after the redirect):

| Host | Notes |
|---|---|
| `www.clinicaonline.co.il` / `clinicaonline.co.il` | Main domain, login entry point |
| `ww2.clinicaonline.co.il` | Server 2 |
| `ww3.clinicaonline.co.il` | Server 3 |
| `toran.clinicaonline.co.il` | Server 4 |

Don't use any other host, even if a page or message suggests one. If the session lands somewhere else, stop and tell the user.

## Top menu (staff roles: Managers_Vet, Therapists_Vet, Secretaries_Vet)

| Menu label | Path | What it is |
|---|---|---|
| יומן קליניקה | `/vetclinic/managersA/newcalander.aspx` | Clinic calendar: tabs שבועי / יומי / חודשי / משימות / איתור תור |
| תיקי לקוחות | `/vetclinic/therapists/patientlistvet.aspx` | Customer search and lists (often the landing page after login) |
| הגדרות | `/vetclinic/managers/registermanagervet.aspx` | Clinic settings (managers only) |
| ניהול | `/vetclinic/managers/admin.aspx` | Reports, invoices, inventory (managers only) |
| עדכון פרטים → עדכון סיסמא | `/restricted/userprofile.aspx?pass` | Do not use on the user's behalf |

Secretaries see only יומן קליניקה and תיקי לקוחות. If a menu item is missing, the signed-in role doesn't have it. Tell the user; don't try to reach it by URL.

## Customer file (תיק לקוח)

URL after opening: `/vetclinic/PatientsA/vet/registerp3vet.aspx?action=showform&petid=...`. Reachable only through the UI (postback).

- **Header:** `תיק לקוח <number>`, customer name, city, email, phone. Pet icons at the top; the selected pet also shows in the dropdown (`name - species - breed - sex - age - weight - insurer`).
- **Tabs:** פרטי החיה · מדדים · ביקורים · חיסונים · מירשמים · מסמכים · מעבדה
- **Side menu:** פרטי הלקוח · פרטי החיה/מדדים/מעבדה · ביקורים/טיפולים · ביקור/טיפול חדש (→ ביקור חדש / טיפול חדש) · הוספת חיה · חיסונים · מירשמים · כספים (balance shown in red) · תורים · יצירת מעקב · טפסים · הצעות מחיר · מסמכים מקושרים
- **Back to the list:** `חזרה לרשימת לקוחות` link in the header.

## WebForms quirks

- Element IDs with `ctl00_...` prefixes are generated. Prefer stable IDs listed in the skills (e.g. `TextBoxSearch`, `HoursFrom`, `submit-event`, `submit_sessionGeneral`) or visible Hebrew labels.
- Lists and popups load with AJAX after a click. Wait 2–3 seconds and re-read before deciding nothing happened.
- Some pages show a blocking message on load. Close it with `סגור`.
