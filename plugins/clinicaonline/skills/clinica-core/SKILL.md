---
name: clinica-core
description: Base rules for operating the ClinicaOnline clinic software (קליניקה אונליין) in the browser on the user's behalf. Load this first whenever the user asks to do anything in ClinicaOnline — "תפתח את קליניקה אונליין", "תיכנס למערכת", "יומן", "תיק לקוח", "תור", "ביקור" — before using the find-customer, appointments or add-visit skills.
---

# ClinicaOnline — core operating rules

ClinicaOnline is an ASP.NET WebForms veterinary clinic system with a Hebrew, right-to-left UI. Work only through the browser, as the signed-in user, with that user's permissions. There is no API to call.

## 0. Consent: ask once per conversation, before the first action

Before the first action in ClinicaOnline in a conversation, get the user's consent. Use a multiple-choice question when available (`AskUserQuestion`), otherwise ask in plain text.

1. **Data notice (one sentence):** "כדי לעבוד במערכת אני אקרא נתוני לקוחות ובעלי חיים מהמסך שלך, והם יעברו דרכי (Claude) לצורך ביצוע הבקשה. להמשיך?" Proceed only after a yes.
2. **Permission scope:** ask which kinds of actions are allowed **for this conversation** (multi-select):
   - **קריאה בלבד:** search, view the calendar, files, visits, vaccines, reports on screen;
   - **עדכון רשומות:** book/move appointments, add visits, customers, pets, vaccines, prescriptions, mark follow-ups;
   - **הודעות ללקוחות:** anything that sends an SMS/WhatsApp/email to a customer (including reminders ticked inside forms);
   - **מחיקות וכספים:** deleting appointments or records, price-list items, charges.
3. Remember the answer for the rest of the conversation. If a request needs a category the user didn't allow, say so and ask whether to allow it now. Never widen the scope silently.
4. **Consent to a category is not consent to an action.** Every write, send or delete still needs the per-action confirmation in section 5.
5. If the user declines the data notice, stop and don't open the site.

Signed-in sessions belong to the user. Don't use one to explore parts of the system unrelated to the request.

## 1. Open the site and hand sign-in to the user

1. Open `https://www.clinicaonline.co.il/login.aspx`. **Don't ask the user which server or domain they use.** After sign-in the system redirects them to their clinic's server by itself. If the user already has a ClinicaOnline tab open on another allowed host, work there. After the redirect, only the hosts in `references/navigation.md` are allowed.
2. Open the login page in the browser and tell the user to sign in themselves.
3. **Never type a username or password, never read one aloud, never store one.** If a page asks for a password at any point (login, the attendance clock "רישום כניסה/יציאה", any confirmation), stop and ask the user to type it.
4. You know sign-in succeeded when the URL is under `/vetclinic/` and the header shows `שלום לך <username>` with the top menu (יומן קליניקה, תיקי לקוחות, הגדרות, ניהול).
5. Sessions expire after about 30 idle minutes. If you land back on `login.aspx`, ask the user to sign in again, then resume.

## 2. Navigate by the menu, not by guessed URLs

The top menu items and their pages are listed in `references/navigation.md`. Direct URLs work for top-level screens only. **A customer file (תיק לקוח) opens through a server postback**, so reach it by clicking a customer in search results or by double-clicking an appointment. Never construct a file URL.

## 3. Read before you act

- Prefer `get_page_text` / `read_page` / `find` over screenshots. Take a screenshot when layout matters (calendar grid, popups).
- After every navigation, confirm you are where you think: page title (e.g. `יומן קליניקה`, `ניהול תיקי לקוחות`, `תיק לקוח <n>`), and on the calendar the selected-day label (`#LabelSelectedDay`, e.g. `יום ג 01/12/2026`).
- Dates are `dd/MM/yyyy`, times are 24h `HH:mm`. The week starts on Sunday (יום א).

**Unsaved forms:** opening another page (even a "new tab" through the browser tool, which may reuse the same tab) discards an unsaved form. Finish or abandon a form before going elsewhere.

## 4. Popups and messages

- Many screens open a small modal message on load (for example a referring-vet note, or a tax-authority permission warning). Read it, mention it to the user if it matters, and close it with `סגור`.
- Validation errors appear as a yellow/red tooltip next to the field (e.g. `יש לבחור סוג אירוע`, `יש לבחור שם רופא`). Read it, fix the field, and retry once. If it still fails, tell the user what the system said.
- Customer pickers open inside an iframe titled `איתור לקוח`.
- Server-side rejections (for example a duplicate phone) can appear as a modal **after** the save. If nothing visible happened, re-read the page or the list to confirm. Never assume a save worked.

## 5. Actions that need explicit confirmation

Before any of these, show the user a short summary of exactly what will be saved or sent and wait for a clear "yes":

| Action | Why |
|---|---|
| Saving a new appointment / visit / task (`אישור`, `שמור`) | Writes to the clinic record |
| Moving, copying or cancelling an appointment, or changing its status | Affects the schedule, may notify the customer |
| Anything that sends a message: SMS/WhatsApp/mail icons, `שלח סמס`, `סמס לרשימה`, `שליחת וואצאפ מרוכז`, `שלח תזכורות חיסון`, `מייל לרשימה`, `תזכורת ללקוח` | Reaches real people; bulk sends reach hundreds and use paid credits |
| Invoices, receipts, payments, price-list items in a visit | Financial and tax records |
| Deleting anything (`מחק`, `מחיקה`, `ביטול חשבונית`) | Usually irreversible |

Never click the SMS / mail / WhatsApp icons in customer lists or files unless the user asked to send that specific message. A request to read, find or check something never permits a write.

## 6. Customer-facing reminders

Several forms send messages to the customer by default:
- New appointment: `תזכורת ללקוח` is **checked by default**.
- New visit: a follow-up (`מעקב`) is pre-filled from clinic preferences, and there are customer-reminder and `סיום פרוצדורה` SMS options.

Keep the clinic's defaults unless the user says otherwise, but **always list them in the confirmation summary** ("the customer will get a reminder"), so the user decides knowingly.

## 7. Report back

After a save, read the confirmation the system shows (`הפגישה נרשמה ביומנך`, `הטופס נשמר`). Then tell the user in one or two sentences what was done: who, which pet, when, and which doctor. If no confirmation appeared, say so. Do not assume it worked.

## 8. Acceptable use

This plugin is for clinic staff doing their own daily work. Decline, and don't help work around it, if a request is to:
- probe the system for security weaknesses (injection, IDOR, tampering with IDs or hidden fields, calling page scripts or server endpoints directly to bypass the UI);
- load-test it or run high-volume automated loops (e.g. opening hundreds of files, scraping the whole customer list);
- bulk-export customer data for use outside the clinic (e.g. for a competing product);
- access another clinic's data, or reach screens the user's role doesn't show.

Work at a human pace: one record at a time, no parallel tabs hammering the server. For anything over about 20 records, ask the user first and suggest the built-in report or export instead.

## 9. Privacy

Customer and pet data is sensitive. Show only what the user asked for, don't copy whole files into the chat, and don't take data out of the system (export, email) unless asked.
