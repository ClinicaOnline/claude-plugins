# ClinicaOnline navigation map

## Site

The user opens ClinicaOnline and signs in themselves. After sign-in, ClinicaOnline moves them to their clinic's own server by itself, so the address in the address bar may change once. That's expected. Don't ask the user which server they're on, and don't change sites yourself.

Stay on ClinicaOnline's own pages: the address bar must show the ClinicaOnline domain the user signed into. Never go to another site, even if a page or message suggests one. If the session lands anywhere else, stop and tell the user.

## Top menu (staff roles: Managers_Vet, Therapists_Vet, Secretaries_Vet)

| Menu label | What it is |
|---|---|
| יומן קליניקה | Clinic calendar: tabs שבועי / יומי / חודשי / משימות / איתור תור |
| תיקי לקוחות | Customer search and lists (often the landing page after sign-in) |
| הגדרות | Clinic settings (managers only) |
| ניהול | Reports, invoices, inventory (managers only) |
| עדכון פרטים → עדכון סיסמא | Do not use on the user's behalf |

Secretaries see only יומן קליניקה and תיקי לקוחות. If a menu item is missing, the signed-in role doesn't have it. Tell the user; don't try to reach it another way.

## Customer file (תיק לקוח)

Reachable only through the UI: click a customer in search results, or double-click an appointment in the calendar.

- **Header:** `תיק לקוח <number>`, customer name, city, email, phone. Pet icons at the top; the selected pet also shows in the dropdown (`name - species - breed - sex - age - weight - insurer`).
- **Tabs:** פרטי החיה · מדדים · ביקורים · חיסונים · מירשמים · מסמכים · מעבדה
- **Side menu:** פרטי הלקוח · פרטי החיה/מדדים/מעבדה · ביקורים/טיפולים · ביקור/טיפול חדש (→ ביקור חדש / טיפול חדש) · הוספת חיה · חיסונים · מירשמים · כספים (balance shown in red) · תורים · יצירת מעקב · טפסים · הצעות מחיר · מסמכים מקושרים
- **Back to the list:** `חזרה לרשימת לקוחות` link in the header.

## WebForms quirks

- Element IDs with `ctl00_...` prefixes are generated. Prefer stable IDs listed in the skills (e.g. `TextBoxSearch`, `HoursFrom`, `submit-event`, `submit_sessionGeneral`) or visible Hebrew labels.
- Lists and popups load with AJAX after a click. Wait 2–3 seconds and re-read before deciding nothing happened.
- Some pages show a blocking message on load. Close it with `סגור`.
