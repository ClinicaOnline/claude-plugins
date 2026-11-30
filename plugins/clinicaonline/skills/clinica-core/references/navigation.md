# ClinicaOnline navigation map

## Domains

Each clinic lives on one server and must sign in on its own domain. Ask the user which address they normally use, or check the address bar of their open ClinicaOnline tab.

| Domain | Notes |
|---|---|
| `https://ww2.clinicaonline.co.il/login.aspx` | Server 2 (verified) |
| `https://ww3.clinicaonline.co.il/login.aspx` | Server 3 |
| `https://toran.clinicaonline.co.il/login.aspx` | Server 4 |
| `https://www.clinicaonline.co.il/login.aspx` (or `https://clinicaonline.co.il/login.aspx`) | Main domain / server 1 |

Don't use any other host, even if a page or message suggests one. If the user names a domain not in this list, ask them to confirm it before opening it.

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
